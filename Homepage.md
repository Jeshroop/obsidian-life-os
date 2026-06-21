---
cssclasses:
  - homepage
  - dashboard
sticker: lucide//home
---

# Life OS

## Task Board

![[Task Board.base#Board]]

## Habits

```habittracker
{
  "path": "TaskNotes/Habits"
}
```

---

> [!multi-column]
>
>> [!project]+ Active Projects
>> - **[[Example Project]]** — sample project hub
>>   `deadline: 2026-12-31`
>
>> [!deadline]+ Due This Week
>> ![[tasks-default.base#This Week]]

---

## Stats Overview

```datacorejsx
const STAT_ORDER = ["focus", "discipline", "initiative", "recovery", "output"];
const TEAL = "rgb(20, 184, 166)";

function cap(s) { return s ? s.charAt(0).toUpperCase() + s.slice(1) : s; }
function trendGlyph(t) { return t > 0 ? "↑" : t < 0 ? "↓" : "→"; }
function trendColor(t) { return t > 0 ? "var(--color-green)" : t < 0 ? "var(--color-red)" : "var(--text-muted)"; }

function XpBar({ cur, max }) {
  const pct = max > 0 ? Math.min(100, Math.round((cur / max) * 100)) : 0;
  return (
    <div style={{ height: "6px", borderRadius: "3px", background: "var(--background-modifier-border)", overflow: "hidden", marginTop: "6px" }}>
      <div style={{ width: pct + "%", height: "100%", background: TEAL }} />
    </div>
  );
}

return function View() {
  const stats = dc.useQuery('@datablock and type = "stat"');
  const globalQ = dc.useQuery('@datablock and type = "global_progress"');
  const skills = dc.useQuery('@datablock and type = "skill"');

  const g = globalQ && globalQ.length ? globalQ[0] : null;
  const byStat = {};
  (stats ?? []).forEach(s => { byStat[s.value("stat")] = s; });
  const ordered = STAT_ORDER.map(n => byStat[n]).filter(Boolean);

  return (
    <div>
      {g && (
        <div style={{ padding: "12px 16px", marginBottom: "14px", borderRadius: "10px", background: "var(--background-secondary)", border: "1px solid var(--background-modifier-border)" }}>
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "baseline" }}>
            <strong style={{ fontSize: "1.05em" }}>Global Level {g.value("global_level")} · {g.value("tier")}</strong>
            <span style={{ color: "var(--text-muted)", fontSize: "0.85em" }}>{g.value("total_events")} events · {g.value("global_xp")} XP</span>
          </div>
          <XpBar cur={g.value("xp_current")} max={g.value("xp_to_next")} />
          <div style={{ color: "var(--text-muted)", fontSize: "0.78em", marginTop: "4px" }}>{g.value("xp_current")} / {g.value("xp_to_next")} to next level</div>
        </div>
      )}

      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(180px, 1fr))", gap: "12px" }}>
        {ordered.map(s => (
          <div key={s.value("stat")} style={{ padding: "12px 14px", borderRadius: "10px", background: "var(--background-primary)", border: "1px solid var(--background-modifier-border)", borderTop: "3px solid " + TEAL }}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
              <strong>{cap(s.value("stat"))}</strong>
              <span style={{ color: trendColor(s.value("trend_7d")), fontWeight: 600 }}>{trendGlyph(s.value("trend_7d"))}</span>
            </div>
            <div style={{ color: "var(--text-muted)", fontSize: "0.82em", marginTop: "2px" }}>Lv {s.value("level")} · {s.value("tier")}</div>
            <div style={{ fontSize: "0.82em", marginTop: "2px" }}>Effective <strong>{s.value("effective")}</strong></div>
            <XpBar cur={s.value("xp_current")} max={s.value("xp_to_next")} />
            <div style={{ color: "var(--text-muted)", fontSize: "0.72em", marginTop: "3px" }}>{s.value("xp_current")} / {s.value("xp_to_next")} XP</div>
          </div>
        ))}
      </div>

      <div style={{ marginTop: "14px" }}>
        <div style={{ color: "var(--text-muted)", fontSize: "0.78em", textTransform: "uppercase", letterSpacing: "0.04em", marginBottom: "6px" }}>Skills</div>
        {skills && skills.length ? (
          <div style={{ display: "flex", flexWrap: "wrap", gap: "8px" }}>
            {skills.map(sk => (
              <span key={sk.value("skill") ?? sk.value("name")} style={{ padding: "3px 10px", borderRadius: "12px", background: "var(--background-secondary)", border: "1px solid var(--background-modifier-border)", fontSize: "0.82em" }}>
                {cap(sk.value("skill") ?? sk.value("name"))} · Lv {sk.value("level")}{(sk.value("band") ?? sk.value("tier")) ? " · " + (sk.value("band") ?? sk.value("tier")) : ""}
              </span>
            ))}
          </div>
        ) : (
          <div style={{ color: "var(--text-muted)", fontSize: "0.85em", fontStyle: "italic" }}>No skills trained yet — they appear here once you log multi-stat work.</div>
        )}
      </div>
    </div>
  );
}
```

---

## Quick Links

> [!multi-column]
>
>> [!blank-container]
>> #### Data & Systems
>> - [[Datacore-Stats|Stats & XP]]
>> - [[Datacore-Operations|Events Log]]
>> - [[Datacore-Reference|Projects & Sources]]
>> - [[Journal-DB|Journal]]
>> - [[Media-DB|Media]]
>
>> [!blank-container]
>> #### Vault
>> - [[Task Board.base|Task Board]]
>> - [[Habits|Habit Tracker]]
>> - [[Vault|Vault Map]]
