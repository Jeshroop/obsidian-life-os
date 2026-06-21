---
date: <% tp.date.now("YYYY-MM-DD") %>
day: <% tp.date.now("dddd") %>
cssclasses:
  - dashboard
significance:
domains_interrogated: []
question_count:
extracted_lessons: []
follow_up_threads: []
escalation_triggered: false
escalation_type:
failure_flag: false
failure_tier:
synthesis_complete: false
---

# <% tp.date.now("dddd, YYYY-MM-DD") %>

> [!multi-column]
>
>> [!target]+ Schedule
>> <!-- Day Planner reads these blocks (format: - [ ] HH:MM - HH:MM Task). Edit freely. Put hard cognitive work in your peak-focus window; physical/light tasks later; wind down to protect sleep. -->
>>
>> **🎯 Keystone —** _the one block that must happen today_
>>
>> - [ ] 07:00 - 07:30 Wake · breakfast
>>
>> *peak focus — hard cognitive work*
>> - [ ] 09:00 - 10:30 Deep work
>> - [ ] 10:30 - 10:45 Break
>> - [ ] 10:45 - 12:15 Deep work — _keystone_
>> - [ ] 12:15 - 13:00 Lunch
>> - [ ] 13:00 - 15:00 Project / problem sets
>>
>> *lighter + physical*
>> - [ ] 17:00 - 17:45 Exercise
>> - [ ] 19:00 - 19:45 Dinner
>>
>> *wind-down — protect sleep onset*
>> - [ ] 21:00 - 21:30 Reflect · plan tomorrow
>
>> [!status]+ Today's Tasks
>> <!-- Live embed from Tasks board — shows tasks with status: today -->
>>
>> ![[tasks-default.base#Today]]

---

> [!capture]+ Quick Capture
> <!-- Dump tasks here during the day. Format: - [ ] task description -->
>
>

---

> [!info|float-right-medium] Stats
> <!-- Live stats from The System plugin (Engine/_Data/Datacore-Stats.md datablocks) -->
>
> ```datacorejsx
> return function View() {
>   const stats = dc.useQuery('@datablock and type = "stat"');
>   const COLS = [
>     { id: "Stat", value: s => s.value("stat") },
>     { id: "Lv", value: s => s.value("level") },
>     { id: "Eff", value: s => Math.round((s.value("effective") ?? 0) * 100) + "%" },
>     { id: "XP", value: s => s.value("xp_current") + "/" + s.value("xp_to_next") },
>   ];
>   return <dc.Table columns={COLS} rows={stats} />;
> }
> ```

## Journal

<!-- Documentary Historian synthesis goes here after evening interrogation -->

**Significance:**

### Extracted Lessons

1.

### Critical Questions for Tomorrow

-

---

> [!multi-column]
>
>> [!review]+ SR Review
>> <!-- Populated by nightly automation -->
>>
>> - **Due today:** 0 cards
>
>> [!target]+ Tomorrow
>> <!-- Populated during nightly automation -->
>>
>> ### Upcoming Deadlines (7 days)
>>
>> <!-- v2: Scenarios — deadline/quest query (The System) -->
