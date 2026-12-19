# Interface Snapshot Review

This document covers two related checks: the simulator interface validation
(`scripts/validate-interface.sh`) and the API compatibility snapshot tool
(`scripts/api-snapshot.sh`). Together they guard against unintended changes to
the public-facing contract of the simulator and CLI.

---

## Simulator interface validation

`scripts/validate-interface.sh` checks that the `RunnerInterface` contract in
`internal/simulator/runner.go` is correctly defined, implemented, and
test-covered.

### What it checks

| Check | Location | Expected value |
|---|---|---|
| Interface defined | `internal/simulator/runner.go` | `type RunnerInterface interface` present |
| `Run` method signature | `internal/simulator/runner.go` | `Run(req *SimulationRequest) (*SimulationResponse, error)` |
| Compile-time guard | `internal/simulator/runner.go` | `var _ RunnerInterface = (*Runner)(nil)` present |
| `NewDebugCommand` accepts interface | `internal/cmd/debug.go` | `func NewDebugCommand(runner simulator.RunnerInterface)` |
| `MockRunner` defined in tests | `internal/cmd/debug_test.go` | `type MockRunner struct` present |
| Backward-compatibility cobra command | `internal/cmd/debug.go` | `var debugCmd = &cobra.Command` present |

### Running the check

```bash
# Via Make:
make validate-interface

# Directly:
bash scripts/validate-interface.sh
```

A passing run ends with:

```
All validation checks passed!
```

Exit code is `0` on success, `1` on any failure.

**Failure output example:**

```
[FAIL] Compile-time interface check missing
```

**Fix:** add the missing compile-time guard to `internal/simulator/runner.go`:

```go
var _ RunnerInterface = (*Runner)(nil)
```

> **Note:** On the current tree, `RunnerInterface` is declared in
> `internal/simulator/interface.go` while the compile-time guard
> `var _ RunnerInterface = (*Runner)(nil)` remains in
> `internal/simulator/runner.go`. Because `scripts/validate-interface.sh` greps
> `internal/simulator/runner.go` for `type RunnerInterface interface`, review
> both files when auditing simulator interface changes.

---

## API compatibility snapshots

`scripts/api-snapshot.sh` captures the full public API surface and fails CI
when that surface changes unexpectedly. The snapshot covers TypeScript exports,
CLI help output, Go package symbols, and JSON schemas.

For the full reference, see [API Compatibility Checks](api-compatibility.md).
This section focuses on the CLI snapshot files that the interface review uses.

### Snapshot files

| File | Contents |
|---|---|
| `.api-snapshots/cli-root.txt` | `glassbox --help` output (normalised) |
| `.api-snapshots/cli-debug.txt` | `glassbox debug --help` output |
| `.api-snapshots/cli-session.txt` | `glassbox session --help` output |
| `.api-snapshots/cli-audit:sign.txt` | `glassbox audit:sign --help` output |
| `.api-snapshots/cli-audit:verify.txt` | `glassbox audit:verify --help` output |
| `.api-snapshots/cli-cache.txt` | `glassbox cache --help` output |
| `.api-snapshots/cli-version.txt` | `glassbox version --help` output |
| `.api-snapshots/cli-protocol:register.txt` | `glassbox protocol:register --help` output |
| `.api-snapshots/cli-protocol:handle.txt` | `glassbox protocol:handle --help` output |
| `.api-snapshots/ts-main.txt` | Exported symbols from `src/index.ts` |
| `.api-snapshots/ts-browser.txt` | Exported symbols from `src/audit/browser/index.ts` |
| `.api-snapshots/go-*.txt` | Go public symbols per package |
| `.api-snapshots/schemas.txt` | SHA-256 checksums of `docs/schema/` files |

CLI help text is normalised before storage: version strings are replaced with
`X.X.X` and binary paths are stripped, so snapshot diffs reflect only
meaningful flag and subcommand changes.

### Generating snapshots

Snapshots must be generated from a built binary:

```bash
# Build the binary first
go build -o glassbox ./cmd/glassbox

# Generate all snapshots
scripts/api-snapshot.sh generate
```

The script writes to `.api-snapshots/` and prints a line per file:

