The nightly workflow mirrors the Go tag pinned in `e2e/Dockerfile` and the newest
stable version for that same image variant from the upstream listing. Keeping that
newer tag in GHCR lets Renovate discover it. The scan does not copy unrelated
variants, prereleases or Windows images. Matching destination tags are skipped
after comparing the exact raw manifest digest, including multi-platform indexes.

Dispatch on `master` with `tags` for specific tags or with neither input for the
nightly selection. Sources are tried in order, defaulting to Public ECR and then
Docker Hub. Copy failover preserves the already-resolved digest; a different
manifest from another source cannot replace it.

The nightly also resumes one full-archive batch automatically. It saves the
initial sorted tag snapshot before copying, then restores its cursor (the queue
of remaining tags) at the start of each run. Each batch tries at most 50 tags
and stops starting new copies after eight minutes. Failed tags stay behind
untouched tags in the queue. Once the queue is empty, the archive pass is a no-op;
the current Go variants still refresh nightly.

The workflow writes the cursor locally after each successful tag and uploads it
after the batch, including a failed batch. It leaves time for that upload outside
the batch's step timeout. If the entire runner is lost, the next nightly restores
the last uploaded cursor and rechecks at most the interrupted batch. Matching
GHCR digests prevent duplicate copies. Artifacts expire after 30 days. Dispatch
with **backfill** enabled to run an extra batch before the next nightly.

The mirror keeps all platform manifests and uses Skopeo's `--all` and
`--preserve-digests`. A successful copy prints the digest-pinned `FROM` line and
adds it to the Actions summary. The workflow never changes the Dockerfile pin.

For local use with Docker, PowerShell and an authenticated `gh` CLI:

```powershell
. ./scripts/sync-go-images.ps1
Sync-GoImage '1.27.3-bookworm', '1.27.3-alpine'
Sync-GoImage -Checkpoint ./go-image-checkpoint.json
```

The workflow publishes only from `kjanat/statute` on `master`. The GHCR package
must grant this repository write access. Credentials are passed through stdin
and an auth file in a temporary directory, removed after the run. The checkpoint
contains only pending tag names.
