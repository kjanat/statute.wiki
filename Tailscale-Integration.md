# Tailscale Integration for Statute and webserver

## Executive summary

There is a genuinely strong fit between Tailscale and Statute, but I would **not** make the Tailscale Admin API the center of the integration.

The clean architecture is to split Tailscale integration into three planes:

| Plane             | Tailscale mechanism                                   | Statute/webserver use                                                                       |
| ----------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Data plane**    | host `tailscaled`, LocalAPI, or embedded `tsnet`      | authenticate incoming peers, dial private upstreams, obtain Tailscale HTTPS certificates    |
| **Policy plane**  | Tailscale grants/ACLs, tags, application capabilities | decide _who_ may reach Statute and, optionally, _which HTTP capabilities_ they get          |
| **Control plane** | Admin API, OAuth/federation, webhooks                 | inventory devices/services, provisioning, tag management, auth-key issuance, reconciliation |

That distinction is important. A reverse proxy should not ask the Tailscale cloud API on every request. Tailscale already has a local, cryptographically informed view of peer identity; its LocalAPI can map an incoming connection to a Tailscale node/user/tag identity, and Tailscale application capabilities can carry already-evaluated L7 authorization information. Tailscale explicitly recommends `tsnet` or LocalAPI for application-capability integrations. [1][^1]

The current `webserver` model is much coarser: it defines `100.64.0.0/10` as its Tailscale range and includes that CIDR in some `AllowIPs` policies. That works as a _network-location heuristic_, but it is not a Tailscale identity primitive. It cannot express “Kaj's laptop”, “a device carrying `tag:admin-client`”, “members of group X”, or “someone granted capability Y”. It also gives the entire Tailscale CGNAT range equivalent application-layer treatment.

My recommended progression is therefore:

**First**, preserve Tailscale's identity all the way into Statute and expose a `WhoIs`/capability-aware middleware. This is the highest-value integration.

**Second**, use MagicDNS and especially Tailscale Services for private upstreams before inventing a Statute-specific distributed service-discovery system.

**Third**, add the Admin API as a read-mostly inventory/provisioning integration using the official `tailscale.com/client/tailscale/v2` package, authenticated through narrowly scoped OAuth or workload identity federation. The current official Go v2 client supports API-key authentication, OAuth client credentials, identity federation, device APIs, keys and Services. [2][^2]

**Fourth**, webhooks should be treated as **cache-invalidating hints**, not authoritative incremental state. Verify the HMAC, then re-fetch the authoritative device/service snapshot. Tailscale retries failed webhook delivery hourly for up to 24 hours, which reinforces the need for idempotent reconciliation rather than event-by-event state mutation. [3][^3]

**Fifth**, issue auth keys from Statute only for the special case where #90 starts genuinely disposable Tailscale nodes. A stopped persistent container that retains `/var/lib/tailscale` should simply retain its existing Tailscale machine identity; minting another auth key every time it wakes would be unnecessary and less secure. Statute #90 already establishes the right code-owned authority boundary for on-demand workloads, so Tailscale key-minting should be another explicitly granted capability rather than something Docker labels can enable themselves.

The most interesting longer-term Statute shape is an **optional `statute/tailscale` integration package**, supported by a couple of generic framework hooks:

```text
generic Statute primitives
    ├── externally supplied net.Listener / listener provider
    ├── custom upstream dialer / transport provider
    └── request identity/context middleware
              │
              ▼
      statute/tailscale
        ├── tsnet listener
        ├── tsnet dialer
        ├── LocalAPI WhoIs
        ├── application capabilities
        └── Tailscale certificate source
```

That avoids teaching Statute core about a specific VPN vendor while making Tailscale exceptionally pleasant to use.

The genuinely compelling end state is:

```go
statute.Match("/*").
    Host("admin.example.com").
    With(
        statuteTailscale.RequireCapability(
            "example.com/cap/statute",
            statuteTailscale.Field("routes", "admin"),
        ),
    ).
    ProxyTo("admin")
```

where Tailscale decides which user/device/tag gets that application capability and Statute merely consumes the already-evaluated result. Tailscale explicitly supports custom application capabilities under a domain you control and exposes them through `tsnet` and LocalAPI. [1][^1]

That is substantially stronger than dynamically generating a giant pile of IP CIDRs.

## Tailscale platform and APIs

### Authentication and machine identities

Tailscale has several credentials that look similar on first encounter but should have very different jobs in Statute.

| Credential / identity       | What it authenticates                             | Recommended Statute use                                      |
| --------------------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| API access token / API key  | API caller                                        | compatibility/manual tooling; not preferred for a new daemon |
| OAuth client                | automation application                            | normal Admin API integration                                 |
| OAuth access token          | one-hour bearer credential minted by OAuth client | actual API requests                                          |
| Federated workload identity | workload through external OIDC identity           | preferred where deployment platform supports it              |
| Auth key                    | **new Tailscale device enrollment**               | ephemeral/on-demand workload bootstrap only                  |
| Device node key             | enrolled device                                   | Tailscale data plane                                         |
| Device tag                  | non-human machine identity                        | servers, proxies, service nodes                              |
| User identity               | human-owned device                                | interactive clients                                          |
| Webhook secret              | webhook message authentication                    | webhook verifier only                                        |

The current OAuth flow is standard client credentials against:

```http
POST https://api.tailscale.com/api/v2/oauth/token
Content-Type: application/x-www-form-urlencoded

client_id=...
&client_secret=...
&scope=devices:core:read
```

An illustrative response is:

```json
{
  "access_token": "tskey-api-REDACTED",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "devices:core:read"
}
```

OAuth access tokens expire after **one hour**. OAuth clients are tailnet-owned automation identities, and current Tailscale supports granular API scopes rather than requiring blanket administration rights. [4][^4] [5][^5]

The access token then becomes an ordinary bearer token:

```http
GET https://api.tailscale.com/api/v2/tailnet/-/devices
Authorization: Bearer tskey-api-REDACTED
```

The `-` tailnet shorthand is particularly useful with OAuth access tokens because the token is already associated with its tailnet. [4][^4]

For a permanently running `webserver`, I would prefer the following authentication hierarchy:

```text
federated workload identity
        ↓ if unavailable
narrowly scoped OAuth client
        ↓ if operationally impractical
API access token
```

Tailscale's trust-credential model explicitly supports federated identity so a workload can exchange an external OIDC identity for short-lived Tailscale API authorization rather than storing a permanent API secret. OAuth still requires protecting a long-lived client secret, although the API bearer credentials produced from it are short-lived. [5][^5]

The official Go client supports all three relevant patterns directly:

```go
client := &tailscale.Client{
    Tailnet: "-",
    Auth: &tailscale.OAuth{
        ClientID:     os.Getenv("TAILSCALE_OAUTH_CLIENT_ID"),
        ClientSecret: os.Getenv("TAILSCALE_OAUTH_CLIENT_SECRET"),
        Scopes:       []string{"devices:core:read"},
    },
}
```

and also exposes `APIKey` and `IdentityFederation` authentication forms. [2][^2]

For Statute, **one OAuth client per authority class is better than one omnipotent credential**. For example:

```text
statute-inventory
    devices:core:read
    possibly devices:routes:read

statute-auth-key-issuer
    auth_keys
    tag ownership restricted to workloads Statute may create

statute-policy-inspector   [only if actually needed]
    policy_file:read
    required companion read scopes
```

Tailscale's current trust-credential reference exposes granular scopes including `devices:core:read`, device mutation scopes, route read/write scopes, `auth_keys`, `policy_file:read/write`, and `webhooks:read/write`. `policy_file:read` itself has companion device/posture read requirements. [5][^5]

That makes splitting credentials practical rather than ceremonial.

### Admin API surface relevant to Statute

The REST API root is:

```text
https://api.tailscale.com/api/v2
```

The main operations worth caring about are:

