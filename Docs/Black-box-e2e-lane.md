The `e2e/` tree runs the compiled Statute binary across real network
boundaries: separate server, client, and origin processes in Docker
containers on a private network. The smoke matrix covers all four server/client
topologies (`1s1c`, `1s2c`, `2s1c`, `2s2c`); individual regression scenarios
declare their supported topologies. It complements the fast in-process
tests — it proves process boundaries, container networking, signal
handling, multi-instance isolation, and the deployed binary, none of
which `go test ./...` can.

## The boundary

The lane is black-box by contract, and the contract is mechanical:

- Every e2e package is denied `net/http/httptest` and
  `statute.kjanat.dev/internal/...` by a depguard rule in
  `.golangci.yml`.
- Only `e2e/cmd/statute` — the binary under test — may import the
  `statute` package at all. The harness, the actors, and the tests are
  held to a strict allow-list and observe Statute purely over the
  network and through artifacts.
- Readiness is only ever the health endpoint's `/healthz/ready`
  answering 200 over a real socket. A running container, a bound
  listener, or a nil process-launch result never counts.

## Layout

| Path                 | Role                                                                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `e2e/Dockerfile`     | one digest-pinned image per commit holding `/statute`, `/origin`, `/client`                                              |
| `e2e/compose.yml`    | base stack: internal `mesh` network, `origin-1/2`, `statute-1`, `client-1`                                               |
| `e2e/topologies/`    | one override per topology adding `statute-2` / `client-2` with isolated state                                            |
| `e2e/scenarios/`     | scenario overrides and fixtures: Pebble (ACME), an OTel collector, the Docker-socket mount                               |
| `e2e/cmd/statute`    | the binary under test; compiles every scenario's config-as-code, selected by `STATUTE_SCENARIO`                          |
| `e2e/cmd/origin`     | behavior-rich upstream: echo with identity, health toggle, failure budgets, slow/streaming/upgrade endpoints, a journal  |
| `e2e/cmd/client`     | independent request driver: plan execution over HTTP/1.1/2/3, readiness waits, negative probes, streaming/upgrade checks |
| `e2e/harness`        | host-side orchestration: project naming, readiness, artifacts, teardown, the orphan proof                                |
| `e2e/report`         | the JSON plan/report schema between harness and client                                                                   |
| `e2e/testdata/certs` | throwaway checked-in PKI (see its README)                                                                                |
| `e2e/*_test.go`      | the scenarios themselves: `TestSmoke_*` and `TestRegression_*` (PR gate), `TestSoak_*` (scheduled)                       |

Everything carries the `e2e` build tag, so plain `go test ./...` never
compiles the lane and never needs Docker. Lint sees it because
`.golangci.yml` sets `run.build-tags: [e2e]`.

## Running locally

Prerequisites: a local Docker daemon at `/var/run/docker.sock`, Compose v2, and the `go` toolchain.
Nothing publishes a host port and images are digest-pinned, so runs are
parallel-safe within one suite and, after the images are pulled once, offline.

The Go builder uses Docker's [Go 1.27.2 Bookworm Official Image on ECR Public](https://aws.amazon.com/blogs/containers/docker-official-images-now-available-on-amazon-elastic-container-registry-public/).
The observability collector uses [OpenTelemetry's GHCR distribution](https://opentelemetry.io/docs/collector/install/docker/).
Both use tag and multi-architecture digest pins. The Debian builder compiles
all four actors with `CGO_ENABLED=0`; the final distroless Debian 12 runtime
image remains unchanged. The build prints its effective Go version after
reading the module's toolchain policy. These publisher
registries remove Docker Hub's anonymous pull limit from the lane; registry
availability remains a prerequisite. Acquisition failures fail the build or
affected scenario. The lane has no registry fallback or credential requirement.
Renovate's existing `e2e/**` rule keeps updates tag-plus-digest pinned.

The harness resolves Docker's effective selection before creating resources:
`DOCKER_CONTEXT`, then `DOCKER_HOST`, then the selected CLI context. The endpoint
must identify the local socket mounted by the fixtures; `/run/docker.sock` is
accepted when it resolves to that same socket. TCP, SSH, TLS configuration, and
other Unix sockets fail explicitly. Compose and the Engine SDK are pinned to the
resolved endpoint for the run. This prevents topology and container operations
from silently targeting different daemons.

```sh
make test-e2e                 # the four-topology smoke matrix
make test-e2e-regression      # smoke + the deterministic regression set (PR gate)
make test-e2e-soak            # the stress/soak tier
make test-e2e E2E_REPEAT=20   # the orphan/collision audit
make e2e-clean                # recover from a killed run
```

`E2E_REPEAT` (default `1`) multiplies the smoke matrix via `go test
-count`. Because that multiplies wall clock under one fixed budget, each
tier's `go test -timeout` is its own variable: `E2E_TIMEOUT` (default
`30m`, smoke), `E2E_REGRESSION_TIMEOUT` (default `60m`), and
`E2E_SOAK_TIMEOUT` (default `120m`). Raise the matching one whenever you
raise `E2E_REPEAT` or run on a slower machine — a `go test` timeout
panic bypasses teardown and the orphan proofs, which is exactly the
state the lane must never end in. The nightly workflow pairs
`E2E_REPEAT=20` with `E2E_TIMEOUT=240m` for this reason.

