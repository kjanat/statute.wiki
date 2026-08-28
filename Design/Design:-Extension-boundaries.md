Where statute should grow new surface, and where it should instead expose a
seam and let a Go program do the work. The argument runs from how the
configuration is written, through what that implies for feature requests, to
the concrete interfaces an out-of-tree integration would need.

## Configuration is a Go program

Neovim does not treat Lua as a configuration format. Your editor configuration
*is* a Lua program, which is how it gets functions, modules, loops,
conditionals, package management, and tooling without Neovim designing an
ever-larger declarative language of its own.

```lua
local function map(lhs, rhs)
  vim.keymap.set("n", lhs, rhs, { silent = true })
end
```

Statute makes the same bet on Go. Your infrastructure configuration is a Go
program that constructs a network configuration.

```go
func internalService(hosts []string, upstream string) []statute.Route {
    var routes []statute.Route

    for _, host := range hosts {
        routes = append(routes,
            statute.Match("/*").
                Host(host).
                ProxyTo(upstream).
                With(internalSecurity...),
        )
    }

    return routes
}
```

Go is the macro language, the templating engine, and the abstraction layer.

Statute has one layer Neovim does not. The Go program does not construct a
running proxy directly. It produces a typed configuration value that `Resolve`
normalizes into `resolved.Config`, and only then is a runtime built from it:

```text
Go program  →  surface config  →  Resolve  →  resolved.Config  →  runtime
```

Neovim is closer to `Lua → runtime`. The extra stage is what lets statute keep
the properties normally associated with declarative configuration: deterministic
validation, linting, export, and a dependency graph, on top of a real
programming language's expressiveness.

## The rule

> Add primitives, not a language. Let Go provide the abstractions.

Requests that arrive shaped like language features are the ones to watch:

```text
route groups
conditional middleware
shared host groups
environment-specific policy
generated routes
reusable proxy templates
```

None of those require new statute surface. They are a function, a slice, a map,
and a loop. A `Site` abstraction, a route-group DSL, or TLS-site inheritance
each has to clear a high bar before it earns a place in core, because the test
is whether the same thing reads well in ten lines of ordinary Go. When it does,
that is the extensibility mechanism.

The same rule applies one level up, to vendors:

> Abstract the primitive, not the product.

Cloudflare is not a primitive. Tailscale is not a primitive. Trusted proxying,
authenticated peer identity, network listeners, outbound dialing, certificate
acquisition, and service discovery are primitives.

## Where the seams are today

The current tree has very few. This matters because it bounds what an
integration package could do without a core change.

| Surface | State today |
| --- | --- |
| `Listener` | address plus scheme; no way to supply a `net.Listener` |
| `ListenerOption` | sealed: `applyListener` is unexported |
| `Middleware` | sealed: `statuteMiddleware()` is unexported |
| `Transport` | timeouts and backend TLS; no externally supplied dialer |
| `Route.Handle(http.Handler)` | open |
| `Config.Fallback http.Handler` | open |

An out-of-tree `statute-tailscale` module can therefore serve an
`http.Handler` and nothing else. It cannot contribute a middleware, a listener,
or a dialer. Opening those is the prerequisite for everything below.

## Proposed extension points

Five interfaces cover the cases that keep recurring. Exact shapes are open,
particularly their lifecycle and how they appear in the resolved model.

```go
type ListenerProvider interface {
    Listen(context.Context) (net.Listener, error)
}

type Dialer interface {
    DialContext(ctx context.Context, network, addr string) (net.Conn, error)
}

type IdentityProvider interface {
    Identity(*http.Request) (Principal, error)
}

type CertificateSource interface {
    GetCertificate(*tls.ClientHelloInfo) (*tls.Certificate, error)
}

type BackendProvider interface {
    Snapshot(context.Context) ([]Backend, error)
}
```

Each pays for itself outside any vendor integration. An externally supplied
listener covers systemd socket activation, inherited listeners across a
graceful binary replacement, and tests. A dialer covers Unix sockets, custom
WireGuard networking, test harnesses, and service meshes. A verified principal
covers mTLS and SPIFFE as readily as any overlay network.