| Purpose                   | Request                                      | Why Statute might use it                   |
| ------------------------- | -------------------------------------------- | ------------------------------------------ |
| List devices              | `GET /tailnet/{tailnet}/devices`             | peer inventory and addresses               |
| Get device                | `GET /device/{nodeID}`                       | detailed reconciliation                    |
| Change tags               | `POST /device/{nodeID}/tags`                 | controlled provisioning                    |
| Change key-expiry policy  | `POST /device/{nodeID}/key`                  | device administration                      |
| Read/update subnet routes | `GET/POST /device/{nodeID}/routes`           | router automation                          |
| Tailnet policy            | `GET /tailnet/{tailnet}/acl`                 | inspection, **not** local reimplementation |
| Validate policy           | `POST /tailnet/{tailnet}/acl/validate`       | administrative tooling                     |
| Preview policy            | `POST /tailnet/{tailnet}/acl/preview`        | administrative tooling                     |
| Create auth key           | `POST /tailnet/{tailnet}/keys`               | ephemeral workload enrollment              |
| List auth keys            | `GET /tailnet/{tailnet}/keys`                | key inventory                              |
| Delete key                | `DELETE /tailnet/{tailnet}/keys/{id}`        | revoke unused enrollment credential        |
| List Services             | `GET /tailnet/{tailnet}/vip-services`        | service discovery                          |
| Get Service               | `GET /tailnet/{tailnet}/vip-services/{name}` | inspect stable service                     |
| Create/update Service     | `PUT /tailnet/{tailnet}/vip-services/{name}` | service administration                     |
| Webhook endpoints         | `GET/POST /tailnet/{tailnet}/webhooks`       | event subscriptions                        |
| Webhook endpoint          | `GET/PATCH/DELETE /webhooks/{id}`            | lifecycle                                  |
| Test webhook              | `POST /webhooks/{id}/test`                   | integration test                           |
| Rotate webhook secret     | `POST /webhooks/{id}/rotate`                 | secret rotation                            |

The current official Go v2 SDK mirrors the device, key and Service APIs rather closely. Its `Device` contains addresses, `NodeID`, authorization state, owning user, tags, key-expiry state, hostname, ephemeral/external flags, control-plane connectivity and last-seen information; `fields=all` additionally brings in advertised/enabled routes and connectivity information. [2][^2] The same SDK exposes `Services().List/Get/CreateOrUpdate/Delete`, with a Service carrying a name, stable addresses, ports, tags and annotations. [2][^2]

A representative device response is conceptually:

```json
{
  "devices": [
    {
      "addresses": [
        "100.101.102.103",
        "fd7a:115c:a1e0::1234"
      ],
      "name": "app.example-tailnet.ts.net",
      "nodeId": "nExample123",
      "authorized": true,
      "user": "user@example.com",
      "tags": ["tag:statute-upstream"],
      "keyExpiryDisabled": true,
      "hostname": "app",
      "isEphemeral": false,
      "connectedToControl": true,
      "lastSeen": null
    }
  ]
}
```

The exact fields vary with requested fields and device state; in particular the SDK documents that `LastSeen` is nil when `ConnectedToControl` is true. [2][^2]

### Tags, “service accounts”, key expiry and rotation

The term _service account_ is potentially confusing in Tailscale.

For **network identity**, tags are effectively the machine/service identity mechanism. A tagged node is no longer acting as a particular human user; tags and user identity are deliberately different identity models. Tags have owners in tailnet policy and are intended for servers and other non-human nodes. Tailscale describes tags as the mechanism for authenticating and authorizing service-like devices. [6][^6]

For **Admin API automation**, an OAuth client or federated identity is the service identity.

Those should not be conflated:

```text
OAuth identity
  "May this process call the Tailscale control-plane API?"

device tag
  "What network identity does this running Tailscale node have?"
```

That separation is very useful for Statute.

Auth keys can be:

- one-off or reusable;
- ephemeral or persistent-node enrollment;
- preauthorized where approval is enabled;
- constrained to device tags. [7][^7]

Reusable auth keys deserve particularly hostile treatment because anyone possessing one can repeatedly create nodes until the key expires/revokes. A one-off ephemeral tagged key is much more appropriate for disposable workloads. Revoking an auth key prevents future enrollment with it; it does **not** automatically deauthorize devices that have already used it. [7][^7]

Tailscale's normal device node keys have their own lifetime, and tagged devices have key expiry disabled by default. Ephemeral nodes are intended for disposable workloads and are removed after they remain offline. [7][^7] [6][^6]

OAuth bearer tokens have the much nicer automation property of one-hour expiry, while the OAuth client itself remains the long-lived root credential. [4][^4]

### Webhooks and change detection

Tailscale provides signed HTTPS webhooks for node and tailnet-management events. Events are ordinarily delivered within seconds. Failed deliveries—including redirects, 4xx/5xx responses, or no response—are retried hourly for up to 24 hours. [3][^3]

A representative event batch looks like:

```json
[
  {
    "timestamp": "2026-08-28T12:34:56Z",
    "version": 1,
    "type": "nodeCreated",
    "tailnet": "example.com",
    "message": "A node was created",
    "data": {
      "nodeID": "nExample123",
      "deviceName": "app.example-tailnet.ts.net"
    }
  }
]
```

The payload schema includes `timestamp`, `version`, `type`, `tailnet`, `message`, and event-specific `data`; Tailscale documents node lifecycle, node-key and policy-related event classes among the available notifications. [3][^3]

Webhook authenticity is conveyed through:

```http
Tailscale-Webhook-Signature: t=1663781880,v1=012345...
```

The `v1` value is HMAC-SHA256 over:

```text
timestamp + "." + decoded request body
```

using the webhook secret. Tailscale explicitly suggests rejecting sufficiently old timestamps—for example more than five minutes—as possible replay attempts and requires constant-time HMAC comparison. Webhook secrets do not expire automatically, so rotation needs to be an explicit operational procedure. [3][^3]

For Statute/webserver, the correct flow is:

```mermaid
sequenceDiagram
    participant TS as Tailscale
    participant W as webserver
    participant API as Tailscale Admin API
    participant C as Local cache

    TS->>W: Signed webhook
    W->>W: Verify HMAC + timestamp
    W->>W: Coalesce duplicate reconcile triggers
    W->>API: GET authoritative devices/services
    API-->>W: Current snapshot
    W->>C: Atomic snapshot replacement
    W-->>TS: 2xx
```

**Do not mutate the device cache solely from webhook payloads.** That design naturally tolerates duplicate delivery, retries, missing intermediate events and events that contain only partial object data. The webhook says “something relevant changed”; the Admin API establishes what is true now. That recommendation follows from the webhook delivery/retry model rather than requiring stronger ordering guarantees that Tailscale does not document. [3][^3]

## Edge-proxy capabilities and architectural fit

### MagicDNS and private upstream naming

MagicDNS is immediately useful even with **zero Statute-specific integration**.

Tailscale gives tailnet devices DNS names and makes those names resolvable through the Tailscale DNS configuration. This means a private backend does not need to be represented in Statute as:

```go
statute.Backend{
    Address: "http://100.101.102.103:8080",
}
```

It can instead be something equivalent to:

```go
statute.Backend{
    Address: "http://application-name:8080",
}
```

or the full tailnet DNS name where appropriate. MagicDNS names follow device identity rather than requiring Statute to own an IP-address registry. [8][^8]

This matters because “Admin API → copy peer IP into Statute pool” is not automatically the best discovery architecture. When the intended upstream is **one logical machine**, DNS already solves the indirection.

### Tailscale Services are even more interesting than device discovery

Tailscale now exposes named Services with stable virtual service addresses, and the official Go API has first-class Service support. Services carry names such as `svc:...`, stable addresses, ports, tags and metadata, and can be advertised from service-hosting nodes. [2][^2]

That creates a useful split:

```text
One specific machine
    → MagicDNS

Logical service hosted by one/multiple tailnet nodes
    → Tailscale Service

Need Statute itself to own health/weight/failover semantics
    → Admin API peer discovery → Statute Pool
```

I would **strongly prefer the first two until the third is actually required**.

Statute already has sophisticated pool semantics: multiple backends, round-robin, least-connections, IP hash, weighted selection, active HTTP health checks, passive health demotion, backup backends and custom backend transports. If you need those particular semantics, translating Tailscale devices into a Statute `Pool` is entirely reasonable. But for “find whichever hosts currently implement this logical tailnet service”, Tailscale Service routing avoids duplicating service discovery.

Tailscale policy can also target Services as authorization destinations, and `tsnet` can expose a Go application as a Tailscale Service. [9][^9] [10][^10]

### ACLs, grants, tags and application capabilities

This is the area where I think a naïve implementation would go wrong.

**Do not build a Tailscale ACL compiler inside Statute.**

A modern Tailscale policy can involve users, groups, tags, autogroups, host aliases, device posture, Services, network grants, SSH rules and application capabilities. Reading `/acl` and trying to answer “may this peer access this HTTP route?” means cloning part of Tailscale's authorization engine, and eventually your interpretation will differ from theirs. The Admin API does permit policy-file read/validation/preview under appropriate scopes, but that makes sense for tooling and inspection, not for implementing the request authorization path. [5][^5] [9][^9]

There are two much better models.

The simple model is:

```text
Tailscale network policy:
    who may establish TCP to Statute :443?

Statute:
    normal HTTP routing once connection exists
```

The advanced model is:

```text
Tailscale grants:
    who gets application capability X on Statute?

LocalAPI / tsnet:
    what identity and already-evaluated capabilities does this connection have?

Statute middleware:
    does capability X permit this route/action?
```

