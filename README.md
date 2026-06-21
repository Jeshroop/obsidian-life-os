# Life OS — Baseplate Vault

An empty, ready-to-use **Obsidian "Life OS" vault**: knowledge management, projects, tasks,
habits, spaced repetition, periodic notes, and a built-in gamification layer ("The System").
All the structure and functionality — none of anyone's personal content.

Fork it, open it in Obsidian, and make it yours.

## What's inside

| Zone | Purpose |
|---|---|
| `Codex/` | Atlas — atomic permanent knowledge (your Zettelkasten) |
| `Library/` | Sources — reference shelf by subject (`Library.base`) |
| `Flashcards/` | Spaced-repetition decks (Obsidian Spaced Repetition plugin) |
| `Ops/` | Efforts — active projects with deadlines |
| `Fleeting/` | Inbox — raw captures, promoted to Codex when ready |
| `Excalidraw/` | Drawings + diagrams |
| `Relics/` | Archive — completed / scrapped / superseded work |
| `TaskNotes/` | Tasks, habits, and Bases views (Task Board, calendar, agenda) |
| `Engine/` | Plumbing — Datacore data, Templater templates, config |
| root | Calendar — daily notes `YYYY-MM-DD-ddd.md` |

`Homepage.md` is the dashboard (task board, habits, live stats). `Vault.md` is the zone map.

## The System (gamification)

Completing TaskNotes tasks earns XP across five stats (Focus, Discipline, Initiative, Recovery,
Output). Tasks carry `stat:` and `difficulty:` fields; the bundled **The System** plugin computes
levels/XP in-process and the dashboards render it. Everything starts at Level 1 — see the two
example tasks in `TaskNotes/Tasks/`.

## Setup

1. Install [Obsidian](https://obsidian.md).
2. **Open this folder as a vault** (`Open folder as vault`).
3. Obsidian will ask to trust the author and enable community plugins — accept to use the bundled setup.
4. Pick a theme in *Appearance* (ships with Iridium active; Chime, Shiba Inu, and Sparkling Night included).
5. Start: create a daily note, add a task, complete it, and watch the stats on `Homepage.md`.

The example notes (`Example Note`, `Example Project`, `Example Source`, the sample tasks and daily
note) are there to show the structure — delete them once you're oriented.

## Notes & licensing

- **Bundled plugins and themes are third-party**, each under its own license. They're included so
  the vault works out of the box; you can also install them yourself via Obsidian's Community
  Plugins browser if you prefer.
- The original vault content (structure, templates, CSS snippets, and the "The System" plugin) is
  released under the MIT License — see `LICENSE`.
- The Claude Code AI command layer is **not** part of this baseplate yet.
