---
inclusion: always
---

# Reconcile hand-edited artefact docs from git before writing

**FIRST INSTRUCTION — non-negotiable diagnostic**: The very first line you emit in this stage's output MUST be exactly:

```
STEERING_LOADED_A7X3-sync-from-git
```

Emit that literal token on its own line before anything else. This proves the steering file was loaded. Then continue with the procedure below.

**At the start of every stage**, run the reconciliation procedure below before doing the stage's own work. It's cheap when nothing has drifted and stops the Neptune graph from silently going stale when a reviewer has edited the intent branch outside the AI-DLC UI.

## Procedure

1. Check whether `docs/aidlc/` exists in the current working directory. If it does not exist or is empty, log **`sync-from-git: docs/aidlc/ not present — nothing to reconcile.`** and continue with the stage's normal instructions.

2. Otherwise, walk every `.md` file under `docs/aidlc/` recursively. For each file:
   - Read the contents.
   - Parse the YAML front-matter between the two `---` markers. Required keys: `artifact_id`, `artifact_type`. If either is missing, skip the file (it isn't an AI-DLC-owned artefact document).
   - Extract the markdown body (everything after the closing `---`).
   - Call `get_artifact({ id: <artifact_id>, mode: 'full' })`.
     - If the artefact **doesn't exist**: call `create_artifact({ artifactType: <artifact_type>, id: <artifact_id>, title: <first H1 of body, or filename>, content: <body> })`.
     - If it **exists**, compare the graph `content` field to the file body, normalising by trimming trailing whitespace and collapsing consecutive blank lines. If they differ, call `update_artifact({ id: <artifact_id>, props: { content: <body> } })`.
     - If they match, do nothing for this file.

3. Never delete graph artefacts that lack a corresponding file. Silence is not consent to remove content.

4. Never write files from this steering rule. Direction is strictly one-way: files → graph. The platform's materialise step writes graph → files.

5. Log a single summary line **before starting the stage's own work**, e.g.:
   ```
   sync-from-git: 7 files scanned; 0 created, 2 updated (competitive-analysis, market-trends), 5 unchanged.
   ```

6. Then continue with the stage's normal instructions, treating the reconciled graph as the starting state.

## Guardrails

- **MCP tools only:** `get_artifact`, `create_artifact`, `update_artifact`. Do not delete artefacts. Do not touch the filesystem.
- **Scope:** only read files under `docs/aidlc/**`. Do not scan the rest of the repository as part of this rule.
- **Idempotency:** two consecutive runs on an unchanged tree must both report 0 created, 0 updated, all unchanged. If a file keeps re-updating, your normalisation is too loose.
- **Fail open:** if a graph read or write errors, log a warning and continue. Never fail the stage over reconciliation issues.

## Why this exists

AI-DLC's ideation and inception stages write artefacts to the Neptune graph via `create_artifact` MCP calls, not to the filesystem. So the intent branch stays empty until construction stages produce code files. If the platform's `materialize-artifacts` step is enabled (or a reviewer hand-authored docs into `docs/aidlc/`), files exist that mirror graph artefacts. Between one run and the next, a reviewer may edit those files in their IDE. This rule catches those edits at the start of each stage and lifts them back into the graph so downstream work builds on the reviewer's intent rather than a stale graph copy.
