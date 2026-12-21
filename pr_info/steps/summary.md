# Summary — External DB markers and a required mssql job (#114)

Part of MarcusJellinghaus/mcp_coder#1945 (test-tiers epic). Depends on
MarcusJellinghaus/mcp-tools-py#344 (merged via PR #348): `external-markers`
in `[tool.mcp-coder.toolkit.mcp-tools-py]`.

## Goal

- A failing MSSQL test fails the build; the `mssql-integration` job also fails
  when it collects no tests (pytest exit 5).
- The empty PostgreSQL test group shows a visible `::warning::` instead of a
  silent pass.
- `test@unattended` (mcp-tools-py toolkit) skips the server-backed marker
  groups `mssql_integration` and `postgresql_integration`.
- Texts that describe the CI (coverage caveat, its test, docs) match the CI file.

## Architectural / design changes

No source code under `src/` changes. The changes are CI policy and project
configuration:

| Area | Before | After |
|------|--------|-------|
| `mssql-integration` job | Best-effort: job-level `continue-on-error: true`; exit 5 treated as success | Required: no `continue-on-error`; pytest runs directly, so any non-zero exit (incl. 5) fails the job and the run |
| `postgresql-integration` job | Exit 5 → `echo "No tests collected — skipping"`, exit 0 | Exit 5 → `::warning::` annotation pointing at #29, exit 0 |
| `sqlite-integration` job | Exit 5 → success | Unchanged |
| `coverage` job | `needs` all test jobs, `if: always()` | Unchanged — still runs when mssql fails |
| Unattended test tier | mcp-tools-py's built-in marker list (none registered here) | `external-markers = ["mssql_integration", "postgresql_integration"]` replaces the defaults |
| Pytest markers | `integration` registered but unused | `integration` removed (`--strict-markers` stays on) |
| Coverage caveat | Mentions mssql `continue-on-error` and missing PostgreSQL tests | PostgreSQL part only |

Design decisions (KISS):

- mssql exit 5 → no wrapper shell; pytest's own exit code fails the step and
  its "no tests ran" output explains why.
- PostgreSQL exit 5 stays a pass (with warning); making it a failure belongs to #29.
- `external-markers` lists only this repo's own markers (bare names); listing
  mcp-tools-py's defaults would make `verify` warn about unregistered markers.
- `INTEGRATION_COVERAGE_CAVEAT` keeps its name (renaming is churn).
- The config key is read by the mcp-tools-py in mcp-coder's tool env (needs
  commit `7a38380` or later); an older one ignores it silently. No unit test for
  the key — checked by hand with `verify` / `test@unattended`.

## Files modified

| File | Step | Change |
|------|------|--------|
| `tools/ci_coverage_summary.py` | 1 | `INTEGRATION_COVERAGE_CAVEAT` → PostgreSQL part only |
| `tests/tools/test_ci_coverage_summary.py` | 1 | Flip the assertion to `"continue-on-error" not in rendered` |
| `.github/workflows/ci.yml` | 1, 2 | Step 1: mssql job required; step 2: postgresql exit-5 warning |
| `docs/quality-and-security-checks.md` | 1, 2 | Step 1: Tests section (final wording), required-checks table; step 2: PostgreSQL placeholder paragraph |
| `pyproject.toml` | 3 | Add `[tool.mcp-coder.toolkit.mcp-tools-py] external-markers`; remove `integration` marker |

No files or folders are created (besides these plan files).

## Steps

1. `step_1.md` — Make `mssql-integration` required (CI + coverage caveat + test + docs).
2. `step_2.md` — Warn on an empty PostgreSQL group (CI + docs).
3. `step_3.md` — Configure `external-markers`; remove the unused `integration` marker.

## Verification

- Local: the project's standard checks; only `tests/tools/test_ci_coverage_summary.py`
  covers changed code.
- PR CI: `mssql-integration` passes without `continue-on-error`;
  `postgresql-integration` shows the warning annotation.
- By hand (tool env with mcp-tools-py ≥ `7a38380`): `test@unattended` skips the
  two server-backed groups; `verify` reports no `external-markers` warning.

## Manual step after merge (not part of the implementation)

Add `mssql-integration` to the `main` ruleset's required status checks (GitHub UI).
