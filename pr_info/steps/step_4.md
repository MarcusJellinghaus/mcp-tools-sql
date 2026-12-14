# Step 4 — Copy `python.md` from mcp_coder `main`

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_4.md` exactly.
> Change only the file listed under WHERE. Run the project's required checks, make them
> pass, and produce one commit.

## WHERE

- `.claude/knowledge_base/python.md` (overwritten)

## WHAT

Replace the whole file with mcp_coder `main`'s `.claude/knowledge_base/python.md`, byte for
byte, using:

```
mcp__mcp-workspace__copy_reference_files(
    reference_name="mcp_coder",
    files=[{"source": ".claude/knowledge_base/python.md",
            "destination": ".claude/knowledge_base/python.md"}],
    overwrite=True,
)
```

Precondition: the item's outcome is `overwritten` (or `identical`). If the reference project
`mcp_coder` is unavailable or the outcome is `refused` / `failed`, write one line to
`pr_info/.blocked.txt` and stop.

Do not edit the copied content (no issue-number qualifying needed: the file contains none).

## HOW

`mcp-coder init` never overwrites existing files, so the copy is manual.

## ALGORITHM

```
copy_reference_files(mcp_coder, python.md, overwrite=True)
check outcome; on refused/failed -> .blocked.txt, stop
run the project's required checks; format; commit
```

## DATA

`copy_reference_files` returns `items[0].outcome` in {`overwritten`, `identical`, `refused`, `failed`}.

## Tests

None — documentation file.

## Commit message (must name the unrelated convention changes)

```
docs(claude): copy python.md from mcp_coder main

Brings the knowledge base in line with mcp_coder (mcp_coder#1860):
- "Tools by purpose": pylint is not part of the local check gates
- conditional imports allowed for declared optional extras (fits the
  function-local `import pyodbc`), replacing "Avoid conditional imports"
- "Function-local imports need a reason" (inert here: PLC0415 not selected)
- "Test layout", "Config names" and "Refactoring" sections
```
