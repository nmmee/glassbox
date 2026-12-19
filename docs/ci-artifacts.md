# CI Artifacts Guide

This document explains what the CI pipeline collects when a job fails, how to
retrieve artifacts, what is redacted before upload, and how to reproduce a
failure locally using the downloaded material.

---

## SBOM generation examples

A versioned SPDX 2.3 JSON SBOM is produced for every release by
`scripts/generate-sbom.sh`, which calls the `cmd/generate-sbom` Go tool.

### Generate from a clean checkout

```bash
# 1. Collect Go module metadata
go list -m -json all > /tmp/go-modules.json

# 2. Run the tool directly (requires a built binary)
go run ./cmd/generate-sbom \
  --version      v1.2.3 \
  --commit       $(git rev-parse HEAD) \
  --go-modules   /tmp/go-modules.json \
  --cargo-lock   simulator/Cargo.lock \
  --package-lock package-lock.json \
  --output       dist/release/glassbox-v1.2.3.spdx.json \
  --verify

# 3. Use the shell script wrapper (handles tool build + go list automatically)
bash scripts/generate-sbom.sh dist/release
# → prints: dist/release/glassbox-v1.2.3.spdx.json
```

All three ecosystem inputs (`--go-modules`, `--cargo-lock`, `--package-lock`)
are optional. The tool warns and skips any that are absent, as long as at
least one is supplied.

### Spot-check the output

```bash
# Verify spdxVersion and package count
python3 -c "
import json
d = json.load(open('dist/release/glassbox-v1.2.3.spdx.json'))
print('spdxVersion:', d['spdxVersion'])
print('packages:',    len(d['packages']))
print('documentHash:', d.get('documentHash', '(none)'))
"
# Expected: spdxVersion: SPDX-2.3
```

### SBOM diff between releases

```bash
make sbom-diff \
  PREV_SBOM=dist/old/glassbox-v1.1.0.spdx.json \
  NEW_SBOM=dist/release/glassbox-v1.2.3.spdx.json
```

Exits 0 when there are no policy violations. Exits 1 on prohibited or
undeclared licenses. Pass `--format json` via `SBOM_DIFF_FORMAT=json` for
machine-readable output.

### Running the generate-sbom tests

```bash
go test -v ./cmd/generate-sbom/...
```

---

## When are artifacts uploaded?

**Failure-debug artifacts** are uploaded only when a job fails. Successful
runs do not upload anything beyond what is already visible in the job log.

**Mutation test reports** are uploaded on every mutation-test run (pass or
fail) so maintainers can track surviving-mutant trends over time.

---

## Artifact names and contents

| Artifact name | Uploaded when | Contents | Retention |
|---|---|---|---|
| `failure-unit-<os>-<run-id>` | `go-unit` job fails | JUnit XML, test JSON output, coverage profile, any `.trace.json` files written during the run | 7 days |
| `failure-integration-<run-id>` | `go-integration` job fails | JUnit XML, test JSON output, `glassbox-version.json`, `.trace.json` and `.registry.json` files | 7 days |
| `failure-ts-<run-id>` | `ts-test` job fails | JUnit XML, Jest JSON results, Jest console log, Node/npm version file | 7 days |
| `failure-regression-<run-id>` | `go-regression` job fails | JUnit XML, test JSON output, `.trace.json` files from regression runs | 7 days |
| `mutation-report-<run-id>` | Every mutation-test run | `gremlins-report.json`, `gremlins.log`, `summary.txt` | 30 days |

### Why 7 days for failure artifacts?

Seven days is long enough for the responsible engineer to download and inspect
the material before the next release cycle. Keeping failure artifacts
indefinitely risks retaining sensitive debugging information past its useful
lifetime. If you need longer retention for a specific investigation, download
the artifact locally immediately.

### Retention expectations across all workflows

