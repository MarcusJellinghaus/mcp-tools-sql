# Task Status Tracker

## Instructions for LLM

This tracks **Feature Implementation** consisting of multiple **Tasks**.

**Summary:** See [summary.md](./steps/summary.md) for implementation overview.

**How to update tasks:**

1. Change [ ] to [x] when implementation step is fully complete (code + checks pass)
2. Change [x] to [ ] if task needs to be reopened
3. Add brief notes in the linked detail files if needed
4. Keep it simple - just GitHub-style checkboxes

**Task format:**

- [x] = Task complete (code + all checks pass)
- [ ] = Task not complete
- Each task links to a detail file in steps/ folder

---

## Tasks

### Step 1: Make `mssql-integration` required — [step_1.md](./steps/step_1.md)

- [x] Implementation (tests + production code): flip caveat test assertion, update `INTEGRATION_COVERAGE_CAVEAT`, make `mssql-integration` required in `ci.yml`, update docs Tests section and required-checks table
- [x] Quality checks — fix all issues
- [x] Commit message prepared

### Step 2: Warn on an empty PostgreSQL test group — [step_2.md](./steps/step_2.md)

- [ ] Implementation (tests + production code): `::warning::` on exit 5 in `postgresql-integration` job with #29 comment, update PostgreSQL placeholder paragraph in docs
- [ ] Quality checks — fix all issues
- [ ] Commit message prepared

### Step 3: Configure `external-markers`; remove the unused `integration` marker — [step_3.md](./steps/step_3.md)

- [ ] Implementation (tests + production code): verify no `mark.integration` usage, remove `integration` marker, add `[tool.mcp-coder.toolkit.mcp-tools-py] external-markers` in `pyproject.toml`
- [ ] Quality checks — fix all issues
- [ ] Commit message prepared

## Pull Request

- [ ] PR review: review the full branch diff against `main` and address findings
- [ ] PR summary prepared (include the manual post-merge step: add `mssql-integration` to the `main` ruleset's required status checks)
