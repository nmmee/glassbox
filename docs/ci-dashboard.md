# CI Validation Dashboard

The `generate-dashboard` tool aggregates CI artifact streams produced by the
Glassbox workflows into a deterministic, privacy-safe validation dashboard
report. It provides maintainers with one view showing whether critical journeys
remain healthy across platforms, protocol versions, and artifact formats.

## Overview

The tool reads an **InputManifest** (a JSON file listing CI artifact paths),
ingests the artifacts, groups results by journey name, and writes a **Report**
JSON file. Reports can also be rendered as a text table for terminal inspection.

The aggregator is offline-capable: it can run from downloaded CI artifacts
without any network access or CI API calls.

## Usage

```sh
# Generate from a prepared input manifest
go run ./cmd/generate-dashboard --input manifest.json --output dashboard.json

# Text table for terminal inspection
go run ./cmd/generate-dashboard --input manifest.json --format text

# Allow missing artifacts (emit 'unknown' status instead of failing)
go run ./cmd/generate-dashboard --input manifest.json --offline

# Exit with code 1 when any journey failed (useful for CI gating)
go run ./cmd/generate-dashboard --input manifest.json --exit-on-fail

# Write to stdout (useful for piping)
go run ./cmd/generate-dashboard --input manifest.json --output -
```

If you have built the binary (`go build -o bin/generate-dashboard ./cmd/generate-dashboard`),
replace `go run ./cmd/generate-dashboard` with `./bin/generate-dashboard` in all commands above.

## Input manifest schema

The input manifest is a JSON file with schema version `"1.0"`:

```json
{
  "schema_version": "1.0",
  "generated_at": "2026-09-25T00:00:00Z",
  "critical_journeys": [
    "go-unit",
    "go-integration",
    "ts-test",
    "validation-suite"
  ],
  "artifacts": [
    {
      "path": "ci-artifacts/unit/junit.xml",
      "kind": "junit",
      "platform": "ubuntu-latest",
      "commit": "abc1234567890abcdef",
      "run_id": "12345678",
      "job_name": "go-unit"
    },
    {
      "path": "ci-artifacts/unit/test-output.json",
      "kind": "gotestsum-json",
      "platform": "ubuntu-latest",
      "commit": "abc1234567890abcdef",
      "run_id": "12345678",
      "job_name": "go-unit"
    },
    {
      "path": "ci-artifacts/validation/summary.json",
      "kind": "validation-summary",
      "platform": "ubuntu-latest",
      "commit": "abc1234567890abcdef",
      "run_id": "12345678"
    }
  ]
}
```

### ArtifactSource fields

| Field | Required | Description |
|-------|----------|-------------|
| `path` | yes | Filesystem path to the artifact file |
| `kind` | yes | One of: `junit`, `gotestsum-json`, `validation-summary`, `coverage` |
| `platform` | no | OS/arch label (e.g. `ubuntu-latest`, `windows-latest`) |
| `commit` | no | Git commit SHA this artifact corresponds to |
| `run_id` | no | CI run identifier (e.g. GitHub Actions `run_id`) |
| `job_name` | no | CI job name; used as the journey name when set |

### Supported artifact kinds

| Kind | Source | Format |
|------|--------|--------|
| `junit` | `gotestsum --junitfile` | JUnit XML (`<testsuites>` root) |
| `gotestsum-json` | `gotestsum --jsonfile` | Newline-delimited JSON events |
| `validation-summary` | `scripts/run-validation-suite.sh` | JSON `{"journeys":[...]}` |
| `coverage` | `go test -coverprofile` | `.out` coverage profile (counted only) |

## Output report schema

```json
{
  "schema_version": "1.0",
  "generated_at": "2026-09-25T12:00:00Z",
  "commit": "abc1234567890abcdef",
  "total_journeys": 4,
  "failed_journeys": 1,
  "all_passed": false,
  "journeys": [
    {
      "name": "go-unit/ubuntu-latest",
      "status": "passed",
      "platform": "ubuntu-latest",
      "commit": "abc1234",
      "duration_ms": 12500,
      "pass_count": 147,
      "fail_count": 0,
      "skip_count": 3,
      "artifact_kind": "junit",
      "run_id": "12345678",
      "fingerprint": "a3f8c12d4e5b"
    }
  ]
}
```

