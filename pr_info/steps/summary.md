# Summary — #111: pylint only in CI, ruff while developing

Propagation of MarcusJellinghaus/mcp_coder#1860 (PR mcp_coder#1880) to mcp-tools-sql.
The toolkit side (pylint leaves `check@quick` / `check@standard`) is
MarcusJellinghaus/mcp-tools-py#335.

## Goal

- pylint runs **only in CI** (already on every push), now in parallel (`--jobs 0`).
- While developing, ruff takes over pylint's error/warning checks: select `PLE` and `PLW`.
- The rules text (CLAUDE.md, `python.md`, docs, rebase skill) says pylint is not part of the
  local check gates.

## Architectural / design changes

No runtime code changes. This is a change to the **quality-check architecture**:

| Before | After |
|---|---|
| Local per-change checks: pylint, pytest, mypy (ruff on a separate line) | Local per-change checks: mypy, ruff, pytest. pylint only when CI reports a finding or someone asks |
| ruff selects two single pylint-port codes: `PLW1510`, `PLE2502` | ruff selects the `PLE` and `PLW` groups (superset of both); `PLR` stays off, so not `PL` as a whole |
| pylint `W0603` (global-statement) enabled | pylint `W0603` disabled — owned by ruff `PLW0603` (keeps config aligned across repos) |
| CI `pylint` job runs single-process | CI `pylint` job runs `--jobs 0` (GitHub runners aren't shared; same results in parallel) |
| `python.md` older local copy | `python.md` copied from mcp_coder `main` (adds tool-by-purpose map, optional-extras import rule, etc.) |

Unchanged on purpose:

- The CI matrix entry name stays `pylint` — it is a required status check on the `main` ruleset.
- `--jobs 0` goes on the CI command, not in `pyproject.toml`.
- `explicit-preview-rules = true` stays, so preview rules (e.g. `PLW1514`) remain off.
- `.claude/settings.local.json` keeps the `run_pylint_check` grant.
- Other stale `.claude/` skills/knowledge files are out of scope (next redeploy sync);
  only the rebase skill's two spots change.
- Security-scanning mentions of `PLE2502` in the docs stay true (enabled through `PLE`).

Measured before planning: `run_ruff_check(select=["PLE","PLW"], target_directories=["src","tests","tools"])`
→ **0 hits**. The ruff change is expected to be config-only.

## Tests

No test pins the ruff `select` list, `ci.yml`, CLAUDE.md or the docs (issue Constraints).
No new tests are written; each step verifies with the project's standard checks.

## Files to modify

| File | Step |
|---|---|
| `pyproject.toml` (`[tool.ruff.lint]`, `[tool.pylint.messages_control]`) | 1 |
| `docs/quality-and-security-checks.md` (Lint section) | 1 |
| `.github/workflows/ci.yml` (`test` matrix, `pylint` entry) | 2 |
| `docs/quality-and-security-checks.md` (Pylint section) | 2 |
| `.claude/CLAUDE.md` ("Code quality checks") | 3 |
| `.claude/skills/rebase/SKILL.md` (allowed-tools, Workflow step 4) | 3 |
| `.claude/knowledge_base/python.md` (replaced by mcp_coder's copy) | 4 |

No files or folders are created (besides `pr_info/`, which is workflow-only).

## Steps

1. ruff `PLE`/`PLW` + pylint `W0603` + docs Lint section.
2. CI pylint `--jobs 0` + docs Pylint section.
3. Rules text: CLAUDE.md check list + Pylint paragraph; rebase skill swaps pylint → ruff.
4. Copy `.claude/knowledge_base/python.md` from mcp_coder `main`.
