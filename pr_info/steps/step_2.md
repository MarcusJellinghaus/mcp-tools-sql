# Step 2 — Warn on an empty PostgreSQL test group

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_2.md` exactly.
> Step 1 is already committed (it already wrote the Tests-section sentence about
> the PostgreSQL warning). Touch only the PostgreSQL job and the doc passage
> named here. Run the project's checks; produce one commit.

## WHERE

- `.github/workflows/ci.yml` (job `postgresql-integration`, step `Run PostgreSQL integration tests`)
- `docs/quality-and-security-checks.md` (PostgreSQL placeholder paragraph only)

## WHAT

No Python code. No test (CI YAML is verified by the PR's CI run).

## HOW

1. **`ci.yml`** — in step `Run PostgreSQL integration tests`, add a step comment
   above `run:` and change the exit-5 branch:
   ```yaml
   # Exit 5 (no tests collected) passes with a warning until the PostgreSQL
   # backend lands: MarcusJellinghaus/mcp-tools-sql#29.
   run: |
     rc=0; pytest tests -m postgresql_integration -v --cov=src/mcp_tools_sql --cov-report= || rc=$?
     if [ $rc -eq 5 ]; then echo "::warning::No postgresql_integration tests collected (PostgreSQL backend not implemented, MarcusJellinghaus/mcp-tools-sql#29)"; exit 0; fi
     exit $rc
   ```
   Leave `env:`, the service container and the upload step unchanged.
2. **Docs, PostgreSQL placeholder paragraph** (under the required-checks table) becomes:
   `` `postgresql-integration` currently collects no tests (the PostgreSQL backend is not implemented, #29); exit 5 passes with a `::warning::` annotation. It stays required as a placeholder. ``

## ALGORITHM

```
rc = pytest -m postgresql_integration ...
if rc == 5: emit ::warning:: (shows in run summary); exit 0
else:       exit rc
```

## DATA

- CI: `postgresql-integration` still succeeds on exit 5, now with a visible
  warning annotation on the run.

## Done when

- The PostgreSQL exit-5 branch prints the `::warning::` line and the step comment points at #29.
- `sqlite-integration` is untouched.
- The PostgreSQL placeholder paragraph describes the warning.
