---
name: obsidian-wiki-lint
version: 0.1.0
description: Lint the Obsidian-style wiki for missing cross-references, uncovered sources, and concept gaps
allowed-tools:
  - Read
  - Glob
---

Perform a quality check on the wiki. Run all three checks and report findings.

**Check 1 — Missing cross-references**
Read all `wiki/concepts/` files. For each concept mentioned by name without a `[[wikilink]]`, report the gap.

**Check 2 — Uncovered sources**
List all files in `Clippings/` and `raw/`. Find any not referenced in any `## 来源` section. Report uncovered files and suggest which concept article they belong to.

**Check 3 — Concept gaps**
From uncovered sources and existing concepts, suggest up to 3 new concept articles worth creating.

Present results in three clearly labeled sections. Offer to fix issues found.