```
[OK]  cli-root: 42 help lines
[OK]  cli-debug: 38 help lines
...
[OK]  Snapshots written to .api-snapshots/
```

### Checking for regressions

```bash
scripts/api-snapshot.sh check
```

The check command regenerates snapshots into a temp directory, diffs each file
against the stored version, and exits `1` if any differ:

```
[FAIL] cli-debug.txt: API changed — diff:
--- stored
+++ current
-  --trace-output string   write trace to this path
+  --trace-out string      write trace to this path
```

### Accepting an intentional change

1. Make the intentional change to the interface.
2. Regenerate snapshots:
   ```bash
   go build -o glassbox ./cmd/glassbox
   scripts/api-snapshot.sh generate
   ```
3. Review the diff:
   ```bash
   git diff .api-snapshots/
   ```
4. Write a migration note in your PR description explaining what changed and
   what, if anything, consumers need to update.
5. Commit the updated snapshot files alongside the code change.

### Environment variables

| Variable | Default | Effect |
|---|---|---|
| `GLASSBOX_BIN` | `./glassbox` | Path to the binary for CLI snapshot generation |
| `SNAPSHOT_DIR` | `.api-snapshots` | Directory where snapshots are stored |

---

## Procedure for a clean checkout

The following sequence covers both checks from scratch:

```bash
# 1. Build the binary
go build -o glassbox ./cmd/glassbox

# 2. Validate the simulator interface
make validate-interface

# 3. Generate API snapshots
scripts/api-snapshot.sh generate

# 4. Verify snapshots match (should pass immediately after generate)
scripts/api-snapshot.sh check
```

Expected final output:

```
All validation checks passed!       ← from validate-interface
[OK]  All API snapshots match.      ← from api-snapshot.sh check
```

---

## Golden snapshot approval guidance

API, CLI, and output golden snapshots protect downstream users and scripts from
unintended breaking changes. Every pull request that modifies a snapshot file
must follow a repeatable human review process rather than blindly regenerating
and committing diffs.

### Snapshot surfaces covered by this process

