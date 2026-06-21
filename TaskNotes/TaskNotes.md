---
color: ""
sticker: lucide//clipboard-check
---

# TaskNotes

Task + habit management. Managed by the **TaskNotes** plugin — each task is a standalone `.md` file in `Tasks/` with structured frontmatter, queried by Bases views in `Views/`.

## Layout

- **Tasks/** — One `.md` per task. Drag-and-drop in Base Board updates `status` frontmatter automatically.
- **Habits/** — Habit definitions + `Habits.md` dashboard with streak rendering
- **Views/** — `.base` files (Bases plugin): task list, kanban, calendar, agenda

## Conventions

- **Capture**: inline `- [ ] task #task` anywhere → nightly automation migrates to a TaskNotes file
- **Daily flow**: Day Planner reads the `## Schedule` block of today's daily note; TaskNotes view in the daily note shows due/active items
- **Habits**: Habit Tracker 21 plugin renders streak grids; `maxGap` tolerates 1-2 missed days (forgiving of the occasional miss)
- **Completion**: tasks move to `status: done` (not deleted) — kept for history + XP attribution

Use `/kanban` for full protocol; see `[[Codex]]/Kanban.md` for legacy context if available.
