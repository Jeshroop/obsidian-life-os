---
sticker: lucide//file-stack
---

# _Data

Datacore databases + reference documentation that vault automation reads from.

## Datacore databases

- [[Datacore-Operations]] — Tasks, events (high-write)
- [[Datacore-Stats]] — Stats, XP, levels (computed daily by `Engine/Scripts/stat_engine.py`)
- [[Datacore-Reference]] — Projects, decisions, sources (low-write)
- [[Journal-DB]] — Journal entries
- [[Media-DB]] — Media tracking (anime, manga, games, books)

Database files use `type: database` frontmatter and *intentionally have no `tags:` field* (per the [[Obsidian Auto-Tagging]] convention — keeps them out of tag clusters).

## Reference documentation

- [[Datacore]] — Datacore plugin architecture, query syntax, JSX view rendering, blacksmithgu's design notes
- [[Obsidian Auto-Tagging]] — Five-layer tagging system: linter rules, templater frontmatter, AI assistance, conventions, audit workflow
- [[Obsidian CSS Snippets]] — CSS cascade, selectors, snippet structure, Style Settings integration
- [[Obsidian Design and UI Plugins]] — Inventory + config of every UI/design plugin in this vault
- [[Obsidian Vault Maintenance]] — Maintenance commands, plugins, automated workflows
