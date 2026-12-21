# Step 3 — Configure `external-markers`; remove the unused `integration` marker

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_3.md` exactly.
> Steps 1 and 2 are already committed. Change only `pyproject.toml`.
> Run the project's checks; produce one commit.

## WHERE

- `pyproject.toml`

## WHAT

No Python code. No unit test for the config key (issue decision: checked by
hand with `verify` / `test@unattended`). The existing test suite verifies the
marker removal: `--strict-markers` makes any remaining `@pytest.mark.integration`
a collection error.

## Precondition

No test uses the plain `integration` marker. Check with a content search for
`mark\.integration\b` under `tests/`. If any match exists, write one line to
`pr_info/.blocked.txt` and stop.

## HOW

1. In `[tool.pytest.ini_options]` `markers`, delete the line
   `"integration: General integration tests requiring external resources",`.
   Keep the `sqlite_integration`, `mssql_integration` and `postgresql_integration` entries.
2. Directly after the `[tool.mcp-coder.toolkit]` table, add:
   ```toml
   [tool.mcp-coder.toolkit.mcp-tools-py]
   # Markers test@unattended excludes (bare names; replaces mcp-tools-py's defaults).
   # Read by mcp-tools-py in mcp-coder's tool env: needs 7a38380+, older ignores it.
   external-markers = ["mssql_integration", "postgresql_integration"]
   ```

## ALGORITHM

```
mcp-tools-py toolkit (tool env) reads [tool.mcp-coder.toolkit.mcp-tools-py]
  external-markers = [m1, m2] -> test@unattended filter "not m1 and not m2"
  sqlite_integration not listed -> still runs in test@unattended
```

## DATA

- TOML: new table `tool.mcp-coder.toolkit.mcp-tools-py` with key
  `external-markers: list[str]`.
- Pytest marker registry: three markers (`sqlite_integration`,
  `mssql_integration`, `postgresql_integration`).

## Done when

- `pyproject.toml` parses, the test suite passes with `--strict-markers`.
- `external-markers` lists exactly `mssql_integration` and `postgresql_integration`.
- The `integration` marker is gone.