One scenario, verbosely:

```sh
make e2e-image
cd e2e && STATUTE_E2E_IMAGE=statute-e2e:$(git -C .. rev-parse --short HEAD) \
  go test -tags e2e -run 'TestRegression_ACMEHTTP01' -timeout 15m -v .
```

## Artifacts

`TestRegression_ScopedClientMTLS` exercises public and client-authenticated SNI
names sharing one TCP/QUIC listener over HTTP/1.1, HTTP/2, and HTTP/3. It verifies
authenticated origin access across equivalent separately declared policies,
missing-certificate TLS rejection, direct access
without a client certificate, and 421 responses for protected HTTP authorities
sent over public-SNI connections. It runs in `make test-e2e-regression` alongside
the listener-wide `TestRegression_ClientMTLS` scenario.

`TestRegression_IngressBeforeRoutingAndPolicy` checks path normalization before
routing and rewrites, unchanged query escapes, alias rejection, and resistance to
forged forwarded headers at ACL and rate-limit boundaries.
`TestRegression_IngressTrailersAndForwardedOperations` checks normalized uploads
through Retry and exactly-once forwarded-header edits. Origins verify trailer
values on every attempt; the journal records each request and its complete
forwarded chain. Both run in `make test-e2e-regression`.

Every run writes `e2e/artifacts/<run-id>/<scenario>/<topology>/`:

- `compose.rendered.yml` — the fully resolved stack,
- `ps.json`, `logs.txt` — container states and all service logs,
- `reports/` — the plans the harness wrote and the structured reports
  the clients wrote back (this directory is the `/reports` bind mount).
- `container-<id>.txt`: state and combined stdout/stderr for dynamically created
  containers still owned at teardown.

CI uploads the whole directory when a job fails. The directory is
git-ignored.

## Cleanup contract

Each harness `Run` shares one official Moby Engine SDK client alongside Compose.
Compose owns the checked-in topology, configuration rendering, and one-shot client
actor launches. The Engine helper owns typed container operations, log reads,
exit waits, and cleanup verification. Dynamic containers are recorded by immutable
ID immediately after creation, before starting them; a failed start retains that
cleanup obligation. They receive project/lane labels and an explicit discovery
opt-out unless the scenario requests discovery.

Teardown runs on success and test failure in a fixed order:
diagnostics first, then tracked dynamic containers, then
`compose down -v --remove-orphans`, then the orphan proof. Any
container, network, or volume of the run's project that survived fails
the test and is then force-removed. API calls and cleanup phases have bounded
deadlines, cleanup has a fresh context, and client connections close last.
Inspection and removal errors fail the test; only an already-removed container's
not-found response is an idempotent success. `TestMain` ends every invocation
with a lane-wide sweep over the `statute.e2e` label that fails the
suite if it reaps anything, and CI repeats that proof in an
`if: always()` step so even a cancelled job cannot leak silently. A
`docker kill`ed harness is recovered with `make e2e-clean`.

Run only one e2e suite invocation per daemon at a time. The lane-wide epilogue can
remove another invocation's containers, even when that invocation is only running
a different test subset. Tests inside one invocation can run concurrently.

## Batched observations

