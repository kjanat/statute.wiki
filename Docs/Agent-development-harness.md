Statute uses a small architecture-first harness for AI-assisted changes. The goal is
not more ceremony. The goal is to stop a locally reasonable PR from quietly moving
behavior onto the wrong shared object and making the next three PRs pay for it.

## Normative inputs

Every agent reads:

1. [`AGENTS.md`](https://github.com/kjanat/statute/blob/HEAD/AGENTS.md) — workflow, stop conditions, and review matrix.
2. [`ARCHITECTURE.md`](https://github.com/kjanat/statute/blob/HEAD/ARCHITECTURE.md) — stable ownership boundaries and runtime
   invariants.
3. The current issue/PR and current target branch — never stale chat memory.

For HTTP protocol work, use the [vendored RFC HTML sources](./Vendored-RFC-sources).
`make check-rfcs` verifies the local corpus offline; fetch explicitly when adding
or refreshing a source. Preserve upstream bytes, cite the RFC section, and check
for subsequent errata and updates separately.

`CLAUDE.md` points Claude-based runners at the same contract. `.claude/agents` and
`.agents/agents` both expose the shared [`agents/`](https://github.com/kjanat/statute/tree/HEAD/agents/) role prompts; the
existing skill symlinks continue to expose [`skills/`](https://github.com/kjanat/statute/tree/HEAD/skills/).

## Recommended flow

Run `make typecheck` to check the repository scripts. Mise selects the tools
from `.mise.toml` and installs npm dependencies when needed before invoking
`tsc --noEmit`.

### CI checks

Build, test, formatting, lint, typecheck and script checks report their own job
results. Research workflows use GitHub's pull-request path filters for shared
tools, dependencies, runtime code and research files. Label changes run a
read-only validation on pull requests; publication runs on master pushes or
manual dispatch.

CodeQL retains its separate aggregate check. Required status checks are managed
in the repository ruleset.

### 1. Freeze the change contract

Run:

```text
/architecture-contract #30
```

The architect is read-only. It identifies the owner, invariants, touched boundaries,
failure semantics, lifecycle/state ownership, required interaction tests, and any
decisions still needed.

If `Decisions required` is not `None`, resolve those decisions before code.

### 2. Implement

Use the existing `/next` workflow or the `statute-implementer` role. The implementer
must treat the accepted contract as fixed. If implementation reveals a missing
architecture decision, it stops instead of quietly changing the contract.

### 3. Open the PR with the contract visible

Use the default template or one of the specialized templates in
`.github/PULL_REQUEST_TEMPLATE/`:

- `lifecycle.md`
- `middleware.md`
- `routing-docker.md`
- `upstream.md`
- `tls-acme.md`
- `observability.md`

The PR body keeps the architecture contract beside the diff, where reviewers and
future agents can actually find it.

### 4. Review independently

Run:

```text
/adversarial-review <PR>
```

The reviewer verifies the contract against the current head and deliberately looks
for wrong-scope state, fail-open behavior, retry/re-entry errors, lifecycle leaks,
and resolved/runtime/tooling drift.

## Static lifecycle analyzer

`analyzers/statutelifecycle` complements the architecture review with repository-
specific `go/analysis` checks. It is built into the same custom golangci-lint binary
as `statutehttp` and can be run with:

```sh
make lint-lifecycle
```

Keep the golangci-lint versions in `.custom-gcl.yml` and `.mise.toml` aligned.
The custom-build configuration selects the base release; mise installs the CLI.
Renovate groups updates to these two files in one PR.

CI runs formatting (`make fmt-check`) and linting (`make lint-code`) in independent
jobs. `make lint` runs both locally. Typechecking
has its own job; documentation links, Comment Cop tests and RFC checks run in
`script tests and documentation`. Mise installs shared tools from `.mise.toml`
and Rust from `research/htmlrewrite/.mise.toml`; Go versions come from `go.mod`. Changes
to shared tools, dependencies or runtime code select both research workflows.
Renovate uses `gomodTidyAll` to tidy local replacement consumers, including the
Traefik oracle, after updating a module they depend on.

Its first rules deliberately encode failures that are easy for a locally-correct
patch to miss:

- `SLC100` — a startup/bind function can publish serving and later return an error.
  This protects the two-phase rule: acquire every fallible startup resource before
  launching `Serve`. A deferred rollback can exempt an early listener only when
  it stops the exact launched server and joins that producer's exact completion
  signal. Cleanup summarizes the actual selected rollback method at its complete
  deferred receiver path, including promoted fields and stable aliases; it never
  substitutes the root owner's rollback method. Each defer occurrence registers
  its own evidence only when reached, so a sibling or later defer cannot arm it.
  Deferred literals rebase their parameters to caller storage; inert nested
  literals and unsupported receiver identities supply no exemption.
  Cleanup invoked in direct defer operands runs at registration and cannot
  excuse later publication; calls inside a deferred literal run as cleanup.
  Value receiver, helper argument, and literal parameter copies cannot certify
  caller storage when their value structs or arrays contain value-owned HTTP
  servers or WaitGroups. Pointer and channel resource fields keep their referenced
  identities. Unsupported copies remain conservative, including their effects on
  shared references.
  Sibling instances or fields do not supply cleanup evidence. Replaced
  or escaped paths lose the exemption; opaque captures and variadic aggregate
  identities are not guessed. A fresh handle stored once into its owner before
  launch in the same straight-line scope is a supported ownership transfer.
  Caller provenance excludes a final top-level straight-line suffix ending in an
  explicit successful return, so a successful ownership transfer cannot poison
  cleanup evidence for earlier errors. Conditional or nested suffixes, labels,
  deferred calls and bare returns remain conservative; helper summaries and CFG
  publication checks still cover their full bodies.
  Unmodeled external calls do not supply publication evidence; evaluated operands
  and mutation escapes remain checked. Type-confirmed `sync.WaitGroup.Add` does
  not replace group storage, but retains receiver and operand checks without
  proving counter balance or termination.
  The check covers bounded local provenance independently of `SLC103`.
  Termination and arbitrary program behavior fall outside its scope.
- `SLC101` — a constructor calls `start`/`Start` on an object that also has a
  `stop`/`Shutdown`/`Close` lifecycle. Construction must not silently acquire
  background lifetime that failed `Start` cannot own.
- `SLC102` — a `net/http` or quic-go HTTP/3 `Serve*` error is discarded. A dead
  serving goroutine must not leave a bound endpoint advertised as healthy.
- `SLC103` — a paired `start`/`stop` lifecycle launches work its stop path does not
  visibly join. A `WaitGroup` launch owes a `Wait` on the exact same group,
  normalized to lifecycle owner root plus the complete field-selection path — so
  `r.a.wg` and `r.b.wg` are different groups, a wait on another owner's group
  proves nothing, and a launch through a group no owner root reaches, or whose
  provenance cannot be resolved, fails closed as undischargeable. Normalization is
  storage identity, not a lexical path: it refuses reassigned root variables,
  value-copy aliases (only pointer-typed aliases preserve storage identity),
  and any path whose prefix the body writes to or lets escape by address —
  directly or by passing a pointer alias onward as a value. The
  `Add(1)` + `go` + `defer Done()` shape spends explicit registration
  capacity: a constant positive `Add` whose statement dominates the launch in
  the block structure with no loop between them (a launch the runtime repeats
  spends capacity counted once; a `goto` disables registration for the whole
  body), one unit per launched literal whose first statement is its only
  `Done`, deferred, with no `goto` in the literal — the only shape proving
  exactly one `Done` per launch; a counter operation the model cannot
  account for — function literals included, a rejected launched literal's
  own `Done` among them — poisons that group's capacity, as does an
  accepted-shape launch that finds no capacity left to spend, whose own
  `Done` is then just as unaccounted, and everything
  else stays raw. Raw
  `go` launches stay deliberately count-based against visible channel receives.
  Channel identity is outside this rule's scope, making this conservative join
  evidence. Ambiguous cases produce a conservative diagnostic without claiming
  that a particular goroutine leaked.
- `SLC104`: lifecycle cleanup discards an error from `Close` or `Shutdown`.
- `SLC105`: a Docker `StartContainer` or `StopContainer` call escapes its canonical
  workload boundary, uses a detached or unbounded context, omits cancellation, or
  targets anything other than the operation binding through `workload.callRef`.
  Matching resolves the typed internal Docker client symbol independently of method
  spelling.
- `SLC106`: an owned stop attempt is reachable without a successful
  `persistOwnedStop` for the same provider, workload, and stop dominating that path.
  Persistence failure must return before Docker can receive the mutation.
- `SLC107`: durable mutation evidence or in-memory stop ownership is released
  outside canonical settlement, immutable binding supersession lacks a failed
  `sameContainerLocked` guard, or settlement lacks durable deletion, owner
  revalidation, generation fences, or reconcile scheduling.
- `SLC108`: mutation uncertainty or terminal evidence can be overwritten, or an
  ambiguous attempt or rejected retry can reach terminal settlement without the
  evidence required for that mutation.
- `SLC109`: a workload phase write or transition can bypass an owned mutation's
  quarantine. Ordinary transitions cannot release issued/unknown ownership;
  canonical settlement and guarded supersession own that release.

See [Docker mutation analysis](./Docker-mutation-analysis) for the issue-to-proof
coverage, helper trust boundaries, cancellation contract, and runtime regression
evidence. Grant retirement does not exempt any mutation sink from these checks.

The analyzer is initially disabled from the ordinary `make lint` set because current
`master` contains the lifecycle debt it was created to expose. Lifecycle PRs run the
targeted gate; once that baseline is clean, enable it by default instead of adding
baseline exclusions. Tests are excluded from repository lint diagnostics so
regression harnesses may intentionally construct broken lifecycle shapes; the
analyzer's own `analysistest` suite verifies those shapes are diagnosed.

Static analysis is not the architecture. It cannot prove external resource ownership,
ACME protocol state, Docker response timing, crash/restart recovery, route arbitration,
or whether a server really answered a request. A clean analyzer run therefore
supplements the lifecycle ownership table and behavioral cross-feature tests; it never
replaces them.

For external Docker lifecycle actors, use the
[single-writer contract](./Docker-label-discovery#external-lifecycle-actors): observations are
not administrative intent, grant retirement does not end mutation ownership, and
an external start cannot clear quarantine. Keep event/reconnect/poll ordering in
deterministic provider tests and real-Docker network scenarios. Event-only tests
must leave `Refresh` unset and await observation before issuing routed demand.

## Comment Cop

Comment Cop submits new findings together in one review, with inline threads and
guidance specific to each finding. Suggestions are advisory: necessary explanations
and intentional quotations can stay. Agents must reply with a justification before
resolving a false positive. Fix valid findings; the next scan resolves stale threads.

Finding IDs include the path, starting line, and text. Moving unchanged prose may
create a new finding. Existing legacy markers remain recognized during migration.
The bot only manages threads authored by its current API identity. Files whose
patch or required source cannot be read retain their existing threads.

Run `make comment-cop` for a local scan and `make test-comment-cop` for offline
regressions. The remote CLI, `node scripts/comment-cop.mjs OWNER/REPO NUMBER`,
requires `GITHUB_TOKEN` and defaults to a read-only preview. `--apply` enables review
submission and stale-thread resolution. GitHub Actions executes base-branch tooling;
PR source is read as data for documentation and Markdown fence context.

The scanner and grouped-review behavior incorporate
[actionlint's adaptation](https://github.com/kjanat/actionlint/blob/9fae466c315e96e5c3c67531db4223cb8af7b367/.github/actions/comment-cop/comment-cop.mjs).

## Why the roles are separated

A model that chose an architecture is very good at later explaining why that choice
was sensible. That is not independent review. The role split makes architecture,
implementation, and verification separate evidence-producing passes, even when the
same underlying model is used.

## What belongs in architecture vs issue-specific contracts

`ARCHITECTURE.md` contains stable repository-wide boundaries. Do not fill it with the
acceptance criteria of every feature.

An issue-specific contract answers questions such as:

- Does `HealthCheck.Host` override `UpstreamHost`, or vice versa?
- Are passive failures windowed or consecutive?
- Is `FlushInterval` pool-only or route-specific?
- Is a failed `Start` retryable?

Those decisions belong in the issue/PR contract and become repository architecture
only when they establish a reusable boundary for later work.