### JourneyRecord fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Stable journey identifier (`job_name/platform` or filename-derived) |
| `status` | string | `passed`, `failed`, `skipped`, or `unknown` (emitted when the artifact is missing; only occurs in `--offline` mode) |
| `platform` | string | OS/arch this record was collected on |
| `commit` | string | Git commit SHA |
| `duration_ms` | int | Wall-clock duration in milliseconds |
| `pass_count` | int | Number of passing tests/checks |
| `fail_count` | int | Number of failing tests/checks |
| `skip_count` | int | Number of skipped tests/checks |
| `failure_link` | string | Basename of failure artifact (never a full path) |
| `issue_ref` | string | Optional tracking issue URL for persistent failures |
| `artifact_kind` | string | Source artifact type |
| `run_id` | string | CI run that produced this record |
| `fingerprint` | string | 12-char hex, stable for same name/status/commit/platform |

## Critical journeys

List journey names in `critical_journeys` to ensure they always appear in the
output. Any journey listed that has no corresponding artifact entry is emitted
with `status: "unknown"` so gaps are visible rather than silent.

**Agreed critical journeys for quarterly review:**

| Journey name | Coverage |
|-------------|----------|
| `go-unit` | Go unit tests across all platforms |
| `go-integration` | Go integration tests (ubuntu) |
| `ts-test` | TypeScript/Node tests |
| `validation-suite` | Quarterly critical-path validation |
| `offline-mode` | Offline replay without network |
| `protocol-v22` | Protocol version 22 compatibility |
| `security-providers` | Signing provider compatibility |
| `artifact-formats` | XDR/JSON artifact format validation |

## Privacy guarantees

The dashboard report **never** includes:

- Absolute filesystem paths (basenames only)
- Secrets, tokens, PEM blocks, or connection strings (redacted to `[REDACTED]`)
- Test output bodies (only pass/fail/skip counts and durations)
- Full environment variable values
- Full CI payloads

Failure links contain only the basename of the artifact file, not the full path.

## Fingerprints

Every journey record has a `fingerprint`: a 12-char hex value derived from the
SHA-256 of `name + status + commit + platform`. Fingerprints are:

- **Stable** when the journey result and commit are unchanged
- **Different** when status or commit changes
- **Independent** of timestamps and durations

This allows historical reports to be diffed by fingerprint to identify when a
journey first started failing.

## Determinism

Given the same input artifacts, `generate-dashboard` always produces the same
output:

- Journey records are sorted by name (ascending)
- Fingerprints are keyed on stable fields only
- `generated_at` reflects wall-clock time but does not affect fingerprints
- Multiple artifacts for the same journey are merged deterministically
  (failure in any platform → journey fails)

## GitHub Actions integration

```yaml
- name: Download all CI artifacts
  uses: actions/download-artifact@v4
  with:
    path: ci-artifacts/

- name: Generate validation dashboard
  run: |
    # Build the input manifest from downloaded artifacts
    cat > manifest.json << EOF
    {
      "schema_version": "1.0",
      "generated_at": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
      "critical_journeys": ["go-unit", "go-integration", "ts-test"],
      "artifacts": [
        {
          "path": "ci-artifacts/junit.xml",
          "kind": "junit",
          "platform": "ubuntu-latest",
          "commit": "${{ github.sha }}",
          "run_id": "${{ github.run_id }}",
          "job_name": "go-unit"
        }
      ]
    }
    EOF
    go run ./cmd/generate-dashboard --input manifest.json \
      --output dashboard.json --offline

- name: Upload dashboard
  uses: actions/upload-artifact@v4
  with:
    name: validation-dashboard-${{ github.run_id }}
    path: dashboard.json
    retention-days: 90
```

## Offline generation from downloaded artifacts

```sh
# Download artifacts from a specific run
gh run download 12345678 --dir ci-artifacts/

# Write the input manifest
cat > manifest.json << 'EOF'
{
  "schema_version": "1.0",
  "generated_at": "2026-09-25T00:00:00Z",
  "critical_journeys": ["go-unit", "go-integration"],
  "artifacts": [
    {
      "path": "ci-artifacts/failure-unit-ubuntu-latest-12345678/junit.xml",
      "kind": "junit",
      "platform": "ubuntu-latest",
      "job_name": "go-unit"
    }
  ]
}
EOF

# Generate
go run ./cmd/generate-dashboard --input manifest.json --format text
```

## Quarterly review process

1. Download the last four validation-suite artifacts (`validation-*` from GitHub).
2. Write an InputManifest referencing each file with the appropriate `commit` and `platform`.
3. Run `generate-dashboard --input manifest.json --output quarterly-review.json`.
4. Review `quarterly-review.json` — any `failed` or `unknown` journeys need a tracking issue in `issue_ref`.
5. Archive `quarterly-review.json` to the `docs/` directory under a date-stamped name.