Repeated HTTP observations run inside one `/client wait` invocation with one HTTP
transport. A typed `report.WaitSpec` selects the expected status, body markers,
JSON-pointer comparisons, and consecutive matches. JSON numbers are compared
exactly, including lifecycle counters larger than floating-point integer precision.
Invalid predicates and malformed diagnostic JSON fail immediately. Forbidden body
markers fail immediately on every observed response, including nonmatching statuses.

The actor returns the final matching body for the scenario's remaining assertions;
timeouts include the last observation. Overall and per-request deadlines bound
polling and response reads. TLS roots and client certificates are retained for
HTTPS/mTLS journal checks. Readiness without a specification still requires HTTP
200 from the health endpoint.

Workload checkpoints poll only private diagnostics. Content requests remain
deliberate, one-shot activation or serving assertions. Log and container-state
waits use the reused Engine client, while artifact-file waits stay on the host.

`client probe-negative` defaults to `-expect unavailable`. It validates its
HTTP(S) URL, protocol and positive timeout before probing. TCP refusal or a
connection timeout before contact can establish unavailability; a successful
TCP connection makes TLS, certificate, EOF, protocol and response-stall errors
fail the probe. Any HTTP response, including a redirect, also fails it. HTTP/3
accepts only a handshake timeout or connection refusal without any received
packet; malformed packets and remote QUIC errors establish contact and fail.
DNS and local setup errors never establish unavailability.

Missing-client-certificate scenarios use `-expect tls-rejection` with HTTPS
and trusted server roots. This requires the peer's certificate-required TLS
alert; it rejects an unavailable listener, server-certificate verification
errors, generic handshake failures and successful responses.
For HTTP/1 and HTTP/2, the probe offers the requested ALPN and reads the TLS
alert directly without sending HTTP data: TLS 1.3 client handshake completion
alone does not confirm that the server accepted the client's certificate.

Shutdown scenarios prove the exact container exits successfully after serving,
and the in-flight scenario also proves the response completes during drain.
The corrected-startup scenario proves a failed container exits nonzero and its
replacement actually serves. They do not probe a stopped container's service
name: Docker removes that DNS record, and resolving it cannot demonstrate socket
cleanup. A historical IP can also be reassigned to the next one-shot client.
These process-exit assertions do not prove live-process rollback or reusable
server ownership; those require their own live-process serving/cleanup controls.

## Writing a scenario

1. Add a config builder in `e2e/cmd/statute` and register it in the
   `scenarios` map. Keep the conventional ports (`:8080` http, `:8443`
   https, `:8081` health) so the harness addresses every node the same
   way. Only this package imports `statute`.
2. If the scenario needs supporting services or node settings, add
   `e2e/scenarios/<name>/compose.yml` (digest-pinned images only) and
   pass it to `harness.Start`/`harness.StartServices` as an extra file.
3. Write the test: `harness.Start` (topology and scenario), then
   `AwaitReady`, then client plans via `ExecutePlan` and assertions
   over reports, origin journals (`/admin/requests`), service logs, and
   negative probes. Declare which topologies the scenario runs on by
   iterating them explicitly; assert edges, never aggregate counts.
4. Name it into a tier: `TestSmoke_*` runs on every PR and must stay
   fast; `TestRegression_*` runs nightly and on demand; `TestSoak_*`
   is the scheduled stress tier.

A plan step with `wait` polls its URL using the client's existing status, body,
and JSON predicates. Set `wait.timeout` to a positive duration (default `30s`)
and put the predicates in `wait.spec`. A successful wait records its final body
in the result and immediately advances to the next step. A failed wait stops the
plan. Ordinary request steps accept a `trailers` map alongside `body`; the client
sends those fields at body EOF. Wait steps use GET; use ordinary steps for request counts, headers,
bodies, and concurrency.

The `upstream-tls` regression uses the lane PKI in both directions: Statute
verifies the origin certificate, while `origin-1` requires Statute's client
certificate. Its request journal must contain both proxied traffic and an active
health probe, proving the pool's one TLS transport carries the same server
verification, SNI, Host policy, and client identity on both paths.

Failure semantics are strict on purpose: a missing prerequisite (no
`STATUTE_E2E_IMAGE`, no Docker) fails the test rather than skipping it,
so CI can never silently drop declared coverage.

