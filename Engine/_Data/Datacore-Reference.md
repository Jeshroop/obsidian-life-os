---
type: database
contains: [Project, Decision, Source]
last_updated:
cssclasses:
  - wide-page
  - dashboard
---

# Datacore-Reference

## Projects

%% Schema Reference:
id: auto-generated
title: "" — project name
status: active | paused | completed | abandoned — current project state
type: academic | personal | fitness — project category
start_date: YYYY-MM-DD — when project began
target_end: YYYY-MM-DD | null — target completion date
hard_deadline: YYYY-MM-DD | null — immovable deadline
milestones: [] — list of milestone objects
current_phase: "" — current project phase
progress_pct: 0 — percentage complete (0-100)
linked_tasks: [] — associated tasks
linked_sources: [] — associated sources
notes: "" — additional notes
%%

<!-- Records will be added below this line -->

## Decisions

%% Schema Reference:
id: auto-generated
title: "" — decision name
date_made: YYYY-MM-DD — when decision was made
decision_type: strategic | academic | social | financial — decision category
reversibility: reversible | costly_to_reverse | irreversible — how reversible
stakes: low | medium | high — impact level
options_considered: [] — list of options evaluated
chosen_option: "" — the option selected
reasoning: "" — why this option was chosen
review_date: YYYY-MM-DD — when to review this decision
outcome: pending | validated | regretted | mixed — decision outcome
outcome_notes: "" — notes on how it played out
escalation_score: null — escalation score if applicable
%%

<!-- Records will be added below this line -->

## Sources

%% Schema Reference:
id: auto-generated
title: "" — source title
author: "" — author name(s)
year: YYYY — publication year
type: journal | book | report | website | video — source type
url_doi: "" — URL or DOI
relevance: high | medium | low — relevance to projects
key_claim: "" — main claim or finding
methodology: "" — research methodology used
limitations: "" — known limitations
citation: "" — formatted citation string
linked_project: [[Example Project]] | null — associated project
date_added: YYYY-MM-DD — when added to database
date_read: YYYY-MM-DD | null — when read/reviewed
notes: "" — additional notes
%%

<!-- Records will be added below this line -->