Tailscale explicitly supports custom application capabilities, requires custom names to be under a domain you control, and documents `tsnet` and LocalAPI as the primary programmatic ways for applications to receive them. [1][^1]

For example, tailnet policy could conceptually grant:

```json
{
  "grants": [
    {
      "src": ["group:administrators"],
      "dst": ["tag:statute-edge"],
      "ip": ["tcp:443"],
      "app": {
        "example.com/cap/statute": [
          {
            "routes": ["admin", "metrics"]
          }
        ]
      }
    }
  ]
}
```

Then the HTTP proxy does **not** ask:

> Is source IP 100.x.y.z currently in group administrators according to my locally reimplemented ACL logic?

It asks:

> Tailscale, who owns this connection and what `example.com/cap/statute` capabilities have you already evaluated for it?

That is the killer Tailscale integration for Statute.

It allows policy such as:

```go
statute.Match("/*").
    Host("admin.example.com").
    With(
        tailscaleauth.Require("example.com/cap/statute",
            tailscaleauth.Contains("routes", "admin"),
        ),
    ).
    ProxyTo("admin")
```

The exact builder above is proposed Statute API, not currently implemented.

### LocalAPI `WhoIs` versus Admin API device lookup

Tailscale LocalAPI can identify a Tailscale peer locally. Current APIs include destination-aware `WhoIs` variants such as `WhoIsForIP` and `WhoIsForService`, which are useful because application capabilities can be scoped to the actual destination rather than exposing an indiscriminate set. [11][^11]

That gives an extremely important architectural property:

```mermaid
flowchart LR
    Client["Tailscale peer"] -->|WireGuard connection| T["tailscaled / tsnet"]
    T -->|socket peer| S["Statute"]
    S -->|WhoIs(remoteAddr, destination)| L["LocalAPI"]
    L -->|node + user/tags + capabilities| S
    S -->|allow / deny| R["HTTP route"]
```

No cloud API round trip occurs in the request path.

No source-IP-to-user database has to be maintained by Statute.

No identity header from the client needs to be trusted.

That is dramatically better than periodically listing devices and synthesizing ACLs.

### `tsnet`: unusually well matched to Statute

`tsnet` deserves special attention because Statute's fundamental product philosophy is “your program is the server”.

`tsnet` lets a Go program become a Tailscale node itself. It can establish a tailnet identity, listen on Tailscale networking, make outbound tailnet connections, serve TLS, and advertise a Tailscale Service. Tailscale explicitly points to the single-binary model as a major use case for application integration. [10][^10] [1][^1]

That is almost ridiculously aligned with Statute:

```text
Current model:

Linux
 ├── tailscaled
 └── webserver/Statute
       └── ordinary OS listeners


Potential tsnet model:

webserver/Statute binary
 ├── public ordinary :443 listener
 └── embedded tsnet node
      ├── private tailnet listener
      ├── Tailscale identity
      ├── WhoIs / capabilities
      └── private upstream dialing
```

Tailscale itself maintains an experimental `caddy-tailscale` project that explores essentially this design space for Caddy: Tailscale listeners, Tailscale-backed proxy transports and authentication/identity integration. That is excellent prior art for Statute; the concept is not speculative. [12][^12]

The most Statute-native implementation is probably **not**:

```go
statute.TailscaleEverything(...)
```

in core.

It is to give Statute generic extension points:

```go
statute.ListenerFrom(net.Listener)
```

and something conceptually like:

```go
statute.Transport{
    DialContext: customDialer,
}
```

or a typed transport provider.

Then an optional package can bridge `tsnet`:

```go
import (
    statuteTS "statute.kjanat.dev/integrations/tailscale"
)
```

That generic API would also support Unix sockets, testing listeners, custom overlay networks and other future transports.

### Subnet routers

Subnet routers let Tailscale reach networks on which the target devices themselves do not run Tailscale. That has a very practical webserver use:

```mermaid
flowchart LR
    S["Statute"] -->|Tailscale| R["Remote subnet router"]
    R --> NAS["192.168.x.x service"]
    R --> P["printer / appliance"]
    R --> I["IoT/admin interface"]
```

Statute does not need any special subnet-router API. An existing `Pool` can point at a private subnet address, and its normal HTTP health checks then test **the real end-to-end path through Tailscale and the subnet router**. Tailscale subnet routers normally SNAT traffic so targets see the router as source; disabling SNAT is possible on appropriate Linux configurations but then requires a return route. [13][^13]

That SNAT detail matters if the ultimate backend itself performs IP-based authorization.

### Exit nodes

Exit nodes are mostly **not a reverse-proxy integration**.

They route general egress traffic from a Tailscale client through another tailnet node. A Statute host could use one if outbound HTTP must originate from a specific remote location or network, but this should remain host/Tailscale routing policy rather than a special `statute.ExitNode()` abstraction. [14][^14]

Possible legitimate use:

```text
Statute
   │
   ├── private upstream → normal Tailscale route
   │
   └── public vendor API → selected Tailscale exit node
                              → fixed remote public IP
```

But that is an egress-network concern, not HTTP routing configuration.

### DERP

DERP should similarly remain invisible to the Statute configuration API.

Tailscale attempts direct peer-to-peer encrypted connectivity and can relay encrypted WireGuard traffic through DERP where a direct path cannot be established. DERP relays do not terminate the WireGuard encryption and therefore cannot read the carried traffic. Clients maintain DERP-map information and can move among relay regions. [15][^15]

Statute may eventually expose Tailscale path diagnostics for observability—“this upstream is going through DERP”—but **DERP is not health**. A relayed HTTP backend can be perfectly healthy.

### Tailscale HTTPS and SSH

Tailscale HTTPS is useful, but it should be described accurately.

Tailscale can obtain publicly trusted Let's Encrypt certificates for eligible Tailscale `*.ts.net` names. MagicDNS and the tailnet's HTTPS feature must be enabled. The certificate's private key is generated locally; Tailscale does not receive that private key. These public names are visible through Certificate Transparency, so this is not a mechanism for hiding internal machine names. [16][^16]

The LocalAPI exposes certificate acquisition/caching through a `GetCertificate`-style API suitable for `tls.Config.GetCertificate`, and `tsnet.ListenTLS` provides an even higher-level integration. [11][^11] [10][^10]

Therefore an eventual Statute integration could look conceptually like:

```go
statute.HTTPS(":443",
    statuteTS.Certificate(),
)
```

or simply use a TLS-enabled `tsnet` listener.

But Tailscale HTTPS is **not an arbitrary short-lived X.509 certificate issuer** for Statute's own mTLS clients. It obtains ordinary server certificates for Tailscale DNS names.

Likewise, Tailscale SSH is an identity-aware SSH access feature built around tailnet identity and policy; it is not a generic short-lived X.509 CA that Statute should use to mint HTTP client certificates. Tailscale SSH policy can be updated centrally and uses Tailscale identity rather than requiring distribution of conventional SSH credentials. [17][^17]

For Statute #82-style HTTP mTLS, use proper mTLS. For tailnet user identity, use Tailscale identity. They solve different problems.

## Integration designs for Statute and webserver

### Trusted Tailscale clients

Today `webserver` effectively has:

```go
const cidrTailscale = "100.64.0.0/10"
```

and feeds it into route IP policies.

That is an understandable migration mechanism, but I would distinguish four increasingly strong modes.

| Model                             | Security meaning                                  | Recommendation          |
| --------------------------------- | ------------------------------------------------- | ----------------------- |
| `100.64.0.0/10`                   | source looks like Tailscale CGNAT space           | legacy/coarse           |
| Exact current peer `/32` + `/128` | source matches known device address               | acceptable transitional |
| LocalAPI `WhoIs` identity         | source is a known Tailscale peer with user/tags   | **recommended**         |
| `WhoIs` + app capabilities        | Tailscale has authorized peer for this app action | **best L7 model**       |

Statute already has exactly the useful distinction between a route matcher and a rejection middleware.

`ClientIPs(...)` makes an IP-constrained route fall through if the caller does not match:

```go
statute.Match("/*").
    Host("admin.example.com").
    ClientIPs(trusted...).
    ProxyTo("admin")
```

whereas `AllowIPs(...)` is an enforcing middleware. Current Statute resolves client IP through its listener trusted-proxy policy.

That allows a transitional Admin API integration:

```go
trustedPeers, err := tailscalePeerCIDRs(ctx, tsClient, "tag:admin-client")
if err != nil {
    return statute.Config{}, err
}

routes := statute.Routes{
    statute.Match("/*").
        Host("admin.example.com").
        ClientIPs(trustedPeers...).
        ProxyTo("admin"),

    statute.Match("/*").
        Host("admin.example.com").
        ProxyTo("admin").
        With(statute.BasicAuth(/* ... */)),
}
```

