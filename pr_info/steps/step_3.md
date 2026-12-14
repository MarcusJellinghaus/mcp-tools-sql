# Step 3 — Rules text: pylint not in the local check gates

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_3.md` exactly.
> Change only the files listed under WHERE. Run the project's required checks, make them
> pass, and produce one commit.

## WHERE

- `.claude/CLAUDE.md` — `## Code quality checks` section only
- `.claude/skills/rebase/SKILL.md` — `allowed-tools` and `## Workflow` step 4 only

## WHAT

### `.claude/CLAUDE.md`

1. The code block after "After making code changes, run:" becomes:
   ```
   mcp__mcp-tools-py__run_mypy_check
   mcp__mcp-tools-py__run_ruff_check
   mcp__mcp-tools-py__run_pytest_check
   ```
2. After the line `All checks must pass before proceeding.` and before the `**Ruff:**` line,
   insert this paragraph verbatim (blank line before and after):
   ```markdown
   **Pylint:** runs in CI only, on every push — not per change, and not in the local check gates (`implement_final`, `mcp-coder rebase`). Run `mcp__mcp-tools-py__run_pylint_check` only when CI reports a pylint finding, or when the issue or the user asks for it. A check list in a plan step or tracker sub-task does not count as asking.
   ```
3. Keep the `**Ruff:**` line, the `**Pytest:**` line, the debugging line, and the
   "Run pylint" row of the tool mapping table unchanged.

### `.claude/skills/rebase/SKILL.md`

1. In `allowed-tools`: `  - mcp__mcp-tools-py__run_pylint_check` →
   `  - mcp__mcp-tools-py__run_ruff_check` (same position).
2. Workflow step 4:
   `4. Run code checks: \`mcp__mcp-tools-py__run_pytest_check\`, \`mcp__mcp-tools-py__run_pylint_check\`, \`mcp__mcp-tools-py__run_mypy_check\``
   → replace `run_pylint_check` with `run_ruff_check` (same position in the list).
3. No other text in the skill changes (out of scope).

Do not change `.claude/settings.local.json` (keeps the `run_pylint_check` grant).

## HOW

Markdown edits only.

## ALGORITHM

```
edit CLAUDE.md check list; insert Pylint paragraph
swap pylint -> ruff in the rebase skill's two spots
run the project's required checks; format; commit
```

## DATA

None.

## Tests

None — no test pins CLAUDE.md or skills.

## Commit message

```
docs(claude): pylint runs in CI only; ruff per change

CLAUDE.md per-change checks become mypy, ruff, pytest; pylint runs only
when CI reports a finding or someone asks (mcp_coder#1860). The rebase
skill names run_ruff_check instead of run_pylint_check, as in
mcp-coder-utils#98.
```