| Surface | Stored location | Check command | Refresh command | Companion guide |
|---|---|---|---|---|
| Go public API & CLI contract (exit codes, cobra `Use` names, error-code mappings) | `internal/apicompat/testdata/api-snapshots/*.txt` | `go test ./internal/apicompat/...` | `go test ./internal/apicompat/... -update` | [API Compatibility Checks](./api-compatibility.md) |
| Scripted API, CLI `--help`, TypeScript exports, and schema checksums | `.api-snapshots/*.txt` | `scripts/api-snapshot.sh check` | `scripts/api-snapshot.sh generate` | [API Compatibility Checks](./api-compatibility.md) |
| Trace printer outputs, CLI help goldens, and shell completions | `internal/trace/testdata/printer_golden/`, `internal/cmd/testdata/help/`, `internal/cmd/testdata/completion/` | Package-scoped `go test` without `-update` / `-update-help` | See [Golden output refresh checklist](./printer-golden-tests.md#golden-output-refresh-checklist) | [Printer Golden Tests](./printer-golden-tests.md) |
| Dependency compatibility baselines (`stellar-sdk`, `soroban-host`, `crypto`, `rpc-client`) | `internal/depcompat/testdata/golden/` | `scripts/dep-compat-compare.sh` (via `dep-compat.yml`) | `scripts/dep-compat-capture.sh --update-golden` | [Local CI Replication](./local-ci-replication.md) |

### Author and reviewer approval workflow

#### 1. Confirm why the snapshot failed before refreshing

Run the comparison check **without** an update flag first. Confirm every failing
snapshot traces directly to the intentional code, CLI, or schema change in your
branch. Never regenerate snapshots to silence an unrelated failure.

#### 2. Classify every diff hunk

When reviewing `git diff` across updated snapshot files, categorize each change
into one of three buckets:

| Diff classification | Examples | Required approval action |
|---|---|---|
| **Non-breaking / additive** | New exported Go symbol, new optional CLI flag or subcommand, new optional schema field, improved help description | Verify naming conventions and stability tier in [Compatibility Matrix](./compatibility-matrix.md); add a standard changelog fragment when user-visible ([Changelog Fragments](./changelog-fragments.md)) |
| **Noise / non-deterministic drift** | Raw version numbers, wall-clock timestamps, `/home/...` or `/Users/...` absolute paths, hostnames, CRLF line endings | **Do not approve.** Reject the snapshot diff and fix the normalizer or fixture builder; never hand-edit golden files |
| **Breaking change** | Removed or renamed exported symbol, removed/renamed CLI flag, changed exit code or error-code exit mapping, incompatible schema change | Require explicit maintainer sign-off, a `breaking = true` fragment with a non-empty `migration_note` in `changelog/fragments/`, a before/after entry in `MIGRATION_GUIDE.md`, and an updated stability status in [Compatibility Matrix](./compatibility-matrix.md) |

#### 3. Enforce reviewer approval criteria

Before approving a PR containing golden or API snapshot changes, the reviewer
must verify all five items:

- [ ] **Code-to-snapshot correspondence:** Every changed snapshot line maps 1:1 to a source change in the same PR (no orphan snapshot edits or mystery diffs).
- [ ] **Regenerated, not hand-edited:** Snapshots were produced by the documented tool (`-update`, `-update-help`, `api-snapshot.sh generate`, or `dep-compat-capture.sh --update-golden`), not edited manually.
- [ ] **Post-refresh check passes without update flags:** Update mode always passes; confirm the follow-up check without update flags (`go test ...` or `scripts/api-snapshot.sh check`) exits `0` and leaves `git status` clean.
- [ ] **Zero sensitive or host-specific data:** Diff contains no secrets, tokens, private keys, absolute machine paths, or unpinned timestamps.
- [ ] **Release documentation aligned:** User-visible changes include a valid changelog fragment (`make changelog-check`), and breaking changes include migration guidance.

### Focused review examples

#### Example 1 — Review a Go API & CLI contract snapshot diff

Assumptions: Linux or macOS with Go 1.26 (`go.mod`) on `PATH`; offline, no
network access, credentials, or compiled `glassbox` binary required
(`internal/apicompat` parses Go AST directly).

```bash
# 1. Run the check without -update to inspect removals/renames (note: apicompat
#    auto-creates missing snapshot files and auto-updates non-breaking additions,
#    so always inspect `git status` and `git diff` after this step)
go test -v ./internal/apicompat/...

# 2. If every diff hunk is intentional (including removals/renames), regenerate
go test ./internal/apicompat/... -update

# 3. Inspect the golden diff line by line (this is the human review artifact)
git diff internal/apicompat/testdata/api-snapshots/

# 4. Re-run without -update and confirm exit 0 with no further snapshot edits
go test ./internal/apicompat/...
git status --short internal/apicompat/testdata/api-snapshots/
```

`internal/apicompat` runs four snapshot tests: `TestAPICompatibility`,
`TestCLIExitCodeSnapshot`, `TestCLICommandNameSnapshot`, and
`TestCLIErrorCodeExitMappingSnapshot`.

#### Example 2 — Review a CLI `--help` snapshot update before PR approval

Assumptions: Linux or macOS with Go 1.26, `bash`, and a locally built
`./glassbox` binary (use Bash 4+ for `make changelog-check`); offline, no
network access or credentials required.

```bash
# 1. Build the binary from the PR branch and compare against stored snapshots
go build -o glassbox ./cmd/glassbox
bash scripts/api-snapshot.sh check

# 2. After confirming the diff matches the PR's CLI changes, regenerate and inspect
bash scripts/api-snapshot.sh generate
git diff .api-snapshots/

# 3. Verify read-only check passes and any required changelog fragment is valid
bash scripts/api-snapshot.sh check
make changelog-check
```

### Related documentation

- [API Compatibility Checks](./api-compatibility.md) — snapshot coverage, breaking-change rules, and schema version compatibility
- [Printer Golden Tests](./printer-golden-tests.md) — trace printer, CLI help, and shell completion golden refresh checklist
- [Changelog Fragments](./changelog-fragments.md) — fragment requirements for user-visible and breaking changes
- [CI Validation Dashboard](./ci-dashboard.md#required-status-checks-for-pull-requests) — PR status checks that gate merge
