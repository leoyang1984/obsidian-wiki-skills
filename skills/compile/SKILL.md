---
name: obsidian-wiki-compile
version: 0.1.0
description: Batch-compile all files in raw/ into the Obsidian-style wiki knowledge base
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

Batch-process all files in `raw/` into the wiki.

1. List all files in `raw/` using Glob.
2. List all existing files in `wiki/concepts/` to identify what's already covered.
3. For each file in `raw/`, read its content and determine:
   - **New content**: extract core concepts, create new concept articles.
   - **Existing article**: supplement with new information, update backlinks.
4. Each article must follow the three-section structure:
   - `## 核心观点` — core thesis/insight
   - `## 关键细节` — supporting details, synthesized across all related sources
   - `## 来源` — backlinks using `[[raw/filename]]` format
5. Use `[[concept-name]]` wikilinks to cross-reference related articles.
6. Update `wiki/index.md` with all new or refreshed entries.

Report: how many articles were created, how many updated.
