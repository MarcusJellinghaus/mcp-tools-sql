# Step 1 — Make `mssql-integration` required

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_1.md` exactly.
> Update the test first, then the coverage caveat, then `ci.yml` and the docs.
> Touch nothing listed under later steps. Run the project's checks; produce one commit.

## WHERE

- `tests/tools/test_ci_coverage_summary.py`
- `tools/ci_coverage_summary.py`
- `.github/workflows/ci.yml` (job `mssql-integration` only)
- `docs/quality-and-security-checks.md` (Tests section, required-checks table)

## WHAT

No new functions. Changed constant in `tools/ci_coverage_summary.py`:

```python
INTEGRATION_COVERAGE_CAVEAT = (
    "_No test carries `postgresql_integration` yet, so the "
    "`postgresql-integration` job contributes no data._"
)
```

`render_step_summary(summary: CoverageSummary, diff_report: str | None) -> str`
is unchanged; it already embeds the constant.

## HOW

1. **Test** — in `test_render_step_summary_includes_caveat_and_table`, replace
   `assert "continue-on-error" in rendered` with
   `assert "continue-on-error" not in rendered`. Keep the assertions for
   `INTEGRATION_COVERAGE_CAVEAT` and `"postgresql_integration"`. The test now
   fails against the old caveat and passes after sub-step 2.
2. **Caveat** — replace the constant as above (drop the mssql sentence).
3. **`ci.yml`, job `mssql-integration`:**
   - Comment `# MSSQL integration tests (best-effort)` → `# MSSQL integration tests (required)`.
   - Delete the line `continue-on-error: true` (job level).
   - In step `Run MSSQL integration tests`, replace the three-line `rc` wrapper with:
     ```yaml
     run: pytest tests -m mssql_integration -v --cov=src/mcp_tools_sql --cov-report=
     ```
     Keep the `env:` block unchanged. Do not touch the `Upload coverage data`
     step (`if: always()` stays) or the `coverage` job.
4. **Docs, Tests section** — replace
   `` (SQL Server 2022 service container, `continue-on-error`, best-effort). Exit code 5 (no tests collected) counts as success for the integration jobs. ``
   with
   `` (SQL Server 2022 service container). Exit code 5 (no tests collected) counts as success for `sqlite-integration`, passes `postgresql-integration` with a `::warning::` annotation, and fails `mssql-integration`. ``
   (re-wrap the paragraph lines as needed). This is the final wording: the
   PostgreSQL warning itself lands in step 2, which does not touch this sentence.
5. **Docs, required-checks table** — Jobs row becomes
   `` | Jobs | `check-forbidden-folders` (PR-only), `unit-tests`, `sqlite-integration`, `postgresql-integration`, `mssql-integration` | ``;
   the line below becomes `` Do not require `coverage` (reporting only). ``

## ALGORITHM

```
mssql step:  pytest -m mssql_integration ...   # exit code is the step result
  exit 0  -> job success
  exit 1  -> job failure (failing test)
  exit 5  -> job failure (no tests collected)
  no continue-on-error -> workflow run fails too
```

## DATA

- Rendered step summary: same Markdown structure; caveat line now PostgreSQL-only.
- CI: `mssql-integration` result now propagates to the workflow run conclusion.

## Done when

- The caveat no longer mentions mssql or `continue-on-error`; its test asserts
  `"continue-on-error" not in rendered` and passes.
- `ci.yml` has no `continue-on-error` on `mssql-integration` and no exit-5 branch there.
- The docs no longer call the mssql job best-effort or say not to require it.
