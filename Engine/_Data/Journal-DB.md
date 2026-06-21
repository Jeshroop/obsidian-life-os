---
type: database
contains: [JournalEntry]
last_updated: 2026-05-28
cssclasses:
  - wide-page
  - dashboard
---

# Journal-DB

## Journal Entries

%% Schema Reference:
id: auto-generated
date: YYYY-MM-DD — journal entry date
significance: 1-10 — how significant the entry is
domains_interrogated: [] — domains explored in the entry
question_count: int — number of questions raised
extracted_lessons: [] — lessons learned
follow_up_threads: [] — threads to follow up on
escalation_triggered: true | false — whether escalation was triggered
escalation_type: null | "Tier 3 Failure" | "High-Impact Win" | "Major Decision" | "Pattern Milestone" — type of escalation
failure_flag: true | false — whether a failure was logged
failure_tier: null | 1 | 2 | 3 — failure severity tier
synthesis_complete: true | false — whether synthesis has been done
%%

<!-- Records will be added below this line -->