But an eventual Tailscale identity matcher would be semantically better than turning an identity system back into IP ACLs.

### Cloudflare and Tailscale on the same listener

Current Statute's `TrustedProxy` behavior is already well suited to a hybrid ingress.

`TrustedProxy` trusts a forwarded client-IP header **only when the immediate socket peer belongs to one of the declared proxy CIDRs**. Direct peers outside those CIDRs have their own socket address treated as the client and their forwarded headers are ignored.

That means this topology is clean:

```mermaid
flowchart LR
    Internet["Public client"] --> CF["Cloudflare"]
    CF -->|"CF peer IP + CF-Connecting-IP"| S["Statute :443"]

    Peer["Tailscale peer"] --> TS["Tailscale/WireGuard"]
    TS -->|"direct Tailscale source"| S

    S --> LAN["LAN upstream"]
    S --> TPU["Tailscale upstream"]
```

Configure:

```go
statute.HTTPS(":443",
    // TLS...
    statute.TrustedProxy(cloudflareCIDRs...).
        ClientIPHeader("CF-Connecting-IP"),
)
```

Then:

- a Cloudflare connection is allowed to assert `CF-Connecting-IP`;
- a direct Tailscale peer is **not** a trusted proxy and its own socket source remains its client address;
- a malicious direct client cannot add `CF-Connecting-IP` and become somebody else.

I would specifically **not** do this:

```go
statute.TrustedProxy("100.64.0.0/10")
```

unless a Tailscale peer is genuinely acting as an HTTP forwarding proxy.

Tailscale clients are clients, not trusted header forwarders.

For actual Tailscale identity, perform `WhoIs` against the direct peer.

### Separate public and tailnet listeners

Even cleaner for sensitive admin applications:

```mermaid
flowchart TB
    Internet --> CF["Cloudflare"]
    CF --> Public["Statute public listener"]

    Tailnet["Authorized tailnet peers"] --> Private["Statute tsnet/private listener"]

    Public --> PublicApps["public applications"]
    Private --> PrivateApps["admin/private applications"]
```

This completely separates trust domains.

A future API could be:

```go
Config{
    Listeners: statute.Listeners{
        statute.HTTPS(":443",
            statute.AutoTLS(/* public domains */),
            statute.TrustedProxy(cloudflareCIDRs...).
                ClientIPHeader("CF-Connecting-IP"),
        ),

        statuteTS.HTTPS(tsnetServer, ":443"),
    },
}
```

The exact API does not exist today. The architectural point is that **generic external-listener support** in Statute would make it straightforward.

This is probably the model I would choose for an especially sensitive homelab administration surface.

### Dynamic Tailscale peers as Statute upstreams

Suppose multiple machines carry:

```text
tag:statute-upstream
```

and all expose port `8080`.

At startup, webserver can use the Admin API to construct:

```go
statute.Pool{
    Backends: []statute.Backend{
        {Address: "http://100.x.x.1:8080"},
        {Address: "http://100.x.x.2:8080"},
    },
    Strategy: statute.RoundRobin,
    HealthCheck: statute.HealthCheck{
        Path:      "/healthz",
        Interval:  "10s",
        Timeout:   "2s",
        Healthy:   2,
        Unhealthy: 3,
    },
}
```

That maps naturally onto Statute's existing pool model.

But there is an important lifecycle distinction:

```text
build-time/startup Admin API lookup
        ↓
ordinary static Statute Pool
```

is possible today.

```text
peer joins/leaves tailnet
        ↓
runtime Statute Pool changes in place
```

requires a **runtime upstream-provider abstraction** that current static `Upstreams` does not provide. Docker is already a precedent inside Statute for a dynamic provider, but general Tailscale-driven pools would need explicit runtime generation ownership rather than mutating resolved configuration from random goroutines. Current pools are declared as `Upstreams map[string]Pool` and contain concrete `[]Backend` values.

Before building that subsystem, I would ask whether:

```text
svc:my-application
```

solves the same problem more cleanly through Tailscale Services.

### Tailscale-aware health

There are two very different things that could be called “Tailscale health”.

**Application health** should remain Statute's existing HTTP health check:

```go
HealthCheck: statute.HealthCheck{
    Path:      "/healthz",
    Interval:  "10s",
    Timeout:   "2s",
    Healthy:   2,
    Unhealthy: 3,
}
```

If the backend address resolves/dials through Tailscale, this automatically tests:

```text
Statute
 → local Tailscale stack
 → WireGuard / direct or DERP
 → remote Tailscale node
 → backend TCP
 → HTTP server
 → /healthz
```

That is exactly the thing you care about.

The Admin API's `ConnectedToControl` field should **not** be used as application readiness. It says something useful about Tailscale control connectivity; it does not prove that port 8080 is serving a healthy application. The official device object deliberately exposes control connectivity separately from service/application state. [2][^2]

Likewise, Tailscale path diagnostics such as direct-versus-relayed connectivity can become observability later, but should not automatically demote a backend merely for using DERP.

### On-demand Docker workloads and auth keys

Statute #90 adds exactly the relevant lifecycle:

```text
request
  → dormant workload
  → start
  → prove readiness
  → proxy
  → idle
  → stop
```

with strict code-owned authority and single-flight startup.

There are two Tailscale variants.

#### Persistent node identity

The preferred model is:

```text
container state volume contains Tailscale state
             │
container stops
             │
state remains
             │
container starts
             ↓
same node identity reconnects
```

No Admin API write credential is needed. No auth key needs to cross the Statute/container boundary for every wakeup.

#### Disposable ephemeral node identity

Only when the workload itself is disposable:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Statute
    participant API as Tailscale API
    participant D as Docker workload
    participant T as Tailnet

    C->>S: HTTP request
    S->>S: Workload Dormant
    S->>API: Create one-off ephemeral auth key
    API-->>S: auth key
    S->>D: Start with transient credential
    D->>T: Enroll with key
    S->>D: Wait for readiness
    D-->>S: Ready
    S->>D: Proxy original request
    S-->>C: Response
```

Here I would use a **separate OAuth client with only the `auth_keys` authority and only the permitted workload tag set**, not the read-only inventory OAuth identity. Tailscale supports scoped auth-key creation through its OAuth trust model. [4][^4] [5][^5]

This gives #90 a very explicit authority declaration conceptually:

```go
statute.Docker().
    OnDemand("reports",
        statute.OnDemand{
            IdleAfter: "15m",
            // ...
        },
    )
```

plus separate webserver-owned bootstrap machinery:

```go
tailscaleBootstrap := NewBootstrapper(TailscaleBootstrapConfig{
    Credential: authKeyIssuerCredential,
    Tags:       []string{"tag:on-demand-workload"},
})
```

I would **not** let a Docker label name an arbitrary Tailscale tag. That would violate #90's existing design principle that labels cannot grant Statute authority it did not receive through compiled code.

## Implementation recipes

### Official Go client setup

For long-running webserver inventory, use the current official v2 client rather than the older client packages:

```go
package tailscaleinventory

import (
    "errors"
    "os"

    tailscale "tailscale.com/client/tailscale/v2"
)

func NewClient() (*tailscale.Client, error) {
    id := os.Getenv("TAILSCALE_OAUTH_CLIENT_ID")
    secret := os.Getenv("TAILSCALE_OAUTH_CLIENT_SECRET")

    if id == "" || secret == "" {
        return nil, errors.New("Tailscale OAuth credentials are not configured")
    }

    return &tailscale.Client{
        Tailnet: "-",
        Auth: &tailscale.OAuth{
            ClientID:     id,
            ClientSecret: secret,
            Scopes: []string{
                "devices:core:read",
            },
        },
    }, nil
}
```

The package name/import and OAuth structure are from Tailscale's current official v2 API client; granular `devices:core:read` comes from the current trust-credentials API model. [2][^2] [5][^5]

A deployment supporting federated workload identity should substitute federation rather than storing `TAILSCALE_OAUTH_CLIENT_SECRET`; the official client also supports an `IdentityFederation` authentication implementation. [2][^2]

### Listing peers

The official API client makes this straightforward:

```go
func ListPeers(
    ctx context.Context,
    client *tailscale.Client,
) ([]tailscale.Device, error) {
    devices, err := client.Devices().List(ctx)
    if err != nil {
        return nil, fmt.Errorf("list Tailscale devices: %w", err)
    }

    return devices, nil
}
```

For complete route/connectivity fields:

```go
devices, err := client.Devices().List(
    ctx,
    tailscale.WithFields(tailscale.IncludeFieldsAll),
)
```

The client also supports API filters, including tags:

```go
devices, err := client.Devices().List(
    ctx,
    tailscale.WithFilter(
        "tags",
        []string{"tag:statute-upstream"},
    ),
)
```

Those options and the corresponding device representation are implemented by the official client itself. [2][^2]

Raw HTTP equivalent:

```http
GET https://api.tailscale.com/api/v2/tailnet/-/devices
Authorization: Bearer ${ACCESS_TOKEN}
Accept: application/json
```

or, when required:

```http
GET https://api.tailscale.com/api/v2/tailnet/-/devices?fields=all
Authorization: Bearer ${ACCESS_TOKEN}
```

### Resolving exact peer IPs into CIDRs

For a transitional route allow-list, convert every authorized device address into an exact host prefix:

```go
package tailscaleinventory