## Known constraints

- **DNS-01 cannot be hermetic.** `dns01.go` is hard-wired to the
  Cloudflare API with no provider seam, so there is no local-DNS
  equivalent of the Pebble HTTP-01 scenario. The ACME scenario covers
  HTTP-01; DNS-01 remains covered by unit tests against the in-package
  fake.
- **ACME trust is two separate roots.** The Statute container trusts
  Pebble's static HTTPS root via `SSL_CERT_FILE` (which replaces the
  system bundle — fine, that scenario needs no other outbound TLS),
  while the client fetches Pebble's per-run issuance root from the
  management API before verifying the certificate Statute serves.
- **Retry(OnStatus) buffers.** Deciding to re-enter requires holding
  the response, which defeats streaming and hides `http.Hijacker` from
  upgrades. Streaming and upgrade scenarios run on Retry-free routes;
  deployments should shape their routes the same way.
- **Docker discovery uses the host daemon socket.** Discovered backend
  IPs must be routable from the Statute container, which containers
  inside a DinD daemon are not. Every infrastructure service explicitly sets
  `statute.enable=false` alongside its `statute.e2e` cleanup label: the cleanup
  label alone would implicitly enable native discovery. A rendered-Compose
  regression enforces both labels across every rendered topology/overlay
  combination. That render-only check covers labels and Compose merge behavior;
  runnable combinations are declared by each scenario. Intentional
  discovery targets opt in and use project-specific Host and service identities,
  with matching compiled policy keys. This isolates route selection and workload
  authority even when parallel scenarios observe the same daemon. Content probes
  use the project's DNS alias; unmatched-Host probes must receive 404.
- **Docker scenarios use one Statute server.** The `docker`, `workload`, and
  `workload-concurrency` fixtures configure only `statute-1`; their regressions
  run `1s1c`. The harness rejects other server lists and explicit `statute-2`
  startup requests before creating artifacts or invoking Compose. `1s2c` is
  permitted because client count leaves lifecycle ownership unchanged; current
  regression coverage remains `1s1c`. One process must own each governed
  container, even with separate mutation-storage volumes. Observation-only
  discovery can have multiple readers, but these fixtures configure one server.
- **Workload discovery is event-only.** The `workload` scenario leaves
  `Refresh` unset. `TestRegression_DockerOnDemandWorkload` proves adoption,
  idle shutdown, demand activation after an external stop, and adoption after
  an external start against the real daemon. It first creates a stopped container
  and waits for dormant discovery, then starts it externally. Private diagnostics
  must confirm adoption and readiness before any content request. Phase and
  counter checkpoints separate every subsequent lifecycle action, including stop
  settlement before demand or another external start. Demand activations and stop
  counts are exact. Extra observe-only attempts from stale running listings must
  increase both activation and external-start counters equally. Diagnostic and
  serving clients use the shared Engine client to avoid Compose startup between
  checks of the short idle window. For external adoption, a client plan starts
  before the container, waits for readiness, and fetches content in the same
  process. Content requests are single serving assertions:
  polling a routed URL would itself activate a dormant workload and race
  observe-only adoption. Docker inspection additionally proves idle shutdown;
  the final JSON/Prometheus counter checks remain intact. The
  listing/subscription race and ambiguous-stop interleavings use deterministic
  in-process provider tests.

The separate `workload-concurrency` regression starts with a created, stopped
origin and holds HTTP readiness down until all concurrent requests appear as
activation waiters. A test-only `dockerproxy` actor forwards Statute's Docker API
requests to the real host daemon and counts every start call, including duplicate
calls that Docker would answer as already running without emitting another start
event. Only that actor mounts the socket, and its API is not published to the host.
Before readiness is released, the origin journal must contain none of the planned
requests. After release, every client result must succeed and every request ID must
appear exactly once at the origin, with exactly one recorded Docker start call.
The observer is built into the lane image and has no Statute dependency or
production hook. Its forwarding tests also check streamed event delivery.

The `request-buffer` regression scenario checks accepted and rejected uploads over
HTTP/1 and HTTP/2, small uploads with a route maximum larger than the memory
budget, disk spilling, fallback routes and strict resource failure. The
separate origin journal must contain no request rejected for exceeding the size limit or disk budget.