Historical reports are deterministic and privacy-safe, making them safe to
commit to the repository for long-term trend tracking.

---

## Required status checks for pull requests

While `generate-dashboard` aggregates post-run artifacts for trend tracking and
quarterly reviews, pull requests targeting `main` and `develop` are gated in
real time by GitHub Actions workflows under `.github/workflows/`. Reviewers and
maintainers should distinguish **always-run PR checks** (safe to require in
GitHub branch protection) from **path-scoped PR checks** (triggered only when
specific files change) and **non-PR checks** (push, scheduled, or release-only).

### Always-run PR checks (branch-protection gates)

These workflows trigger on every `pull_request` to `main` and `develop` with no
`paths:` filter, so GitHub Actions always reports a status check for every PR:

| Status check name (GitHub UI) | Workflow & job ID | What it enforces and why it blocks merge | Local replication |
|---|---|---|---|
| `CI gate (all tests passed)` | `.github/workflows/ci-test.yml` (`ci-gate`) | Aggregates `go-unit` (`ubuntu-latest`, `macos-latest`, `windows-latest`), `go-integration`, `ts-test`, `go-regression`, and `bindings-byte-stable`; prevents unit, integration, TypeScript, regression, or binding-determinism regressions | `bash scripts/test-ci-locally.sh` and `npm test` |
| `Fuzz gate (all targets passed)` | `.github/workflows/fuzz.yml` (`fuzz-gate`) | Aggregates all 11 Go fuzz targets (`fuzz-xdr`, `fuzz-decoder`, `fuzz-trace`, `fuzz-session`, `fuzz-wasm`, `fuzz-certificate`, `fuzz-demangle`, `fuzz-deeplink`, `fuzz-ipc`, `fuzz-manifest`, `fuzz-dwarf`; 30 s PR budget); catches panics and parser crashes on untrusted inputs | `go test -fuzz=<Target> -fuzztime=30s <pkg>` |
| `Changelog fragment required?` | `.github/workflows/changelog-fragment-check.yml` (`fragment-check`) | Validates all pending `.toml` files in `changelog/fragments/` and requires a fragment whenever a user-visible surface changes unless waived via the `no-fragment` label or `.changelog-override` | `make changelog-check` |
| `check-sizes` | `.github/workflows/size-check.yml` (`check-sizes`) | Builds the Go CLI (`make build`) and Rust simulator (`make rust-build`) and checks binary byte sizes against `size_thresholds.conf`; blocks unplanned binary size regressions | `make build && make rust-build && make size-check` |

> **Why path-scoped workflows are listed separately:** In GitHub Actions, a
> workflow skipped because its `on.pull_request.paths` filter did not match the
> PR diff reports **no** check run. Marking a path-filtered workflow job as a
> required status check in branch protection causes unrelated PRs to hang
> indefinitely in `Expected — Waiting for status to be reported`. Always-run
> workflows above do not have this deadlock.

### Path-scoped PR checks (required when triggered)

These workflows run on `pull_request` only when the diff touches their guarded
paths. When any of these checks appear on a PR, reviewers must confirm they pass
before merging:

