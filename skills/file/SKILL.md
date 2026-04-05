---
name: obsidian-wiki-file
version: 0.1.0
description: Archive a single clipping or raw document into the Obsidian-style wiki knowledge base
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Bash
---

Archive a document into the wiki knowledge base.

## Step 1 — Read state

Read `.meta/state.json`. If it doesn't exist, create it:
```json
{ "total_archived": 0, "archive_count": 0, "lint_count": 0 }
```

## Step 2 — Archive the document

1. Read the target file from `Clippings/` or `raw/` (the user may specify a filename, or identify it from context).
2. Read `wiki/index.md` to find the most relevant concept article.
3. Update or create `wiki/concepts/<concept-name>.md` with three sections:
   - `## 核心观点` — the core thesis/insight of this concept
   - `## 关键细节` — supporting details, sub-points, examples
   - `## 来源` — backlinks using `[[Clippings/filename]]` or `[[raw/filename]]` format
4. Update `wiki/index.md` to include or refresh the entry for this concept.
   - If the source article's code/tools are deprecated, append `⚠️ SDK已废弃` to the index entry.
   - If the content is clearly outdated, append `⚠️ 内容过时` to the index entry.
5. Use `[[concept-name]]` wikilinks to cross-reference related concept articles where relevant.

## Step 3 — Update state

Increment `total_archived` by 1.

- If `total_archived` ≤ 10: write state, skip to Step 5 (warm-up period).
- If `total_archived` > 10: increment `archive_count` by 1.
  - If `archive_count` = 10: reset to 0, increment `lint_count` by 1, automatically run `/obsidian-wiki-lint`.
    - If `lint_count` = 10: reset to 0, automatically run `/obsidian-wiki-consolidate`.

Write updated state to `.meta/state.json`.

## Step 5 — Confirm

Tell the user:
- Which concept article was updated or created
- Current state: `total_archived`, `archive_count`/10 to next lint, `lint_count`/10 to next consolidate