GitHub Actions defaults to **90 days** whenever `retention-days` is omitted
(configurable between 1–90 days on public repositories and 1–400 days on
private/internal repositories, capped by the repository or organization
maximum). Every active workflow under `.github/workflows/` declares
`retention-days` explicitly so diagnostic bundles never fall back to the 90-day
default:

| Retention tier | Workflows & artifact patterns | Upload condition | Rationale |
|---|---|---|---|
| **1 day** (intra-workflow handoff) | `dep-compat.yml` (`glassbox-bin-<run-id>`); `release.yml` (`go-<artifact>`, `ts-dist`, `hash-output-<os>`) | Job succeeds | Ephemeral build binaries and cross-OS hash files consumed only by downstream jobs in the same run |
| **3 days** (build diff) | `release.yml` (`reproducibility-diff-<run-id>`) | `failure()` only | Dual-build binary outputs (`dist/build1/`, `dist/build2/`) for immediate reproducibility triage |
| **7 days** (failure diagnostics & crash inputs) | `ci-test.yml` (`failure-unit-<os>-<run-id>`, `failure-integration-<run-id>`, `failure-ts-<run-id>`, `failure-regression-<run-id>`); `platform-matrix.yml` (`platform-test-failure-<os>-<run-id>`); `fuzz.yml` (`fuzz-<target>-crash-<run-id>` for all 11 fuzz targets) | Failure or crash only (`outcome == 'failure'` / `crash_found == 'true'`) | Short-lived debug logs, traces, and crash corpora; bounded via `ARTIFACT_RETENTION_DAYS: "7"` so unredacted residual data expires quickly |
| **30 days** (trend, compliance & release reports) | `mutation-test.yml` (`mutation-report-<run-id>`, `mutation-report-<subsystem>-<run-id>`); `license-scan.yml` (`go-license-report-<run-id>`, `rust-license-report-<run-id>`, `node-license-report-<run-id>`); `dep-compat.yml` (`compat-report-<dep_group>-<run-id>`, `compat-report-all-<run-id>`); `perf-regression.yml` (`bench-results-<sha>`); `validation-suite.yml` (`validation-<os>-<run-id>`); `release.yml` (`release-<version>`, `sbom-<version>`, `release-with-sbom-<version>`, `sbom-diff-<version>`, `vuln-scan-<version>`, `signed-manifest-<version>`, `release-with-manifest-<version>`) | Scheduled, release, or `always()` report jobs (`bench-results-*` runs on `push` only) | Structured reports needed across release cycles, weekly/quarterly reviews, and supply-chain audits |

**Policy expectations when adding or changing workflow uploads:**

