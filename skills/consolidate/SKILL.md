---
name: obsidian-wiki-consolidate
version: 0.1.0
description: Consolidate the wiki by merging overlapping concepts, splitting oversized articles, and restructuring the index
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

The wiki has grown large enough to need structural consolidation. Present all proposals first — do not make changes until the user confirms.

**Check 1 — Merge candidates**
Read all `wiki/concepts/` files. Identify articles with significant content overlap. Propose: "Merge `[[A]]` and `[[B]]` into `[[C]]`" with a one-line reason.

**Check 2 — Split candidates**
Identify articles over ~800 words or with multiple unrelated clusters. Propose: "Split `[[A]]` into `[[A1]]` and `[[A2]]`" with a one-line reason.

**Check 3 — Index restructure**
If `wiki/index.md` has more than ~20 entries, propose grouping into 3–5 thematic sections.

After user confirms which proposals to apply:
- Merges: combine content, preserve all `## 来源` links, delete originals, update all wikilinks.
- Splits: create new articles, delete original, update all wikilinks.
- Index: rewrite with new sections, preserving all entries and annotations.

Report: articles merged, split, and index changes made.
