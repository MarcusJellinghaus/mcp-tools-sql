# Quality and Security Checks

Which automated checks run on mcp-tools-sql, and why. Details stay in the linked config
files. Modelled on mcp_coder's `docs/repository-setup/quality-and-security-checks.md`.

## Overview

| Area | Tool(s) | Why | MCP tool | Links |
|---|---|---|---|---|
| [Lint](#lint) | ruff | Bugs, style and docstring gaps in one fast pass | `run_ruff_check` | [`pyproject.toml`](../pyproject.toml), [`ci.yml`](../.github/workflows/ci.yml) |
| [Formatting](#formatting) | ruff format, ruff `I` | One tool for layout and import order | `run_format_code` | [`pyproject.toml`](../pyproject.toml), [`ci.yml`](../.github/workflows/ci.yml) |
| [Types](#types) | mypy strict | Type errors, including breaks from upstream packages | `run_mypy_check` | [`pyproject.toml`](../pyproject.toml), [`ci.yml`](../.github/workflows/ci.yml), [`upstream-compat-check.yml`](../.github/workflows/upstream-compat-check.yml) |
| [Pylint](#pylint) | pylint | Errors and warnings ruff does not cover | `run_pylint_check` | [`pyproject.toml`](../pyproject.toml), [`ci.yml`](../.github/workflows/ci.yml) |
| [Architecture](#architecture) | import-linter, tach, vulture, pylint `R0401` | Module boundaries, no cycles, no dead code | `run_lint_imports_check`, `run_tach_check`, `run_vulture_check` | [`.importlinter`](../.importlinter), [`tach.toml`](../tach.toml), [`ci.yml`](../.github/workflows/ci.yml), [`architecture.md`](architecture/architecture.md) |
| [File size](#file-size) | `mcp-coder check file-size` | Small files fit an LLM's context window | `check_file_size` | [`.large-files-allowlist`](../.large-files-allowlist), [`ci.yml`](../.github/workflows/ci.yml) |
| [Dependencies](#dependencies) | deptry, Dependabot | Declared dependencies match imports; stay current | `run_deptry_check`; Dependabot: none | [`pyproject.toml`](../pyproject.toml), [`dependabot.yml`](../.github/dependabot.yml) |
| [Coverage](#coverage) | pytest-cov, diff-cover | Show what tests reach, without gating | `run_pytest_check` | [`ci.yml`](../.github/workflows/ci.yml), [`ci_coverage_summary.py`](../tools/ci_coverage_summary.py) |
| [Security scanning](#security-scanning) | ruff `S`, `PLE2502`, CodeQL, OpenSSF Scorecard | Insecure code and supply-chain risks | `run_ruff_check`; CodeQL, Scorecard: none | [`pyproject.toml`](../pyproject.toml), [`scorecard.yml`](../.github/workflows/scorecard.yml), [`SECURITY.md`](../SECURITY.md) |
| [Tests](#tests) | pytest | Behaviour stays correct | `run_pytest_check` | [`pyproject.toml`](../pyproject.toml), [`ci.yml`](../.github/workflows/ci.yml) |
| [Repo hygiene](#repo-hygiene) | CI jobs, `tools/check_*.py`, lychee (local only) | Keep scratch files and URL dependencies out; markdown links resolve | none | [`ci.yml`](../.github/workflows/ci.yml), [`check_no_url_deps.py`](../tools/check_no_url_deps.py), [`lychee_check.sh`](../tools/lychee_check.sh) |
| [Repo settings](#repo-settings-manual-github-ui) | `mcp-coder verify`, branch ruleset | GitHub security features and required checks are on | none | [Checklist](#repo-settings-manual-github-ui) |
| [Badges](#badges) | README badges | Check state visible at a glance | none | [`README.md`](../README.md) |

## Principles

- Every enabled or rejected choice has a recorded reason, in the config comment or its issue.
- A rule that starts firing later is either fixed or ignored with a reason. It is never
  suppressed silently.

## Tool support

- **mcp-tools-py** runs the checks locally: `run_ruff_check`, `run_ruff_fix`,
  `run_pylint_check`, `run_mypy_check`, `run_pytest_check`, `run_vulture_check`,
  `run_lint_imports_check`, `run_tach_check`, `run_deptry_check`, `run_format_code`.
- **mcp-workspace** reads CI and PR status (`check_branch_status`, `github_pr_view`) and
  provides `check_file_size`.
- **Gaps** (shell, mcp-coder CLI or CI only): the [Repo hygiene](#repo-hygiene)
  jobs, lychee, CodeQL, Scorecard, Dependabot, `mcp-coder verify`.

## Lint

ruff, rule set in [`pyproject.toml`](../pyproject.toml) `[tool.ruff.lint]`: `D` (Google
convention), `ANN`, selected `DOC`, `SIM`, `E`, `F`, `C4`, `B`, `S`, `UP`, `I`, `PLE` and
`PLW` (not `PL` as a whole: it would enable `PLR`; pylint `W0603` is owned by ruff
`PLW0603`). `TRY`, `EM` and the rest of `PL` were rejected in mcp_coder (#1172, #1181).

Gotcha: `explicit-preview-rules = true`, so preview rules fire only when selected by exact
code. A bare `DOC` or `SIM905`-style prefix enforces nothing; list `DOC201`, `SIM905` etc.
individually.

CI job `ruff`, over `src`, `tests` and `tools`.

## Formatting

`ruff format` plus ruff `I` replaced black and isort: one tool, no two sorters disagreeing.
CI jobs `ruff-format` (layout) and `ruff` (import order). `run_format_code` runs both
locally (`[tool.mcp-tools-py] formatter = "ruff"`).

## Types

mypy strict (`[tool.mypy]`), CI job `mypy` over `src` and `tests`. The job installs the
lean `typecheck` extra (mypy, pytest, `types-tabulate`) instead of `.[dev]`; `dev`
includes it via a self-reference. A matrix entry selects its install target with
`install:` (default `.[dev]`).
[`upstream-compat-check.yml`](../.github/workflows/upstream-compat-check.yml) runs mypy
strict and a runtime import of every module against upstream main of mcp-coder-utils, on
`repository_dispatch` or `workflow_dispatch`, so interface breaks show before a release.

## Pylint

Errors and warnings; `C` and `R` are off except `R0401` (cyclic imports). Runs alongside
ruff because ruff does not fully cover pylint. CI job `pylint` runs on every push with
`--jobs 0`. It is not part of the local check gates: run `run_pylint_check` only when CI
reports a finding or when asked. See [`pyproject.toml`](../pyproject.toml)
`[tool.pylint.messages_control]`.

## Architecture

PR-only `architecture` matrix, one job per tool:

| Job | Config | Script |
|---|---|---|
| `import-linter` | [`.importlinter`](../.importlinter) | [`lint_imports.sh`](../tools/lint_imports.sh) |
| `tach` | [`tach.toml`](../tach.toml) | [`tach_check.sh`](../tools/tach_check.sh) |
| `vulture` | `vulture_whitelist.py` | [`vulture_check.sh`](../tools/vulture_check.sh) |
| `deptry` | `[tool.deptry]` | [`deptry_check.sh`](../tools/deptry_check.sh) |

Pylint `R0401` catches cyclic imports on every push (pycycle was dropped as redundant,
as in mcp_coder). Import-linter isolation contracts:

- `mcp_coder_utils_isolation` keeps `mcp_coder_utils` behind the shims in
  `mcp_tools_sql.utils`.
- `subprocess_isolation` forbids importing `subprocess` in `src` and `tests`; use
  `execute_subprocess` from `mcp_tools_sql.utils.subprocess_runner`.
- `sqlglot_isolation`: `sqlglot` → `mcp_tools_sql.sql_ast` (and `tests/sql_ast`).
- `pyodbc_isolation`: `pyodbc` → `mcp_tools_sql.backends`.
- `psycopg_isolation`: no allowed importer — nothing may import `psycopg` until the
  PostgreSQL backend (#29) re-adds `backends/postgresql.py` with an
  `mcp_tools_sql.backends` ignore.
- `sqlite3_isolation`: `sqlite3` → `mcp_tools_sql.backends` (and `tests/backends`,
  `tests/sqlite_fixtures.py`).
- `no_test_imports_in_source` forbids `src` importing from `tests`.
- `no_mcp_on_export_path` forbids importing `mcp` anywhere except
  `mcp_tools_sql.server`, so the toolset can be used without the MCP SDK.

See [`architecture.md`](architecture/architecture.md).

## File size

Small files suit an LLM's limited context window. CI job `file-size` runs
`mcp-coder check file-size --max-lines 750 --allowlist-file .large-files-allowlist`.
Locally `check_file_size` applies the same allowlist. The allowlist is empty: do not add
entries, split the file.

## Dependencies

deptry (`[tool.deptry]`) checks that declared dependencies match the imports in `src`;
PR-only CI job `deptry`. `psycopg` has a `DEP002` (unused dependency) ignore: it is
declared in the `postgresql` / `all-backends` extras but not imported until the
PostgreSQL backend (#29). Dependabot updates `pip` and `github-actions` weekly
([`dependabot.yml`](../.github/dependabot.yml)).

## Coverage

Reported, never a gate. Jobs `unit-tests`, `sqlite-integration`, `postgresql-integration`
and `mssql-integration` each upload a `.coverage.*` file. The `coverage` job combines
them and, on PRs, writes a diff-cover summary to the job summary. Without coverage data
the job writes a "no coverage data" note and still succeeds. Local digest:
`run_pytest_check(coverage=True)`.

### Coverage badge

On every push to `main`, the `coverage` job writes the combined total to a public gist
(`Update coverage badge` step, `continue-on-error`, so a broken token never fails CI);
shields.io renders the README badge from the gist's raw URL. The step is skipped when
there is no coverage data.

The gist is **shared with mcp_coder** (ID `9a7892066964f11765a07d74285ad104`, one file per
repo). The filename here must stay `mcp-tools-sql-coverage.json`; `mcp_coder-coverage.json`
would overwrite mcp_coder's badge. One-time setup, mirroring mcp_coder's
`docs/repository-setup/github.md` "Coverage badge":

1. Create the gist file `mcp-tools-sql-coverage.json` in the shared gist, with placeholder
   content `{"schemaVersion": 1, "label": "coverage", "message": "pending", "color": "lightgrey"}`.
2. Create a fine-grained PAT with the account permission **Gists: read and write** only,
   repository access "Public repositories" (read-only), no expiration. The PAT must belong
   to the gist's owner account (same account as mcp_coder's, so the existing owner works).
3. Add repo secret `BADGE_GIST_TOKEN` = the PAT and repo variable `BADGE_GIST_ID` =
   `9a7892066964f11765a07d74285ad104`.

The badge shows missing or "pending" until the first push to `main` after setup. If the PAT
is replaced by an expiring one, the badge silently stops updating on expiry.

## Security scanning

- ruff `S` (flake8-bandit port) and `PLE2502` (bidirectional Unicode, covers bandit
  `B613`). Per-file ignores for tests are documented in `pyproject.toml`.
- OpenSSF Scorecard ([`scorecard.yml`](../.github/workflows/scorecard.yml)) runs weekly
  and on pushes to main, and uploads SARIF to code scanning.
- CodeQL runs as GitHub default setup (no workflow file; languages `actions` and
  `python`). See [Repo settings](#repo-settings-manual-github-ui).
- All actions are pinned to commit SHAs; Dependabot keeps the pins current.
- Signed release artifacts: the `attach-signed-artifacts` job in
  [`publish.yml`](../.github/workflows/publish.yml) runs after `publish` on each GitHub
  release. It attests build provenance for `dist/*` (`actions/attest-build-provenance`,
  Sigstore) and uploads the wheel, sdist and `provenance.sigstore.json` to the release.
  Its `contents: write`, `id-token: write` and `attestations: write` permissions are
  scoped to that job; the workflow default stays `contents: read`. Verify a downloaded
  file with `gh attestation verify <file> --repo MarcusJellinghaus/mcp-tools-sql`. The
  release tag comes from the event (`github.event.release.tag_name`), so the
  prefix-less tag format (`0.1.0`) needs no special handling. Untested until the next
  release.
- `approve-command.yml` runs `/approve` only for `OWNER`, `MEMBER` and `COLLABORATOR`
  comment authors.
- Vulnerability reporting policy: [`SECURITY.md`](../SECURITY.md).

`mcp-coder verify` reports CodeQL `[OK]` only because Scorecard's `upload-sarif` step
matches the `github/codeql-action/*` prefix. Default setup itself is not detected.

## Tests

pytest, split by marker: `unit-tests` (no integration markers), `sqlite-integration`,
`postgresql-integration` (Postgres 16 service container) and `mssql-integration` (SQL
Server 2022 service container). Exit code 5 (no tests collected) counts as success for
`sqlite-integration`, passes `postgresql-integration` with a `::warning::` annotation,
and fails `mssql-integration`. See `[tool.pytest.ini_options]` in
[`pyproject.toml`](../pyproject.toml). `.python-version` pins the local interpreter
to 3.11, the version CI uses.

## Repo hygiene

- `check-forbidden-folders` (PR-only): blocks `pr_info/` and `.scratch/`.
- `no-url-deps` ([`check_no_url_deps.py`](../tools/check_no_url_deps.py)): no direct URL
  dependencies in `[project]` dependencies or extras; PyPI rejects them.
- `forbidden-calls` (mcp_coder's text scan for literal `["git", ...]` argv lists and
  direct `mcp_workspace` imports) was evaluated and not ported: this repo has no git
  subprocess code, and the `mcp_coder_utils_isolation` import-linter contract already
  covers the shim boundary.
- `lychee` (local only, not in CI): checks markdown links and `#anchors` in `README.md`,
  `SECURITY.md` and `docs/**/*.md`. Run `tools/lychee_check.bat` (cmd) or
  `tools/lychee_check.sh` (Git Bash). It is offline by default (local files, no network);
  remove `--offline` in the script to also check external URLs, which can report
  transient TLS or network errors that are not broken links. Adding it to CI is a possible
  later step; mcp_coder does not run it there either.
  - Install: single binary, no toolchain. Download the release asset from
    [lychee releases](https://github.com/lycheeverse/lychee/releases)
    (`gh release download --repo lycheeverse/lychee --pattern "lychee-x86_64-pc-windows-msvc.zip*"`),
    check the zip's SHA-256 against the `.sha256` file (hash on its second line), extract
    `lychee.exe` and put it on `PATH`.

## Repo settings (manual, GitHub UI)

`mcp-coder verify` reports the `GITHUB SECURITY` section; turning features on happens in
the GitHub UI under Settings. Checklist:

- [x] Code security: CodeQL, default setup
- [x] Code security: private vulnerability reporting
- [x] Code security: Dependabot alerts and Dependabot security updates
- [x] Code security: secret scanning and push protection
- [ ] Code security: secret scanning extras (non-provider patterns, validity checks);
  optional, UI only (the REST API accepts but ignores them)
- [x] Rules: branch ruleset on `main` (require PR, block force push and deletion,
  required status checks below, strict mode)
- [x] General: auto-delete head branches on merge
- [x] Actions: require actions to be pinned to a full-length SHA
- [x] Secrets and variables: repo secret `BADGE_GIST_TOKEN` (fine-grained PAT, only
  "Gists: read and write") and repo variable `BADGE_GIST_ID` =
  `9a7892066964f11765a07d74285ad104`, plus the gist file `mcp-tools-sql-coverage.json`
  (see [Coverage badge](#coverage-badge))

Required status checks (names as reported by CI):

| Source | Check names |
|---|---|
| `test` matrix | `ruff-format`, `pylint`, `ruff`, `mypy`, `no-url-deps`, `file-size` |
| `architecture` matrix (PR-only) | `import-linter`, `tach`, `vulture`, `deptry` |
| Jobs | `check-forbidden-folders` (PR-only), `unit-tests`, `sqlite-integration`, `postgresql-integration`, `mssql-integration` |

Do not require `coverage` (reporting only).

`postgresql-integration` currently collects no tests (the PostgreSQL backend is not
implemented, #29); exit 5 passes with a `::warning::` annotation. It stays required as a
placeholder.

**Job-name rule:** required status checks must match CI job names. Matrix entries report
under their `name`, not the job id (`test`, `architecture`). A renamed or removed job
blocks every PR until the ruleset is updated.

## Badges

README badges give the check state at a glance: CI, PyPI, Python version, license, ruff,
mypy, architecture, coverage ([setup](#coverage-badge)), OpenSSF Scorecard, CodeQL.
