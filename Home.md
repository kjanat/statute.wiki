statute is a reverse proxy framework where routing topology, TLS material,
upstream pools, and middleware are Go values. You write a `main.go`, you
`go build`, and you ship a single binary that boots, validates, and serves.
There is no runtime config file, no hot reload, and no module loader.

```go
package main

import "statute.kjanat.dev"

func main() {
    statute.Main(statute.Config{
        Listeners: statute.Listeners{
            statute.HTTP(":80").RedirectTo("https"),
            statute.HTTPS(":443",
                statute.AutoTLS("example.com").
                    Email("ops@example.com").
                    Storage("/var/lib/statute/certs"),
                statute.HTTP2(),
            ),
        },
        Upstreams: statute.Upstreams{
            "api": statute.Pool{
                Backends: []statute.Backend{
                    {Address: "10.0.0.1:8080"},
                    {Address: "10.0.0.2:8080"},
                },
                Strategy:    statute.LeastConnections,
                HealthCheck: statute.HealthCheck{Path: "/healthz", Interval: "10s"},
            },
        },
        Routes: statute.Routes{
            statute.Match("/*").ProxyTo("api").With(statute.Timeout("30s")),
        },
    })
}
```

```sh
go get statute.kjanat.dev
```

The API is design-stage and may shift in incompatible ways before 1.0. Pin a
commit.

## Running it

- [Running behind Cloudflare](./Running-behind-Cloudflare). Client IP
  attribution, HTTP-01 against DNS-01, the Cloudflare-side settings each one
  needs, and the failure modes.
- [Docker label discovery](./Docker-label-discovery). The `statute.*` label
  schema, the supported `traefik.*` compatibility subset, and how a discovered
  generation is replaced.
- [Observability](./Observability). Access log fields, metric names, the health
  endpoint, span structure, and sampling.
- [Production deployment](./Production-deployment). Binding low ports without
  root, persistent ACME storage, signal handling, containers, and capacity.

## Choosing it

- [Comparison with nginx, Caddy and Traefik](./Comparison-with-nginx%2C-Caddy-and-Traefik).
  What statute gives up, and when to run something else.

## Working on it

- [Black-box e2e lane](./Black-box-e2e-lane). The boundary the `e2e/` tree
  enforces, how to run a tier locally, and how to write a scenario.
- [Agent development harness](./Agent-development-harness). The architect,
  implementer, and reviewer roles, and the lifecycle analyzer.
- [Design](./Design). What belongs in core, in the Go program that uses it, and
  in an out-of-tree adapter.
- [Research](./Research). Findings on external systems and how they map onto
  statute's architecture.

## Reference

The field-by-field reference lives with the code.

- [Feature reference](https://github.com/kjanat/statute#feature-reference) in
  the README, covering listeners, upstreams, routes, middleware, TLS, HTTP/3,
  and the CLI.
- [API documentation](https://pkg.go.dev/statute.kjanat.dev) on pkg.go.dev.
- [`ARCHITECTURE.md`](https://github.com/kjanat/statute/blob/master/ARCHITECTURE.md),
  the ownership boundaries and runtime invariants a change has to preserve.
- [Runnable examples](https://github.com/kjanat/statute/tree/master/examples),
  from an HTTP-only proxy to a wildcard certificate over DNS-01.
