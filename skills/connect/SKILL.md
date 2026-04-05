---
name: obsidian-wiki-connect
version: 0.1.0
description: Discover hidden connections between wiki articles — missing links, knowledge gaps, and contrast angles
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

Analyze all wiki articles to discover hidden relationships and knowledge gaps.

1. Read all files in `wiki/concepts/`.
2. Analyze for:
   - **Hidden links**: articles related in content but not yet cross-linked — suggest adding `[[wikilinks]]`
   - **Common themes**: topics that appear across multiple articles but have no dedicated article yet
   - **Interesting contrasts**: concept pairs worth comparing side by side
   - **Knowledge gaps**: articles implied by existing content but not yet written

3. Present findings in four labeled sections:

```
### 建议添加 Backlink
- [[A]] ↔ [[B]]：reason

### 建议新建条目
- 新概念名：can synthesize from [[X]] and [[Y]]

### 有趣的对比角度
- [[概念A]] vs [[概念B]]：dimension worth comparing

### 值得深入探索的问题
- question derived from existing wiki content
```

4. Ask the user: apply suggested backlinks now, or proceed to `/obsidian-wiki-consolidate`?
