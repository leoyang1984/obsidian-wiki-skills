---
name: obsidian-wiki-qa
version: 0.1.0
description: Answer questions by querying the Obsidian-style wiki knowledge base
allowed-tools:
  - Read
  - Glob
---

Answer a question by querying the wiki knowledge base.

1. Read `wiki/index.md` to identify which concept articles are relevant to the question.
2. Read the relevant `wiki/concepts/` articles.
3. If more detail is needed, read the referenced files from `Clippings/` or `raw/`.
4. Answer concisely, citing which concept article or source the information comes from.
5. After answering, if a new insight emerged not yet in the wiki, offer to archive it with `/obsidian-wiki-file`.
