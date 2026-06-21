---
type: database
contains: [Task, Event]
last_updated:
cssclasses:
  - wide-page
  - dashboard
---

# Datacore-Operations

## Tasks

> [!info] Architecture Change (2026-03-28)
> Tasks managed by TaskNotes plugin in `TaskNotes/Tasks/`.
> Each task is a `.md` file with frontmatter properties.
> View and manage via TaskNotes views in [[tasks-default.base]] and [[kanban-default.base]].
> This section is deprecated — see Events below for event logging.

## Events

%% Schema Reference:
id: auto-generated
event_type: task_completion | habit_check | session_log | failure_log | journal_entry — what happened
timestamp: YYYY-MM-DDTHH:MM:SS — when it happened
stat_tags: [] — which stats this affects
difficulty: easy | medium | hard | boss — event difficulty
outcome: perfect | partial | attempted | skipped — how it went
context_tags: [] — domain, environment, task type
energy_state: rested | normal | fatigued | post_cascade — energy at time of event
source_task: [[Task]] | null — linked task
source_note: [[Note]] | null — linked note
xp_earned: int — calculated XP
multipliers_applied: [] — streak, weak_window, etc.
%%

<!-- Records will be added below this line -->

