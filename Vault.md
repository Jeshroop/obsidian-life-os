---
color: ""
---

# Vault

Top-level map of this Life OS vault. See [[Homepage]] for the live dashboard and `README.md` for setup.

## Zones

- **Codex/** — Atlas: atomic permanent knowledge notes (your Zettelkasten).
- **Library/** — Sources: reference shelf by subject (PDFs, literature notes, question banks); browse via `Library.base`.
- **Flashcards/** — Spaced-repetition decks by subject; tag cards `#flashcards/<subject>/<topic>`.
- [[Ops]] — Efforts: active projects with deadlines (see [[Example Project]]).
- [[Fleeting]] — Raw capture inbox; promoted to Codex when ready.
- [[Excalidraw]] — Drawings + diagrams.
- [[Relics]] — Archive: completed, scrapped, or superseded work.
- [[TaskNotes]] — Task + habit management (TaskNotes + Bases views).
- [[Engine]] — Plumbing: Datacore data, templates, vault config.

*Organization is the native file explorer + Bases query views + frontmatter schema.*

## Daily flow

```
Capture → Fleeting/  ──promote──>  Codex/   ←─ linked by ──  Ops/<project>
                                                                    │
                                                          completion/scrap
                                                                    ↓
                                                                Relics/
```

Stats and XP ("The System") update in-process from your TaskNotes completions — see [[Datacore-Stats]].
