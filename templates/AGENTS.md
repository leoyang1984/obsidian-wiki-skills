# AGENTS.md — Knowledge Base Setup

> Copy this file to your vault root. It tells Claude Code how your vault is structured.

## Vault Structure

```
vault/
├── AGENTS.md              ← this file
├── Clippings/             ← raw web clippings (read-only, do not modify)
├── raw/                   ← other raw source materials
├── wiki/
│   ├── index.md           ← master index of all wiki articles
│   └── concepts/          ← one .md file per concept
```

## Research Domain

Describe your research domain here so the assistant understands the context.
Example: "LLM Agent Systems Engineering — how to design, build, and maintain LLM-powered agent systems."

## Commands (obsidian-wiki-skills)

| Command | What it does |
|---------|--------------|
| `/obsidian-wiki-file` | Archive a single clipping into wiki/concepts/ |
| `/obsidian-wiki-compile` | Batch-process all files in raw/ into the wiki |
| `/obsidian-wiki-qa` | Query the wiki to answer questions |
| `/obsidian-wiki-connect` | Discover hidden links, gaps, and contrast angles |
| `/obsidian-wiki-lint` | Check cross-references and coverage |
| `/obsidian-wiki-consolidate` | Merge, split, and restructure concepts |