import (
    "fmt"
    "net/netip"
    "slices"

    tailscale "tailscale.com/client/tailscale/v2"
)

func DeviceCIDRs(
    devices []tailscale.Device,
    requiredTag string,
) ([]string, error) {
    var cidrs []string

    for _, d := range devices {
        if !d.Authorized || !hasTag(d.Tags, requiredTag) {
            continue
        }

        for _, raw := range d.Addresses {
            addr, err := netip.ParseAddr(raw)
            if err != nil {
                return nil, fmt.Errorf(
                    "parse Tailscale address %q for %q: %w",
                    raw,
                    d.Name,
                    err,
                )
            }

            cidrs = append(
                cidrs,
                netip.PrefixFrom(addr, addr.BitLen()).String(),
            )
        }
    }

    slices.Sort(cidrs)
    cidrs = slices.Compact(cidrs)
    return cidrs, nil
}

func hasTag(tags []string, want string) bool {
    return slices.Contains(tags, want)
}
```

This produces `/32` for each Tailscale IPv4 and `/128` for each IPv6 address instead of trusting the entire `100.64.0.0/10` allocation.

Application:

```go
tailscaleCIDRs, err := DeviceCIDRs(devices, "tag:admin-client")
if err != nil {
    return statute.Config{}, err
}

route := statute.Match("/*").
    Host("admin.example.com").
    ClientIPs(tailscaleCIDRs...).
    ProxyTo("admin")
```

Statute's current `ClientIPs` matcher is explicitly designed to use verified client-IP resolution and fall through to a later route when the source does not match.

This is a useful migration step, but `WhoIs` is still preferable for long-term authorization because an IP snapshot is only as fresh as the Admin API cache.

### Peer to Statute Pool conversion

For peer-level load balancing, pick **one address per machine** rather than blindly putting both its IPv4 and IPv6 addresses into the pool, which would accidentally weight the same logical node twice.

For example:

```go
package tailscaleinventory

import (
    "fmt"
    "net"
    "net/netip"
    "strconv"

    "statute.kjanat.dev"
    tailscale "tailscale.com/client/tailscale/v2"
)

func PoolFromDevices(
    devices []tailscale.Device,
    requiredTag string,
    scheme string,
    port uint16,
) (statute.Pool, error) {
    backends := make([]statute.Backend, 0, len(devices))

    for _, device := range devices {
        if !device.Authorized || !hasTag(device.Tags, requiredTag) {
            continue
        }

        addr, ok := preferredAddress(device.Addresses)
        if !ok {
            continue
        }

        hostPort := net.JoinHostPort(
            addr.String(),
            strconv.Itoa(int(port)),
        )

        backends = append(backends, statute.Backend{
            Address: scheme + "://" + hostPort,
        })
    }

    if len(backends) == 0 {
        return statute.Pool{}, fmt.Errorf(
            "no authorized Tailscale devices with tag %q",
            requiredTag,
        )
    }

    return statute.Pool{
        Backends: backends,
        Strategy: statute.RoundRobin,
        HealthCheck: statute.HealthCheck{
            Path:      "/healthz",
            Interval:  "10s",
            Timeout:   "2s",
            Healthy:   2,
            Unhealthy: 3,
        },
        PassiveHealthCheck: statute.PassiveHealthCheck{
            FailureWindow: "30s",
            MaxFailures:   3,
        },
    }, nil
}

func preferredAddress(raw []string) (netip.Addr, bool) {
    // Prefer IPv4 initially to keep the deployment behavior predictable.
    // Supporting IPv6-first policy can be made configurable later.
    var fallback netip.Addr

    for _, s := range raw {
        ip, err := netip.ParseAddr(s)
        if err != nil {
            continue
        }

        if ip.Is4() {
            return ip, true
        }
        if !fallback.IsValid() {
            fallback = ip
        }
    }

    return fallback, fallback.IsValid()
}
```

Then:

```go
pool, err := PoolFromDevices(
    devices,
    "tag:statute-upstream",
    "http",
    8080,
)
if err != nil {
    return statute.Config{}, err
}

cfg.Upstreams["application"] = pool
```

Statute currently supports exactly this pool shape, including active and passive health policy.

The `10s`, `2s` and `30s` durations above are **suggested defaults for an ordinary LAN/tailnet HTTP service**, not Tailscale requirements. They should become deployment policy.

For services where MagicDNS is sufficient, I would simplify it to:

```go
statute.Pool{
    Backends: []statute.Backend{
        {
            Address: "http://application.example-tailnet.ts.net:8080",
        },
    },
}
```

and avoid the Admin API dependency entirely. MagicDNS provides the name-to-device indirection. [8][^8]

### Tagging a device

The official SDK exposes:

```go
err := client.Devices().SetTags(
    ctx,
    nodeID,
    []string{
        "tag:statute-upstream",
    },
)
if err != nil {
    return fmt.Errorf("set Tailscale device tags: %w", err)
}
```

which corresponds to:

```http
POST https://api.tailscale.com/api/v2/device/{nodeID}/tags
Authorization: Bearer ${ACCESS_TOKEN}
Content-Type: application/json

{
  "tags": [
    "tag:statute-upstream"
  ]
}
```

The official client recommends the modern `NodeID` over the legacy numeric device ID. [2][^2]

This operation is far more security-sensitive than device listing because **changing tags changes machine identity/authorization**. Tags are not decorative metadata. [6][^6]

I would therefore keep tagging out of the normal Statute runtime. Put it in explicit provisioning/admin tooling unless there is a concrete reason that webserver itself must own device identity.

### Creating a one-off ephemeral auth key

The official v2 client defines key creation capabilities directly. [2][^2]

```go
func NewEphemeralAuthKey(
    ctx context.Context,
    client *tailscale.Client,
    tag string,
) (string, error) {
    var caps tailscale.KeyCapabilities

    caps.Devices.Create.Reusable = false
    caps.Devices.Create.Ephemeral = true
    caps.Devices.Create.Preauthorized = true
    caps.Devices.Create.Tags = []string{tag}

    const expiry = 30 * time.Minute // application-selected value

    key, err := client.Keys().CreateAuthKey(
        ctx,
        tailscale.CreateKeyRequest{
            Capabilities:  caps,
            ExpirySeconds: int64(expiry / time.Second),
            Description:   "Statute on-demand workload bootstrap",
        },
    )
    if err != nil {
        return "", fmt.Errorf(
            "create Tailscale ephemeral auth key: %w",
            err,
        )
    }

    if key.Key == "" {
        return "", errors.New("Tailscale returned an empty auth key")
    }

    return key.Key, nil
}
```

Raw request:

```http
POST https://api.tailscale.com/api/v2/tailnet/-/keys
Authorization: Bearer ${ACCESS_TOKEN}
Content-Type: application/json
```

```json
{
  "capabilities": {
    "devices": {
      "create": {
        "reusable": false,
        "ephemeral": true,
        "preauthorized": true,
        "tags": [
          "tag:on-demand-workload"
        ]
      }
    }
  },
  "expirySeconds": 1800,
  "description": "Statute on-demand workload bootstrap"
}
```

The **30-minute expiry is my suggested conservative bootstrap window**, not a Tailscale-prescribed value. The official API type exposes expiry in seconds. [2][^2] Tailscale's user-facing auth-key documentation also treats expiry, one-off/reusable behavior, ephemeral enrollment and preauthorization as separate key properties. [7][^7]

For #90, the secret must never appear in:

- Statute access logs;
- Docker labels;
- Docker inspect-visible permanent environment configuration unless there is no better option;
- metrics;
- error responses;
- process command lines;
- generated config exports.

Prefer an ephemeral secret file or tightly controlled runtime injection, and destroy the bootstrap material after enrollment. Go strings cannot reliably be scrubbed in memory, so reducing lifetime and authority is more meaningful than pretending `key = ""` performs cryptographic erasure.

And again: **do not do any of this for a persistent container that can retain its Tailscale state directory.**

### Polling devices

A robust poller should reconcile full snapshots:

```go
func RunDeviceReconciler(
    ctx context.Context,
    client *tailscale.Client,
    trigger <-chan struct{},
    apply func([]tailscale.Device) error,
) error {
    // Suggested value, not a Tailscale requirement.
    ticker := time.NewTicker(time.Minute)
    defer ticker.Stop()

    reconcile := func() error {
        reqCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
        defer cancel()

        devices, err := client.Devices().List(reqCtx)
        if err != nil {
            return fmt.Errorf("refresh Tailscale devices: %w", err)
        }

        if err := apply(devices); err != nil {
            return fmt.Errorf("apply Tailscale inventory: %w", err)
        }

        return nil
    }

    if err := reconcile(); err != nil {
        return err
    }

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()

        case <-ticker.C:
            if err := reconcile(); err != nil {
                // Record failure and retain the last-known-good snapshot.
                // Do not replace it with an empty inventory.
                log.Printf("Tailscale reconciliation failed: %v", err)
            }

        case <-trigger:
            if err := reconcile(); err != nil {
                log.Printf("Tailscale reconciliation failed: %v", err)
            }
        }
    }
}
```

I would start with **60-second polling** if there is no webhook. With webhooks, make event delivery the fast invalidation path and retain a **five-minute full poll** as reconciliation insurance. Those intervals are deployment recommendations; Tailscale does not prescribe them.

### Webhook verification and reconciliation

A minimal verifier should operate on the exact request body used in the signature, reject stale timestamps, and use `hmac.Equal`. This follows Tailscale's documented verification procedure. [3][^3]

Conceptually:

```go
func verifyTailscaleWebhook(
    secret []byte,
    signatureHeader string,
    body []byte,
    now time.Time,
) error {
    values := map[string]string{}

    for _, part := range strings.Split(signatureHeader, ",") {
        key, value, ok := strings.Cut(strings.TrimSpace(part), "=")
        if !ok {
            return errors.New("malformed webhook signature")
        }
        values[key] = value
    }

    timestampText := values["t"]
    signatureText := values["v1"]

    if timestampText == "" || signatureText == "" {
        return errors.New("missing webhook timestamp or signature")
    }

    timestamp, err := strconv.ParseInt(timestampText, 10, 64)
    if err != nil {
        return fmt.Errorf("parse webhook timestamp: %w", err)
    }

    eventTime := time.Unix(timestamp, 0)

    // Five minutes follows the replay window suggested by Tailscale's docs.
    if delta := now.Sub(eventTime); delta > 5*time.Minute ||
        delta < -5*time.Minute {
        return errors.New("webhook timestamp outside accepted window")
    }

    supplied, err := hex.DecodeString(signatureText)
    if err != nil {
        return fmt.Errorf("decode webhook HMAC: %w", err)
    }

    mac := hmac.New(sha256.New, secret)
    _, _ = io.WriteString(mac, timestampText)
    _, _ = io.WriteString(mac, ".")
    _, _ = mac.Write(body)

    if !hmac.Equal(mac.Sum(nil), supplied) {
        return errors.New("invalid webhook signature")
    }

    return nil
}
```

The route can already be hosted by Statute using its in-process handler action:

```go
statute.Match("/_internal/tailscale-webhook").
    Host("hooks.example.com").
    Handle(webhookHandler)
