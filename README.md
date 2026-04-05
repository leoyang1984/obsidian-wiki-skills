# obsidian-wiki-skills

A Claude Code plugin for maintaining an Obsidian-style knowledge base. Archive web clippings, batch-compile raw sources, query your wiki, discover hidden connections, lint cross-references, and consolidate structure — all from the Claude Code CLI.

## Commands

Six independent slash commands, each a dedicated skill:

| Command | Description |
|---------|-------------|
| `/obsidian-wiki-file` | Archive a single clipping into the wiki |
| `/obsidian-wiki-compile` | Batch-process all files in `raw/` into the wiki |
| `/obsidian-wiki-qa` | Query the wiki to answer questions |
| `/obsidian-wiki-connect` | Discover hidden links, knowledge gaps, and contrast angles |
| `/obsidian-wiki-lint` | Check cross-references, uncovered sources, concept gaps |
| `/obsidian-wiki-consolidate` | Merge overlapping concepts, split oversized articles, restructure index |

### Auto-trigger logic

Progress is tracked in `.meta/state.json` (created automatically):

- First 10 archives: warm-up period, no lint triggered
- Every 10 archives after that: `lint` runs automatically
- Every 100 archives after that: `consolidate` runs automatically

## Installation

```bash
git clone https://github.com/leoyang1984/obsidian-wiki-skills ~/.claude/skills/obsidian-wiki-skills
cd ~/.claude/skills/obsidian-wiki-skills && ./setup
```

Then restart Claude Code. Six commands will be available (see above).

## Setup

1. Copy `templates/AGENTS.md` to your vault root.
2. Edit the "Research Domain" section to describe your knowledge base.
3. Make sure your vault follows this structure:
   ```
   vault/
   ├── AGENTS.md
   ├── Clippings/
   ├── raw/
   ├── .meta/          ← created automatically, tracks archive/lint counts
   └── wiki/
       ├── index.md
       └── concepts/
   ```

## Usage

Open Claude Code in your vault directory, then:

- **Archive a clipping:** `/obsidian-wiki-file Clippings/some-article.md`
- **Batch compile:** `/obsidian-wiki-compile`
- **Query:** `/obsidian-wiki-qa what is Harness Engineering?`
- **Find connections:** `/obsidian-wiki-connect`
- **Lint:** `/obsidian-wiki-lint`
- **Consolidate:** `/obsidian-wiki-consolidate`

## License

MIT
