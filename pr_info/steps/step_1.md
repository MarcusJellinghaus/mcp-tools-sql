# Step 1 — ruff selects `PLE` and `PLW`; pylint `W0603` owned by ruff

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_1.md` exactly.
> Change only the files listed under WHERE. Run the project's required checks, make them
> pass, and produce one commit.

## WHERE

- `pyproject.toml` — `[tool.ruff.lint]` and `[tool.pylint.messages_control]`
- `docs/quality-and-security-checks.md` — `## Lint` section only

## WHAT

### `pyproject.toml`, `[tool.ruff.lint]`

1. Top comment line
   `# TRY, EM, PL (except PLW1510) rejected — see mcp_coder #1172, #1181.`
   becomes
   `# TRY, EM rejected — see mcp_coder #1172, #1181.`
2. In `select`, replace these four lines (after `"I",`):
   ```toml
       # PLW1510 only: the PL prefix would re-enable pylint's disabled R category (PLR09xx).
       "PLW1510",
       # PLE2502 bidirectional-unicode: covers bandit B613 (trojansource), which has no S port.
       "PLE2502",
   ```
   with:
   ```toml
       # PLE and PLW: ruff takes over pylint's E/W checks while developing, because
       # pylint runs only in CI (mcp_coder#1860).
       # Not PL as a whole: PL would also enable PLR, pylint's refactor
       # category, which is off here (mcp_coder#1163).
       # PLE includes PLE2502 bidirectional-unicode: covers bandit B613 (trojansource), which has no S port.
       "PLE",
       "PLW",
   ```
3. Leave `preview = true` and `explicit-preview-rules = true` unchanged.

### `pyproject.toml`, `[tool.pylint.messages_control]`

Directly after the `"W0611",` line, insert:
```toml
    "W0603",   # global-statement — owned by ruff PLW0603
```

### `docs/quality-and-security-checks.md`, `## Lint`

Replace the first paragraph's rule list and rejection sentence so it reads:

```markdown
ruff, rule set in [`pyproject.toml`](../pyproject.toml) `[tool.ruff.lint]`: `D` (Google
convention), `ANN`, selected `DOC`, `SIM`, `E`, `F`, `C4`, `B`, `S`, `UP`, `I`, `PLE` and
`PLW` (not `PL` as a whole: it would enable `PLR`; pylint `W0603` is owned by ruff
`PLW0603`). `TRY`, `EM` and the rest of `PL` were rejected in mcp_coder (#1172, #1181).
```

The old clause "`PL` is not selected wholesale because it would re-enable pylint's disabled
`R` category" is dropped (the parenthetical replaces it). Keep the Gotcha paragraph and the
"CI job `ruff`…" line. Do not touch the Overview table or the Security scanning section
(`PLE2502` mentions stay true).

## HOW

Config/doc edits only; no imports, no code.

## ALGORITHM

```
edit ruff select + comments; add pylint W0603
run ruff over src, tests, tools (CI's ruff scope)
for each PLE/PLW hit: refactor, or `# noqa: <code>  # <reason>`
run the project's required checks; format; commit
```

Expected hits: 0 (measured during planning). If hits appear, fix them in this same commit
(the local gate fails on ruff findings).

## DATA

None.

## Tests

None — no test pins the ruff `select` list or the docs.

## Commit message

```
build(ruff): select PLE and PLW; pylint W0603 owned by ruff

ruff takes over pylint's E/W checks while developing, since pylint runs
only in CI (mcp_coder#1860). Replaces the single codes PLW1510 and
PLE2502 (both included). PL as a whole stays off: it would enable PLR.
Disable pylint W0603 in favour of ruff PLW0603, aligned with mcp_coder.
```