```

`Route.Handle(http.Handler)` is an existing Statute action and composes with normal middleware.

The handler itself should merely:

```text
read bounded body
 → authenticate HMAC
 → validate timestamp
 → optionally decode enough to log event type
 → send one item into a buffered reconcile channel
 → 2xx
```

rather than blocking webhook delivery while it calls the Admin API.

A channel of capacity one is almost ideal:

```go
select {
case reconcile <- struct{}{}:
default:
    // A reconcile is already queued. That's enough.
}
```

Ten events in a burst should generally mean **one new authoritative snapshot**, not ten API calls.

### LocalAPI `WhoIs` middleware

This is the integration I would implement before dynamic peer pools.

At request time, use the socket peer:

```text
r.RemoteAddr
```

not:

```text
X-Forwarded-For
X-Real-IP
CF-Connecting-IP
X-Tailscale-User
```

as the input to LocalAPI identity lookup.

Conceptually:

```go
func TailscaleIdentity(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Pseudocode: exact destination-aware method selection depends
        // on whether this is a normal Tailscale IP or a Tailscale Service.
        who, err := localClient.WhoIsForIP(
            r.Context(),
            r.RemoteAddr,
            localTailnetDestination,
        )
        if err != nil {
            http.Error(w, "Tailscale identity required", http.StatusForbidden)
            return
        }

        ctx := context.WithValue(
            r.Context(),
            tailscaleIdentityKey{},
            who,
        )

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

Current LocalAPI exposes `WhoIs` functionality including destination-aware lookup that can return application capabilities relevant to a destination. Tailscale recommends LocalAPI over shelling out to `tailscale whois` in production application integrations. [11][^11] [1][^1]

A Statute surface might eventually be:

```go
statute.Match("/*").
    Host("admin.example.com").
    With(
        statuteTS.RequirePeer(),
        statuteTS.RequireCapability(
            "example.com/cap/statute",
            "admin",
        ),
    ).
    ProxyTo("admin")
```

or:

```go
statuteTS.Policy{
    Capability: "example.com/cap/statute",
    Predicate: func(values []json.RawMessage) bool {
        // application-owned interpretation
    },
}
```

I would keep the capability payload application-defined. Statute should **not** invent a universal schema for Tailscale app capabilities.

### Mapping identity into upstream headers

Sometimes the upstream application wants identity.

Do not accept:

```http
X-Tailscale-User: alice@example.com
```

from the client and pass it through.

Instead:

```text
client-supplied identity headers
          ↓
        REMOVE
          ↓
LocalAPI WhoIs from verified socket peer
          ↓
generate trusted headers
          ↓
backend
```

Conceptually:

```http
X-Statute-Tailscale-User: alice@example.com
X-Statute-Tailscale-Node: workstation.example.ts.net
```

This should be opt-in and documented as a **trusted reverse-proxy contract**. The backend must only be reachable through Statute or must otherwise refuse caller-controlled versions of those headers.

Statute already has request-header set/remove middleware primitives, so once Tailscale identity becomes available in request context, dynamic header injection is the remaining missing abstraction; current static request-header middleware alone cannot render values from request identity. `webserver` already makes significant use of Statute's route middleware composition.

## Security and operations

### Threat model

The security model should start from the fact that four different trust boundaries exist:

```mermaid
flowchart TB
    Public["Public Internet"] --> CF["Cloudflare trust boundary"]
    Tail["Tailnet peers"] --> TS["Tailscale identity boundary"]

    CF --> S["Statute"]
    TS --> S

    S --> API["Tailscale Admin API"]
    S --> U["Private upstreams"]

    API --> CP["Tailscale control plane"]
```

Cloudflare answers:

> Which public source did Cloudflare observe?

Tailscale answers:

> Which cryptographic tailnet identity owns this connection?

The Admin API answers:

> What is the current administrative state of the tailnet?

Statute answers:

> Given that identity and this HTTP request, what application route/policy applies?

Mixing those boundaries is where subtle vulnerabilities happen.

### Security checklist

| Risk                             | Bad design                                       | Recommended control                                                          |
| -------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------- |
| OAuth secret theft               | one all-powerful OAuth credential                | federation where available; otherwise separate least-privilege OAuth clients |
| OAuth bearer replay              | expose/log one-hour token                        | TLS, never log, let client refresh, revoke root credential when compromised  |
| API access-token theft           | long-lived token embedded in image               | prefer OAuth/federation                                                      |
| Auth-key theft                   | reusable broad-tag auth key                      | one-off, ephemeral, narrow tag, shortest practical expiry                    |
| Excessive key issuer authority   | inventory daemon can mint arbitrary nodes        | distinct `auth_keys` OAuth credential/tag authority                          |
| Webhook forgery                  | trust JSON because endpoint is obscure           | HMAC-SHA256 verification                                                     |
| Webhook replay                   | verify HMAC only                                 | timestamp freshness window + HMAC                                            |
| Webhook duplicate delivery       | event mutates local state                        | idempotent full-snapshot reconcile                                           |
| User header spoofing             | trust `X-Tailscale-*`                            | derive identity from socket peer through LocalAPI                            |
| Forwarded-IP spoofing            | trust CF header globally                         | current Statute `TrustedProxy` immediate-peer verification                   |
| Broad Tailscale IP trust         | `100.64.0.0/10 == trusted user`                  | `WhoIs`; transitional exact device `/32`/`/128`                              |
| Stale authorization cache        | cached Admin API peer set for hours              | use local Tailscale identity/policy for authorization                        |
| ACL-engine drift                 | parse policy file yourself                       | let Tailscale evaluate policy/capabilities                                   |
| Tag escalation                   | automatically tag arbitrary discovered node      | explicit provisioning authority only                                         |
| Private-host disclosure          | publish internal `*.ts.net` HTTPS names casually | remember public cert names are visible in CT                                 |
| Docker label escalation          | label requests privileged Tailscale tag          | #90 code-owned authority only                                                |
| Admin API outage                 | every HTTP request depends on cloud              | keep API out of data path                                                    |
| Control-plane error empties pool | replace cache with empty result                  | atomic last-known-good snapshot                                              |
| Duplicate key issuance           | blindly retry `POST /keys`                       | do not automatically retry non-idempotent minting                            |
| Backend header trust             | backend also publicly reachable                  | restrict backend ingress or mutually authenticate proxy                      |

These controls follow Tailscale's own distinction between API trust credentials, device/tag identities, webhook HMAC verification and local application-capability integration. [5][^5] [3][^3] [1][^1]

### The `100.64.0.0/10` problem

It is worth being precise here: I would not call the current approach inherently broken.

If Linux routing ensures that packets claiming a 100.64/10 address can only arrive through the Tailscale interface, then the CIDR is useful as:

> “this packet arrived from somewhere in the Tailscale address space reachable by this host.”

But that still collapses the entire tailnet identity model down to one giant boolean:

```text
Tailscale-ish = yes/no
```

Current `webserver` does exactly that for selected routes by including its Tailscale CIDR constant in `AllowIPs`.

Tailscale already knows much more:

```text
peer
├── node identity
├── user OR tags
├── policy relationship to destination
└── application capabilities
```

so throwing that away is unnecessary once integration work starts.

### Cache semantics and offline behavior

There should be **different staleness policies for authorization and discovery**.

For authorization:

```text
LocalAPI WhoIs / Tailscale policy
        ↓
request authorization
```

Do not rely on a five-minute Admin API device cache if quick revocation matters.

For upstream discovery:

```text
Admin API snapshot
        ↓
last-known-good backend membership
        +
Statute active/passive health
```

This can tolerate stale metadata considerably better because an unavailable backend will still fail actual network/application health checks. Statute already distinguishes active and passive health and can keep real traffic outcomes separate from inventory.

I would start with:

| Setting                                        |                  Suggested initial value | Status                         |
| ---------------------------------------------- | ---------------------------------------: | ------------------------------ |
| Admin API request timeout                      |                                      5 s | recommendation                 |
| Inventory poll without webhooks                |                                     60 s | recommendation                 |
| Full poll with webhooks                        |                                    5 min | recommendation                 |
| Webhook event debounce                         |                                   500 ms | recommendation                 |
| Webhook replay window                          |                                    5 min | aligned with Tailscale example |
| Backend active health interval                 |                                     10 s | recommendation                 |
| Backend health timeout                         |                                      2 s | recommendation                 |
| Failed API refresh behavior                    |                   retain last-known-good | recommendation                 |
| Automatic retry of GET after transient failure |                     yes, bounded/backoff | recommendation                 |
| Automatic retry of auth-key `POST`             | **no** unless idempotency is established | recommendation                 |

Tailscale documents the five-minute webhook replay example and its hourly webhook retry behavior; the other durations above are intentionally application-selected defaults. [3][^3]

### API rate limits and quotas

I did **not** find a current, authoritative, publicly documented fixed numeric quota for the Tailscale Admin API in the official material reviewed for this report.

Therefore Statute should not encode folklore such as:

```go
const tailscaleRequestsPerMinute = 123
```

as though it were an API contract.

Design defensively instead:

```text
2xx
  → success

401/403
  → credential/scope failure
  → no hot-loop retry

404
  → reconcile object disappearance

429
  → honor Retry-After if present
  → exponential backoff + jitter

5xx / timeout
  → bounded retry for idempotent reads
  → preserve last-known-good state
```

For periodic polling, a single device-list request per minute—or preferably webhook-triggered reconciliation plus a slower safety poll—is already a tiny control-plane footprint.

Mutation requests deserve stricter behavior. In particular, creating an auth key may yield a fresh secret; unless Tailscale explicitly provides an idempotency mechanism for that request, a connection timeout after submission is ambiguous:

```text
Did the API never receive it?
or
Did it create a secret whose response we lost?
```

Blind retry can mint multiple credentials. Treat that as an uncertain operation requiring reconciliation rather than generic HTTP retry logic.

### Header spoofing and proxy composition

Statute's present `TrustedProxy` design is fundamentally correct: forwarding headers become authoritative only based on the immediate peer.

Extend the same principle to Tailscale:

```text
CF-Connecting-IP
    trusted only because immediate peer ∈ Cloudflare proxy set

Tailscale user/tag/capability
    trusted only because immediate connection resolves via Tailscale LocalAPI

ordinary X-Tailscale-* request header
    never trusted merely because it exists
```

There should be no generic:

```go
TrustHeader("X-Tailscale-User")
```

feature.

If Tailscale Serve or another trusted Tailscale proxy is deliberately forwarding capability headers, then that intermediary itself becomes a verified trusted proxy boundary and Statute must explicitly model that topology. Tailscale documents Serve as one mechanism capable of forwarding app capability data, but LocalAPI/tsnet is preferable when Statute itself can inspect the peer directly. [1][^1]

### Testing strategy

This integration needs several test layers because mock-HTTP tests alone can miss the security boundary.

At the pure unit level, test:

```text
Device[]
  → approved/tag filtered
  → exact CIDRs
  → backend pool

webhook signature
  → valid
  → wrong secret
  → modified body
  → stale timestamp
  → future timestamp
  → malformed header

capability payload
  → allowed
  → absent
  → malformed
  → wrong route
```

At the fake-API level, run an `httptest.Server` as the Admin API and test:

```text
200 snapshot
401 expired/revoked credential
403 insufficient scope
429 + Retry-After
500 burst
request timeout
malformed JSON
empty inventory
duplicate devices
device disappearing between refreshes
```

At the real Tailscale integration level, use an isolated test tailnet or test identities and prove:

```text
peer permitted by Tailscale reaches route
peer denied by Tailscale cannot reach listener
WhoIs produces expected user/tag identity
capability grant appears/disappears correctly
MagicDNS backend works
DERP path still passes health checks
webhook causes reconciliation
revoked/tag-changed peer loses L7 authorization
```

For tsnet work, additionally test two embedded nodes in-process where practical. The very fact that `tsnet` is a Go library is helpful here: Statute can eventually have considerably better end-to-end tests than configurations built entirely around external daemons. Tailscale explicitly supports embedding tailnet nodes in Go programs. [10][^10] [1][^1]

## Recommended roadmap

### The integrations worth implementing first

My priority order would be:

| Priority | Integration                             | Where                         | Why                                                            |
| -------- | --------------------------------------- | ----------------------------- | -------------------------------------------------------------- |
| **P0**   | LocalAPI `WhoIs` identity               | Statute optional integration  | turns Tailscale from “CIDR” into actual identity               |
| **P0**   | application-capability authorization    | Statute optional integration  | gives proper route/L7 authorization without cloning ACL engine |
| **P0**   | MagicDNS upstream support/documentation | webserver                     | effectively free; removes IP coupling                          |
| **P0**   | Cloudflare + Tailscale trust model      | webserver docs/config         | prevents proxy/header trust mistakes                           |
| **P1**   | read-only Admin API inventory           | webserver/library             | devices, tags, addresses, Services                             |
| **P1**   | exact peer-IP snapshot helper           | webserver                     | migration away from blanket `100.64/10`                        |
| **P1**   | signed webhook + reconcile              | webserver                     | fast inventory invalidation                                    |
| **P1**   | Tailscale Services evaluation           | webserver                     | may eliminate need for dynamic pools                           |
| **P2**   | generic external `net.Listener` support | Statute                       | unlocks tsnet cleanly                                          |
| **P2**   | generic custom outbound dialer          | Statute                       | lets proxy traffic use embedded tsnet                          |
| **P2**   | `statute/tailscale` tsnet adapter       | integration module            | true one-binary private edge                                   |
| **P2**   | dynamic backend-provider abstraction    | Statute                       | only if Services cannot satisfy discovery                      |
| **P3**   | Tailscale HTTPS cert provider           | integration module            | convenient private TLS                                         |
| **P3**   | #90 ephemeral auth-key bootstrap        | webserver/Statute integration | specialized disposable-workload feature                        |
| **P3**   | direct/DERP path diagnostics            | observability                 | useful, not authorization/readiness                            |

The first Statute-side implementation I would prototype is therefore **not an Admin API client**.

It is approximately:

```go
package tailscaleauth

type Identity struct {
    NodeName string
    User     string
    Tags     []string
    // Application capabilities in their Tailscale-provided representation.
    Capabilities map[string][]json.RawMessage
}

func Middleware(client WhoIsClient, policy Policy) statute.Middleware
```

with an internal flow:

```mermaid
flowchart TD
    Req["HTTP request"] --> Peer["Read actual socket peer"]
    Peer --> W["LocalAPI WhoIs"]
    W --> Found{"Tailnet peer?"}
    Found -->|No| Mode{"Policy mode"}
    Mode -->|Required| Deny["403"]
    Mode -->|Optional| Next["Continue as public request"]
    Found -->|Yes| Caps["Extract identity + evaluated capabilities"]
    Caps --> Policy["Evaluate route-owned requirement"]
    Policy -->|No| Deny
    Policy -->|Yes| Context["Put sanitized identity in request context"]
    Context --> Next
```

The proposed API should make required/optional semantics explicit because a hybrid public/Tailscale listener legitimately sees both kinds of client.

Then add capability matching:

```go
statute.Match("/*").
    Host("private.example.com").
    With(
        tailscaleauth.Require(
            tailscaleauth.Capability("example.com/cap/statute"),
        ),
    ).
    ProxyTo("private")
```

Tailscale's custom-capability system exists specifically to let applications implement permissions beyond network-level reachability, and LocalAPI/tsnet are the officially documented programmatic integration mechanisms. [1][^1]

### What belongs in webserver rather than Statute

Keep deployment policy local:

```text
which Tailscale tags identify Kaj's trusted clients
which services are private
which OAuth credential is mounted
which tailnet Service corresponds to which internal app
whether stale discovery fails startup
polling/cache intervals
which #90 workloads may receive an enrollment identity
```

Those are webserver decisions.

The current webserver's concrete allow-list topology is already deployment-specific and should remain there.

### What belongs upstream in Statute

I see four generic framework capabilities that Tailscale makes especially compelling.

**External listener support.**

Instead of teaching core about tsnet:

```go
statute.TailscaleListener(...)
```

teach it:

```go
statute.FromListener(listener)
```

or a lifecycle-aware equivalent. Then the Tailscale adapter can own the `tsnet.Server`.

**Custom upstream dialing.**

Current `Transport` exposes conventional HTTP transport tuning and backend TLS behavior but no general externally supplied dialer. A custom dialer/provider abstraction would let `tsnet.Dial` carry upstream traffic without forcing a host-wide Tailscale network stack.

**Request identity/context middleware hooks.**

Existing middleware composition is already suitable structurally. The Tailscale package can enrich request context and enforce identities/capabilities without Statute core understanding Tailscale objects.

**Dynamic backend source**, eventually.

Only add this after proving peer-level discovery is needed despite MagicDNS and Services. It should be generic enough for Consul, DNS SRV, static-file watchers or another future provider, and should inherit the generation/lifecycle discipline already required by Docker dynamic state and #90 rather than permitting arbitrary mutation of `Pool.Backends`.

### What I would deliberately not implement

I would avoid four tempting features.

**No Tailscale policy-file interpreter.** Tailscale should remain the policy evaluation engine. Application capabilities already solve the L7 case much more cleanly. [1][^1]

**No automatic device tagging during ordinary discovery.** Tagging changes authority and machine identity; inventory should be read-only by default. [6][^6]

**No Admin API dependency per HTTP request.** LocalAPI/tsnet is the correct data-plane integration. [1][^1]

**No assumption that every `100.64/10` address means “trusted”.** Retain it only as a compatibility/network-location rule where intentionally desired; upgrade actual authorization to peer identity or application capability.

### The end-state I would target

The polished experience could ultimately look roughly like this:

```go
func config() statute.Config {
    tsIdentity := statuteTS.Identity(
        statuteTS.LocalAPI(),
    )

    return statute.Config{
        Upstreams: statute.Upstreams{
            "grafana": {
                // Reached over MagicDNS / Tailscale networking.
                Backends: []statute.Backend{
                    {
                        Address: "http://grafana.tailnet-name.ts.net:3000",
                    },
                },
                HealthCheck: statute.HealthCheck{
                    Path:     "/api/health",
                    Interval: "10s",
                    Timeout:  "2s",
                },
            },
        },

        Routes: statute.Routes{
            statute.Match("/*").
                Host("grafana.example.com").
                With(
                    tsIdentity.RequireCapability(
                        "example.com/cap/statute",
                        statuteTS.MatchJSON(
                            `{"routes":["grafana"]}`,
                        ),
                    ),
                ).
                ProxyTo("grafana"),
        },
    }
}
```

while tailnet policy says, independently:

```json
{
  "tagOwners": {
    "tag:statute-edge": ["group:operators"]
  },

  "grants": [
    {
      "src": ["group:operators"],
      "dst": ["tag:statute-edge"],
      "ip": ["tcp:443"],
      "app": {
        "example.com/cap/statute": [
          {
            "routes": ["grafana"]
          }
        ]
      }
    }
  ]
}
```

The policy syntax above is illustrative, but the underlying model—custom domain-scoped application capabilities delivered through `tsnet`/LocalAPI—is an explicit Tailscale feature. [1][^1]

That arrangement preserves the best properties of both projects:

```text
Tailscale owns:
  identity
  keys
  encrypted connectivity
  NAT traversal / DERP
  tailnet network policy
  groups
  tags
  service identity
  capability grants

Statute owns:
  HTTP listeners
  host/path routing
  middleware
  reverse proxying
  pools
  HTTP health
  application-level capability requirements
  public/Tailscale ingress composition

webserver owns:
  the actual deployment policy
  which routes require which capability
  which internal services correspond to which upstreams
  credentials and operational defaults
```

That is a much stronger integration than simply replacing:

```go
"100.64.0.0/10"
```

with a periodically refreshed list of `/32`s.

The latter is a perfectly sensible **first migration patch**. But the strategic feature is **Tailscale identity as a first-class request principal**.

And from a product perspective it fits Statute unusually well: `tsnet` itself is built around putting an entire Tailscale identity/network stack into a Go binary, while Statute is built around putting the entire edge configuration into a Go binary. Tailscale's own application-capability documentation explicitly highlights that single-binary `tsnet` deployment model. [1][^1]

The result can become something Caddy/Traefik-style configuration usually does not express nearly as naturally:

```go
// Network identity and L7 authorization are typed application concerns,
// while Tailscale remains the cryptographic identity/policy authority.
statute.Match("/admin/*").
    With(
        tailscale.RequireCapability(
            "example.com/cap/statute",
            "admin",
        ),
    ).
    ProxyTo("control-plane")
```

That, to me, is the integration worth designing Statute around.

## Sources

1. [Application capabilities (Tailscale Docs)][^1]
2. [Package tailscale.com/client/tailscale/v2][^2]
3. [Webhooks (Tailscale Docs)][^3]
4. [OAuth clients (Tailscale Docs)][^4]
5. [Trust credentials (Tailscale Docs)][^5]
6. [Group devices with tags (Tailscale Docs)][^6]
7. [Auth keys (Tailscale Docs)][^7]
8. [MagicDNS (Tailscale Docs)][^8]
9. [Syntax reference for the tailnet policy file (Tailscale Docs)][^9]
10. [tsnet.Server (Tailscale Docs)][^10]
11. [Package tailscale.com/client/local][^11]
12. [caddy-tailscale README][^12]
13. [Subnet routers (Tailscale Docs)][^13]
14. [Exit nodes (Tailscale Docs)][^14]
15. [DERP servers (Tailscale Docs)][^15]
16. [Enabling HTTPS (Tailscale Docs)][^16]
17. [Tailscale SSH (Tailscale Docs)][^17]

[^1]: <https://tailscale.com/docs/features/access-control/grants/grants-app-capabilities>
[^2]: <https://pkg.go.dev/tailscale.com/client/tailscale/v2>
[^3]: <https://tailscale.com/docs/features/webhooks>
[^4]: <https://tailscale.com/docs/features/oauth-clients>
[^5]: <https://tailscale.com/docs/reference/trust-credentials>
[^6]: <https://tailscale.com/docs/features/tags>
[^7]: <https://tailscale.com/docs/features/access-control/auth-keys>
[^8]: <https://tailscale.com/docs/features/magicdns>
[^9]: <https://tailscale.com/docs/reference/syntax/policy-file>
[^10]: <https://tailscale.com/docs/reference/tsnet-server-api>
[^11]: <https://pkg.go.dev/tailscale.com/client/local>
[^12]: <https://github.com/tailscale/caddy-tailscale/blob/main/README.md>
[^13]: <https://tailscale.com/docs/features/subnet-routers>
[^14]: <https://tailscale.com/docs/features/exit-nodes>
[^15]: <https://tailscale.com/docs/reference/derp-servers>
[^16]: <https://tailscale.com/docs/how-to/set-up-https-certificates>
[^17]: <https://tailscale.com/docs/features/tailscale-ssh>