## Identity as a primitive

Three unrelated systems produce the same thing. Tailscale's LocalAPI `WhoIs`
maps a socket peer to a node, user, and tags. Cloudflare Access presents a
signed JWT. Client-certificate authentication yields a verified subject.

```text
Tailscale WhoIs   ┐
Cloudflare Access ├─→  Principal
mTLS certificate  ┘
```

```go
type Principal struct {
    Subject string
    Kind    PrincipalKind
    Name    string

    Groups []string
    Labels map[string]string
}
```

Generic policy then exists without naming a vendor:

```go
statute.RequirePrincipal(func(p statute.Principal) bool {
    return slices.Contains(p.Groups, "admins")
})
```

The trust boundary belongs to the adapter, and statute must never assemble a
principal from an untrusted hint. Cloudflare documents that an Access token has
to be cryptographically validated rather than trusted as a header.

```text
socket peer      → LocalAPI                        → verified principal
trusted ingress  → signature-checked Access JWT    → verified principal
TLS handshake    → verified client certificate     → verified principal
```

```text
X-User: kaj      → welcome, Kaj
```

The last one is how a Friday evening turns into a security advisory. This is
the same rule the tree already applies to `TrustedProxy`, where a forwarded
client-IP header becomes authoritative only when the immediate socket peer is a
declared proxy.

## What stays vendor-specific

Normalizing everything destroys the reason to use a given vendor. Tailscale's
application capabilities carry structured, already-evaluated authorization data
that is far richer than user, groups, and tags. Headscale implements much of
the same ACL and grants model and the same tag identity, and documents where it
differs.

So the capability check stays where it belongs, built on the generic identity
mechanism rather than replacing it:

```go
statute.Match("/*").
    With(
        tailscale.RequireCapability("example.com/cap/statute", ...),
    )
```

A vague `statute.RequireGenericNetworkPermission` would serve nobody.

## One vendor is several facets

Treating Tailscale as a single provider forces unrelated decisions together.
Someone may want host `tailscaled` plus LocalAPI identity plus ordinary statute
listeners, without embedding `tsnet` and without granting Admin API access.

```text
tailscale/
├── identity    LocalAPI WhoIs, application capabilities
├── network     tsnet listener and dialer
├── tls         *.ts.net certificate source
├── discovery   devices and services
└── control     OAuth and Admin API
```

Splitting along those lines is also what makes Headscale viable. Hardcoding
"the Tailscale SaaS REST API is the identity system" locks the design in.
Targeting "verified overlay peer identity" lets the same data-plane adapter
serve a client pointed at Headscale while the control-plane facet is swapped.

The payoff for a reader is that swapping providers touches one line:

```go
identity := tailscale.Identity(...)
identity := cloudflare.Access(...)
identity := statute.MTLSIdentity(...)
```

while the routes stay as they were.

## Module boundaries

The extension points belong upstream in `statute.kjanat.dev`. The adapters do
not have to. `tailscale.com/tsnet` pulls in a substantial dependency tree, and
every consumer of the core module would carry it.

```text
statute.kjanat.dev              core, extension points
statute.kjanat.dev/tailscale    separate Go module
```

## Open questions

Each of these has to be answered before an interface lands, not after.

- The sealed interfaces. `Middleware` and `ListenerOption` are closed by
  design. Opening them lets external code inject surface values that `Resolve`
  has never seen. What does validation do with one?
- The resolved model. `ARCHITECTURE.md` makes `resolved.Config` the canonical
  contract consumed by runtime, export, graph, and lint. A `ListenerProvider`
  is a live object, not normalized data. How does export render a listener
  whose address is only known after `Listen` returns?
- Lifecycle ownership. If a provider supplies the listener, who closes it on a
  failed start, and is a second `Start` still retryable?
- Health traffic parity. A pool's active probes share the proxy transport so
  backend TLS cannot drift. A custom dialer has to inherit that property.