1. **Always set `retention-days` explicitly** on every `actions/upload-artifact@v4` step; do not rely on the 90-day repository default.
2. **Keep failure-only diagnostics at 7 days or fewer** (3 days for binary reproducibility diffs) and gate uploads on failure/crash so passing runs stay lean.
3. **Keep intra-workflow handoff artifacts at 1 day** when no post-run human inspection is required.
4. **Reserve 30 days for structured reports and release bundles**; longer retention (such as the optional 90-day `validation-dashboard-<run-id>` example in [CI Validation Dashboard](./ci-dashboard.md#github-actions-integration)) is only acceptable for privacy-safe, aggregated summaries that exclude raw logs and traces.
5. **Download locally instead of raising global retention** when an active incident needs longer-lived diagnostic evidence.

#### Verifying artifact retention settings

**Example 1 — Audit `retention-days` across all workflows locally** (assumes
Linux or macOS with `python3` from the repository root; offline, no credentials
or compiled binaries required):

```bash
python3 -c '
import glob, re
for path in sorted(glob.glob(".github/workflows/*.yml")):
    lines = open(path).read().splitlines()
    for i, line in enumerate(lines):
        if "actions/upload-artifact@" in line:
            block = lines[i:i+10]
            name = next((b.split("name:",1)[1].strip() for b in block if re.match(r"\s+name:", b)), "(unnamed)")
            ret  = next((b.split("retention-days:",1)[1].strip() for b in block if "retention-days:" in b), "MISSING (defaults to 90)")
            print(f"{path}:{i+1}  retention={ret:<32}  artifact={name}")
'
```

Expected result: every `upload-artifact` entry prints an explicit numeric value
(`1`, `3`, `30`) or `${{ env.ARTIFACT_RETENTION_DAYS }}` (never `MISSING`).

**Example 2 — Inspect actual artifact expiry on a GitHub Actions run** (assumes
`gh` CLI authenticated with `actions:read`, `jq`, network access, and a numeric
`RUN_ID`):

```bash
gh api "repos/chazepay/glassbox/actions/runs/RUN_ID/artifacts" \
  --jq '.artifacts[] | [.name, .size_in_bytes, .expired, .expires_at] | @tsv'
```

---

## Secret redaction

Every file in a failure-debug artifact staging directory is passed through
`scripts/redact-logs.sh` before upload. The following patterns are replaced
with `[REDACTED]`:

| Category | Examples matched |
|---|---|
| Authorization headers | `Authorization: Bearer <token>` |
| GitHub tokens | `ghp_...`, `ghs_...`, `gho_...`, `github_pat_...` |
| Generic API keys | `api_key=...`, `apikey: ...` |
| Passwords | `password=...`, `passwd=...`, `passphrase=...` |
| PEM private key blocks | `-----BEGIN PRIVATE KEY-----` ... `-----END PRIVATE KEY-----` |
| AWS credentials | `AKIA...`, `ASIA...`, `aws_secret_access_key=...` |
| PKCS#11 PINs | `pkcs11_pin=...`, `GLASSBOX_PKCS11_PIN=...` |
| RPC tokens | `rpc_token=...`, `GLASSBOX_RPC_TOKEN=...` |
| Connection strings | `://user:password@host` |
| Sentry DSN URLs | `https://<key>@sentry.io/...` |
| Hex private keys | Long hex strings in `secret_key=` / `private_key=` contexts |

The redaction script also enforces a **50 MB** size limit. If the staging
directory exceeds this limit the script exits with code 1 and the upload step
is skipped — the job log will show a warning. Reduce the number of collected
files or raise `ARTIFACT_MAX_MB` in `ci-test.yml` if this limit is hit.

Redaction is best-effort. Do not assume an artifact is completely secret-free.
Never share raw artifact downloads with untrusted parties.

---

## How to retrieve an artifact

### GitHub Actions UI

1. Go to the **Actions** tab of the repository.
2. Click the failed workflow run.
3. Scroll to the **Artifacts** section at the bottom of the summary page.
4. Click the artifact name to download a `.zip` file.

### GitHub CLI

```bash
# List artifacts for a specific run (replace RUN_ID with the numeric run ID
# visible in the Actions URL, e.g. 12345678901)
gh run download RUN_ID --repo chazepay/glassbox

# Download a specific artifact by name
gh run download RUN_ID --name failure-unit-ubuntu-latest-RUN_ID \
  --repo chazepay/glassbox --dir ./downloaded-artifacts
```

### GitHub REST API

```bash
# List artifacts for a run
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/chazepay/glassbox/actions/runs/RUN_ID/artifacts"

# Download (replace ARTIFACT_ID with the id from the list response)
curl -L -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/chazepay/glassbox/actions/artifacts/ARTIFACT_ID/zip" \
  -o artifact.zip
unzip artifact.zip -d ./downloaded-artifacts
```

---

## Reproducing a failure locally

### Go unit / regression test failure

1. Download and extract the failure artifact.
2. Open `junit.xml` to identify the failing test name (e.g.
   `TestRegression_Session_MissingTxHash_ValidationFails`).
3. Run the specific test locally:

```bash
go test -v -run TestRegression_Session_MissingTxHash_ValidationFails \
  ./internal/cmd/...
```

4. If a `.trace.json` file is present in the artifact, replay it:

```bash
glassbox debug --load-snapshots ./path/to/snapshot.registry.json
```

5. Check `test-output.json` for the full structured test log — this includes
   timing, stdout/stderr per test, and the exit code.

### Integration test failure

1. Note the `glassbox-version.json` in the artifact — it records the exact
   binary version used in CI. Build the same version locally:

```bash
git checkout <commit-sha-from-version-json>
go build -o bin/glassbox ./cmd/glassbox
```

2. Run the integration tests against the locally built binary:

```bash
GLASSBOX_BINARY=./bin/glassbox \
  go test -v -timeout 120s ./integration/...
```

3. Trace files in the artifact can be diffed against a fresh local run:

```bash
# Export a fresh trace for the same transaction
glassbox debug --network testnet --trace-output fresh.trace.json <tx-hash>

# Diff the two JSON files (jq for pretty-printing)
diff <(jq . fresh.trace.json) <(jq . ci-trace.json)
```

### TypeScript test failure

1. Extract `jest-results.json` and open it to find the failing test suite and
   assertion.
2. Run the specific test file locally:

```bash
npx jest --testPathPattern="<path-to-test-file>" --verbose
```

3. `jest.log` in the artifact contains the full console output including any
   uncaught errors or module resolution failures.

---

## Mutation test report retrieval

1. Download `mutation-report-<run-id>` from the Actions UI or CLI:

```bash
gh run download RUN_ID --name mutation-report-RUN_ID \
  --repo chazepay/glassbox --dir ./mutation-report
```

2. Review the GitHub job summary for the `mutation-test` workflow — it
   contains a formatted table of surviving mutants grouped by package, posted
   automatically by the workflow.

3. For the full list, open `mutation-report/gremlins-report.json`:

```bash
# Pretty-print surviving mutants only
jq '[.mutants[] | select(.status == "SURVIVED")]' \
  mutation-report/gremlins-report.json
```

4. Run the same mutation test locally to reproduce:

```bash
# Install gremlins at the pinned version
make mutation-test-install

# Run mutation tests against a specific package
make mutation-test MUTATION_PACKAGES=./internal/session/...

# View the human-readable summary
make mutation-test-report
```

---

## Handling surviving mutants

When the mutation score falls below the agreed threshold (70 %), the
`mutation-test` job fails. To resolve it:

1. Review each surviving mutant in the report.
2. For **meaningful** survivors (the mutant changes observable behaviour that
   is not covered by any test): add a test that kills the mutant.
3. For **noise** survivors (the mutant is semantically equivalent to the
   original, e.g. changing a `>=` to `>` in a dead branch): add a
   `// mutation:skip` comment to the affected line with a one-sentence
   justification. Gremlins respects this directive and excludes the line from
   scoring.
4. Re-run `make mutation-test` locally to confirm the score improves, then
   push — the CI workflow will re-run automatically on the next push/PR event.

---

## Adjusting thresholds and scope

| Setting | Where to change | Effect |
|---|---|---|
| Mutation score threshold | `MUTATION_THRESHOLD` in `Makefile` and `mutation-test.yml` env | Jobs fail below this percentage |
| Package scope | `MUTATION_PACKAGES` in `Makefile` | Packages included in mutation runs |
| Artifact retention (failure) | `ARTIFACT_RETENTION_DAYS` in `ci-test.yml` env | How long failure artifacts are kept |
| Artifact size limit | `ARTIFACT_MAX_MB` in `ci-test.yml` env | Max total size before upload is blocked |
| Gremlins version | `GREMLINS_VERSION` in `Makefile` and `mutation-test.yml` env | Pinned tool version |

Changes to these settings should be reviewed and approved by a maintainer
because they affect the reliability signal visible to all contributors.

---

## CI-only environment variable and secret inventory

Runtime CLI variables (`GLASSBOX_*`) are documented in
[Environment Variables](./environment-variables.md). The tables below inventory
every secret, repository variable, and CI-only environment variable consumed by
`.github/workflows/*.yml` so maintainers can audit workflow inputs and rotation
impact in one place.

### Repository secrets and tokens

| Secret / token | Workflows consuming it | Mapped env var / scope | Behaviour when absent |
|---|---|---|---|
| `secrets.MANIFEST_SIGNING_KEY` | `.github/workflows/release.yml` (`sign-manifest` job only) | `GLASSBOX_MANIFEST_SIGNING_KEY` (PKCS#8 PEM Ed25519 private key for `scripts/sign-manifest.sh`) | Emits a `::warning::` and skips manifest signing cleanly; verifiers never need this secret because the public key is embedded in `manifest.json` |
| `GITHUB_TOKEN` (automatic) | 12 of 13 active workflows declare explicit `permissions:` blocks (`size-check.yml` omits `permissions:` and inherits the repository default) | `contents: read` by default; `release.yml` uses `contents: write` (GitHub Release publish), `changelog-fragment-check.yml` adds `pull-requests: read`, `mutation-test.yml` adds `checks: write` | Provisioned automatically by GitHub Actions (and restricted to read-only on fork PRs); no personal access token (PAT) is required |
| Repository variables (`vars.*`) | None | — | No workflow currently reads `vars.*` |

> **Fork PR safety:** All pull-request validation workflows (`ci-test.yml`,
> `fuzz.yml`, `changelog-fragment-check.yml`, `size-check.yml`,
> `doc-validation.yml`, `obs-doc-validation.yml`, `license-scan.yml`,
> `mutation-test.yml`, `platform-matrix.yml`, `dep-compat.yml`,
> `perf-regression.yml`) and `validation-suite.yml` consume **zero** repository
> secrets.

### CI workflow environment variables

| Variable | Workflows | Value / default in CI | Purpose |
|---|---|---|---|
| `ARTIFACT_MAX_MB` | `ci-test.yml`, `validation-suite.yml` | `"50"` | Maximum staging directory size (MB) enforced by `scripts/redact-logs.sh` before upload |
| `ARTIFACT_RETENTION_DAYS` | `ci-test.yml`, `fuzz.yml`, `platform-matrix.yml`, `dep-compat.yml` | `"7"` (failure/crash workflows); `"30"` (`dep-compat.yml`) | Explicit `retention-days` passed to `actions/upload-artifact@v4` |
| `GLASSBOX_TELEMETRY` | `ci-test.yml`, `dep-compat.yml`, `fuzz.yml`, `obs-doc-validation.yml`, `perf-regression.yml`, `platform-matrix.yml` | `"false"` | Disables telemetry emission during CI runs |
| `GLASSBOX_BINARY` | `ci-test.yml` (`go-integration`), `validation-suite.yml` | `${{ github.workspace }}/bin/glassbox` | Compiled CLI binary path for integration and validation-suite tests |
| `GLASSBOX_BIN` | `dep-compat.yml` (`compat-matrix`) | `${{ github.workspace }}/bin/glassbox` | Compiled CLI binary path for `scripts/dep-compat-capture.sh` |
| `GLASSBOX_SIM_PATH` | `ci-test.yml` (workflow env), `dep-compat.yml` (`compat-matrix`) | `""` in `ci-test.yml` (blocks accidental `PATH` pickup); `${{ github.workspace }}/simulator/target/release/glassbox-sim` in `dep-compat.yml` | Controls simulator binary discovery |
| `GLASSBOX_TEST_HORIZON_URL` | `ci-test.yml` (`horizon-verify`) | `https://horizon-testnet.stellar.org` | Stellar Testnet Horizon REST endpoint; used only on non-PR pushes or PRs carrying the `integration` label |
| `JEST_JUNIT_OUTPUT_DIR`, `JEST_JUNIT_OUTPUT_NAME` | `ci-test.yml` (`ts-test`) | `ci-artifacts/ts`, `junit.xml` | JUnit XML destination for Jest TypeScript test runs |
| `FUZZ_TIME_PR`, `FUZZ_TIME_PUSH`, `FUZZ_TIME_SCHEDULE`, `FUZZ_MEMORY_LIMIT`, `FUZZ_JOB_TIMEOUT` | `fuzz.yml` | `30`, `60`, `300` (seconds), `512` (MB), `600` (seconds) | Per-trigger fuzzing duration, memory limit, and Go test timeout |
| `MUTATION_REPORT_DIR`, `MUTATION_THRESHOLD`, `GREMLINS_VERSION` | `mutation-test.yml` | `mutation-report`, `${{ github.event.inputs.threshold \|\| '70' }}`, `"v0.5.1"` | Gremlins output directory, minimum mutation score, and pinned tool version |
| `REPORT_DIR` | `license-scan.yml` | `license-reports` | Output directory for Go/Rust/Node license and advisory scan artifacts |
| `GOLDEN_DIR`, `DEP_COMPAT_OUTPUT`, `CGO_ENABLED` | `dep-compat.yml` | `internal/depcompat/testdata/golden`, `${{ github.workspace }}/compat-work/${{ matrix.dep_group }}`, `"0"` | Dependency-compatibility golden directory, per-group capture output, and static Go build flag |
| `CHANGELOG_SKIP`, `FRAG_DIR` | `changelog-fragment-check.yml` | `${{ steps.label_check.outputs.skip }}` (`1` if `no-fragment` label present), `changelog/fragments` | Controls fragment requirement waiver and fragment directory for `scripts/check-fragment-required.sh` |
| `SOURCE_DATE_EPOCH` | `doc-validation.yml`, `release.yml` | `${{ github.run_id }}` (`doc-validation.yml`); `git log -1 --format=%ct` (`release.yml`) | Pins timestamps for deterministic doc snapshots and reproducible release builds/archives |
| `GOOS`, `GOARCH`, `CGO_ENABLED`, `GOFLAGS`, `GOPATH`, `GOCACHE` | `release.yml` | Cross-compile matrix targets, `"0"`, `"-mod=readonly"`, isolated `/tmp/gopath-build{1,2}` & `/tmp/gocache-build{1,2}` | Cross-platform Go release builds, read-only module graph, and clean-cache reproducibility verification |
| `VERSION`, `COMMIT_SHA`, `SBOM_TOOL`, `GO_MODULES_JSON`, `CARGO_LOCK`, `PACKAGE_LOCK`, `DIST_DIR` | `release.yml` (`generate-sbom`) | Derived from tag/input and `/tmp/go-modules.json`, `simulator/Cargo.lock`, `package-lock.json`, `dist/release` | Inputs passed to `scripts/generate-sbom.sh` / `cmd/generate-sbom` |
| `BUILD_DATE`, `SIGNER_IDENTITY`, `BUILD_SOURCE_REPOSITORY`, `BUILD_SOURCE_REF`, `BUILD_GO_VERSION`, `BUILD_RUNNER_OS`, `BUILD_WORKFLOW`, `BUILD_RUN_ID` | `release.yml` (`sign-manifest`) | Populated from GitHub context (`ci-pipeline`, `github.*`, `runner.os`, `go version`) | Build provenance metadata embedded in signed `manifest.json` (see [Release Provenance](./release-provenance.md)) |

#### Auditing secrets and workflow variables locally

Assumptions: Linux or macOS shell with `grep` from the repository root; offline,
no credentials or local binaries required.

```bash
# List every secrets.* and vars.* reference across active workflows
grep -rn -E 'secrets\.|vars\.' .github/workflows/*.yml

# List workflow-level and step-level env declarations across active workflows
grep -rn -E '^[[:space:]]*(env:|ARTIFACT_|GLASSBOX_|FUZZ_|MUTATION_|GREMLINS_|REPORT_DIR|GOLDEN_DIR|DEP_COMPAT_|CHANGELOG_SKIP|FRAG_DIR|JEST_JUNIT_|SOURCE_DATE_EPOCH)' .github/workflows/*.yml
```

See also [Environment Variables](./environment-variables.md) for user-facing
runtime variables, [Local CI Replication](./local-ci-replication.md) for
reproducing workflows locally, and [CI Validation Dashboard](./ci-dashboard.md)
for pull-request status checks.


---

## SBOM diff and verification

Every release produces an SPDX 2.3 SBOM (`glassbox-<version>.spdx.json`). Three
scripts work with SBOMs in CI and locally:

- `cmd/generate-sbom` / `scripts/generate-sbom.sh` — generate the SBOM from the
  Go, Rust, and Node lockfiles.
- `scripts/sbom-diff.sh` — compare two SBOMs and report additions, removals,
  version changes, license changes, and policy violations.
- `scripts/verify-sbom.sh` — validate a single SBOM's structure and, with
  `--manifest`, confirm it is covered by the signed release manifest.

### Comparing two releases

```bash
# Compare the previous release SBOM against the current one (Make target)
make sbom-diff PREV_SBOM=dist/old/glassbox-v1.0.0.spdx.json \
               NEW_SBOM=dist/release/glassbox-v1.1.0.spdx.json

# Or call the script directly
bash scripts/sbom-diff.sh old.spdx.json new.spdx.json --policy license-policy.json
```

Text output (the default) lists each category with a count and the affected
components:

```
SBOM diff
  Old : old.spdx.json
  New : new.spdx.json
  Policy: license-policy.json

  Added:          1
  Removed:        1
  Version changes:2
  License changes:0
  Policy violations: 0
  New components (1):
    + github.com/new/dep v1.0.0 (go) [MIT]
  Removed components (1):
    - github.com/old/dep v1.0.0 (go) [MIT]
  Version changes (2):
    ~ github.com/shared/lib (go): v1.5.0 -> v1.6.0
```

For automation, request JSON or Markdown and write it to a file:

```bash
bash scripts/sbom-diff.sh old.spdx.json new.spdx.json \
  --format json --output sbom-diff.json
```

### Exit codes

| Code | Meaning |
|------|---------|
| 0 | No policy violations; additions, removals, and changes are advisory only |
| 1 | A prohibited or undeclared license was found in a new or changed component |
| 2 | A `--fail-on-*` threshold was exceeded (e.g. `--strict`) |

By default only policy violations fail the run. Use `--fail-on-addition`,
`--fail-on-removal`, `--fail-on-license-change`, or `--strict` (all three) to
fail on structural changes as well.

### Interpreting version changes

The diff keys components on their full PURL. The Glassbox SBOM generator embeds
the version in each PURL (e.g. `pkg:golang/github.com/example/lib@v1.2.3`), so a
dependency upgrade normally appears as a **removal** of the old version plus an
**addition** of the new version, not as a "version change". The "Version changes"
category fires only when a component keeps an identical PURL while its
`versionInfo` changes. When reviewing a diff between two Glassbox release SBOMs,
treat a paired removal + addition of the same package name as a version bump.

### Verifying a single SBOM

```bash
# Structural check plus manifest coverage
bash scripts/verify-sbom.sh glassbox-v1.1.0.spdx.json --manifest manifest.json
```

`verify-sbom.sh` checks SPDX-2.3 structure, PURL ecosystem coverage, and (with
`--manifest`) that the SBOM file is listed in the signed manifest with a matching
SHA-256. See [release-manifest.md](./release-manifest.md) for the manifest format
and [license-policy.md](./license-policy.md) for the license rules the diff
enforces.