| Status check name (GitHub UI) | Workflow & job ID | Guarded paths | Why it matters |
|---|---|---|---|
| `Doc lint (links + determinism)` and `Doc flag smoke check` | `doc-validation.yml` (`doc-lint`, `doc-flag-check`) | `docs/**`, `cmd/glassbox/**`, `internal/cmd/**`, `.api-snapshots/**`, `scripts/validate-docs.sh`, `.github/workflows/doc-validation.yml` | Blocks broken internal doc links, non-deterministic doc snapshots, and stale CLI flags in doc examples (see [Documentation Validation](./docs-validation.md)) |
| `Validate observability documentation` | `obs-doc-validation.yml` (`validate`) | `docs/observability-manifest.json`, `docs/observability-troubleshooting.md`, `docs/progress-events.md`, `internal/progress/**`, `internal/metrics/**`, `internal/obsvalidate/**` | Ensures Prometheus metrics and progress event docs stay in sync with `internal/obsvalidate` |
| `License policy gate` | `license-scan.yml` (`license-gate`) | `go.mod`, `go.sum`, `simulator/Cargo.toml`, `simulator/Cargo.lock`, `package.json`, `package-lock.json`, `license-policy.json`, `.cargo/deny.toml`, `.github/workflows/license-scan.yml` | Blocks disallowed or ambiguous licenses and `HIGH`/`CRITICAL` Rust advisories (see [License Policy](./license-policy.md)) |
| `Mutation gate (aggregate + all subsystems)` | `mutation-test.yml` (`mutation-gate`) | `internal/cmd/**`, `internal/session/**`, `internal/trace/**`, `internal/simulator/**`, `internal/signer/**`, `internal/secutil/**`, `internal/replay/**`, `internal/deterministic/**`, `internal/manifest/**`, `Makefile`, `.github/workflows/mutation-test.yml` | Enforces the global (70 %) and per-subsystem Gremlins mutation score thresholds |
| `Platform gate (all platforms passed)` | `platform-matrix.yml` (`platform-gate`) | `internal/pathutil/**`, `internal/terminal/**`, `internal/trace/terminal*.go`, `internal/trace/path_safety*.go`, `.github/workflows/platform-matrix.yml` | Verifies path handling, permissions, and TTY/ANSI parity across Linux, macOS, and Windows |
| `Compatibility gate` | `dep-compat.yml` (`compat-gate`) | `internal/depcompat/**`, `internal/signer/**`, `internal/ipc/**`, `internal/manifest/**`, `.github/workflows/dep-compat.yml` | Catches serialization, signing, and dependency-contract drift against golden baselines |
| `Budget threshold validation` | `perf-regression.yml` (`threshold-validation`) | `internal/perfmetrics/**`, `internal/rpc/**`, `internal/trace/**`, `internal/sourcemap/**`, `internal/session/**`, `internal/replay/**` | Verifies performance regression thresholds against `internal/perfmetrics/performance_budgets.json` |

### Conditional, push-only, and scheduled checks (non-blocking on standard PRs)

- **`Horizon bit-exact verify`** (`ci-test.yml`: `horizon-verify`) — runs on
  non-PR `push` events or when a PR carries the `integration` label, hitting the
  Stellar Testnet Horizon REST API (`https://horizon-testnet.stellar.org`). It
  is intentionally excluded from `ci-gate` on unlabeled PRs so external testnet
  outages do not block routine reviews.
- **`Benchmark suite (baseline comparison)`** (`perf-regression.yml`:
  `benchmark-suite`) — runs only when `github.event_name == 'push'` to reduce PR
  noise; uploads `bench-results-<sha>` for 30 days.
- **`Run validation on <os>`** (`validation-suite.yml`: `validate`) — quarterly
  `schedule` and manual `workflow_dispatch` only; feeds the quarterly review
  dashboard above.
- **`Release`** (`release.yml`) — `v*.*.*` tag pushes and manual
  `workflow_dispatch` only.

### Checking PR status checks from the terminal

**Example 1 — Inspect live checks on a pull request** (assumes `gh` CLI
authenticated with `repo` / `checks:read` scope and network access; replace
`<PR_NUMBER>` with the pull request number):

```bash
gh pr checks <PR_NUMBER> --repo chazepay/glassbox
```

Reviewers should verify that all always-run gates (`CI gate (all tests passed)`,
`Fuzz gate (all targets passed)`, `Changelog fragment required?`, `check-sizes`)
and every triggered path-scoped gate report `pass` before approving merge.

**Example 2 — Audit PR-triggered workflows and path filters locally** (assumes
Linux or macOS with `python3` from the repository root; offline, no credentials
or compiled binaries required):

```bash
python3 -c '
import glob, re
for path in sorted(glob.glob(".github/workflows/*.yml")):
    text = open(path).read()
    if not re.search(r"^\s+pull_request:", text, re.M):
        continue
    has_paths = bool(re.search(r"pull_request:\n(?:\s+#.*\n|\s+types:.*\n|\s+branches:.*\n)*\s+paths:", text))
    gates = re.findall(r"^  ([a-z0-9_-]+-gate|fragment-check|check-sizes|doc-lint|doc-flag-check|validate|threshold-validation):\s*$", text, re.M)
    scope = "path-scoped" if has_paths else "always-run "
    joined = ", ".join(gates)
    print(f"{scope} | {path:<47} | jobs: {joined}")
'
```

### Related documentation

- [Local CI Replication](./local-ci-replication.md) — replicating every CI workflow family locally
- [CI Artifacts Guide](./ci-artifacts.md) — failure artifact retention, redaction, retrieval, and CI environment variables
- [Changelog Fragments](./changelog-fragments.md) — fragment rules and `no-fragment` waiver policy
- [Documentation Validation](./docs-validation.md) — `doc-lint` and `doc-flag-check` checks
- [License Policy](./license-policy.md) — resolving `license-gate` failures
