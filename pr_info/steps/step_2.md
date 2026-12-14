# Step 2 — CI pylint runs with `--jobs 0`

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_2.md` exactly.
> Change only the files listed under WHERE. Run the project's required checks, make them
> pass, and produce one commit.

## WHERE

- `.github/workflows/ci.yml` — `test` job, `strategy.matrix.check`, the `pylint` entry
- `docs/quality-and-security-checks.md` — `## Pylint` section only

## WHAT

### `.github/workflows/ci.yml`

Replace:
```yaml
          - {name: "pylint", cmd: "pylint --version && pylint ./src ./tests"}  # configuration via pyproject.toml
```
with:
```yaml
          - {name: "pylint", cmd: "pylint --version && pylint --jobs 0 ./src ./tests"}  # configuration via pyproject.toml; --jobs 0: runners aren't shared
```

Keep: the entry's position, `name: "pylint"` (required status check on the `main` ruleset),
no `install:` key (default `.[dev]`). Nothing else in `ci.yml` changes.

### `docs/quality-and-security-checks.md`, `## Pylint`

Section becomes:

```markdown
Errors and warnings; `C` and `R` are off except `R0401` (cyclic imports). Runs alongside
ruff because ruff does not fully cover pylint. CI job `pylint` runs on every push with
`--jobs 0`. It is not part of the local check gates: run `run_pylint_check` only when CI
reports a finding or when asked. See [`pyproject.toml`](../pyproject.toml)
`[tool.pylint.messages_control]`.
```

## HOW

`--jobs 0` goes on the CI command, not as `jobs` in `pyproject.toml`.

## ALGORITHM

```
edit the pylint matrix cmd
edit the docs Pylint section
run the project's required checks; format; commit
```

## DATA

None.

## Tests

None — no test pins `ci.yml` or the docs.

## Commit message

```
ci: run pylint with --jobs 0

GitHub runners aren't shared and results are the same in parallel
(mcp-tools-py#333). Matrix name stays `pylint` (required check).
Docs: pylint runs in CI on every push, not in the local check gates.
```
