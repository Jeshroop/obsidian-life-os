---
created: 2026-03-23
tags:
  - topic
  - obsidian
  - vault-management
  - tools
  - automation
status: active
---

# Obsidian Vault Maintenance

Comprehensive system for vault hygiene — orphan detection, link repair, formatting enforcement, attachment pruning, graph analysis, frontmatter auditing, and automated maintenance workflows.

---

## 1. Claude Code Slash Commands (Already Wired)

Zero-install. Run these right now from the terminal:

### Structural Integrity

| Command | What it does | Writes? |
|---------|-------------|---------|
| `/check-links` | Scan all `[[wiki-links]]`, verify targets exist | No (read-only) |
| `/obsidian-links` | Format + validate wiki-links, verify targets | No |
| `/obsidian-markdown-structure` | Validate heading hierarchy (H1→H2→H3), frontmatter position | No |
| `/obsidian-yaml-frontmatter` | Audit YAML properties — find inconsistent types, missing fields | No |

### Cleanup & Organization

| Command | What it does | Writes? |
|---------|-------------|---------|
| `/note-organizer` | Subagent: fix broken links, consolidate duplicates, suggest connections | Yes |
| `/obsidian-vault-ops` | Manage wiki-links, process markdown + YAML frontmatter | Yes |
| `/obsidian-cli` | Direct vault ops — count notes, find orphans, manage tasks, rename files | Yes |
| `/simplify` | Review changed code for reuse, quality, efficiency — auto-fix | Yes |
| `/search` | Grep-based vault search grouped by directory | No |

### Key Workflow: Full Vault Audit

```
/check-links                          # 1. Find broken links
/obsidian-markdown-structure          # 2. Validate structure
/obsidian-yaml-frontmatter            # 3. Audit frontmatter
/note-organizer                       # 4. Fix issues + suggest connections
```

---

## 2. Official Obsidian CLI (v1.12.4+, Feb 2026)

Built into Obsidian — no install needed. Enable: `Settings → General → Command line interface → Register CLI`.

**Critical detail:** CLI is a remote control for a *running* Obsidian app. Operations go through Obsidian's runtime, so `move` auto-updates wikilinks, `create` applies templates, `properties:set` writes valid YAML.

### Maintenance-Relevant Commands

| Command | Purpose |
|---------|---------|
| `obsidian orphans` | List notes with zero inlinks and zero outlinks |
| `obsidian unresolved` | List broken links (targets that don't exist) |
| `obsidian move <from> <to>` | Move file — auto-updates all wikilinks vault-wide |
| `obsidian properties:set <file> <key> <value>` | Set frontmatter property |
| `obsidian properties:get <file>` | Read frontmatter |
| `obsidian create <path>` | Create note (applies templates) |
| `obsidian trash <path>` | Move to trash |
| `obsidian search <query>` | Full-text vault search |

### Vault Health Script (Cron-Ready)

```bash
#!/bin/bash
# Weekly vault health report — run via cron: 0 9 * * 1
VAULT="$HOME/Vaults/obsidian-vault"
echo "=== Vault Health Report $(date +%Y-%m-%d) ==="
echo "--- Orphan Notes ---"
obsidian orphans --vault "$VAULT"
echo "--- Unresolved Links ---"
obsidian unresolved --vault "$VAULT"
echo "--- File Count ---"
find "$VAULT" -name "*.md" ! -path "*/.trash/*" | wc -l
```

---

## 3. Community Plugins — Tiered by Function

### A. All-in-One Maintenance

| Plugin | Capabilities | Key Settings |
|--------|-------------|-------------|
| **[Janitor](https://github.com/Canna71/obsidian-janitor)** | Orphan files, empty files, large files, expired notes | Run at startup (optional), exclude by extension/path, expiration via frontmatter `expires:` field, size limit threshold, Obsidian/OS/permanent delete |
| **[File Cleaner Redux](https://github.com/husjon/obsidian-file-cleaner-redux)** | Empty markdown + unused attachments | Frontmatter-aware (ignores listed properties), include/exclude folders, include/exclude extensions, codeblock link scanning, preview before delete |
| **[Vault Cleaner](https://github.com/obsidianmd/obsidian-releases/pull/10123)** | New (Feb 2026) — dedicated cleanup utility | Still maturing |

### B. Orphan & Link Detection

| Plugin | Specialty |
|--------|----------|
| **[Find Orphaned Files](https://github.com/Vinzent03/find-unlinked-files)** | Generates `Find orphaned files plugin output.md` with unlinked files list; also finds broken links |
| **[Broken Links](https://github.com/ipshing/obsidian-broken-links)** | Dedicated sidebar view — broken files, headings, blocks. Three views: folder, file, link |
| **[Broken Links Cleaner](https://github.com/sarwarkaiser/obsidian-broken-links-cleaner)** | Auto-scan + triple-check system + bulk removal of broken wikilinks from entire vault |
| **[Persistent Links](https://github.com/ivan-lednev/obsidian-persistent-links)** | Links survive renames. `Repair links in file` command |

### C. Attachment Management

| Plugin | Approach |
|--------|---------|
| **[Nuke Orphans](https://github.com/sandorex/nuke-orphans-plugin)** | 3 commands: trash orphaned attachments, trash all orphaned files, trash orphaned in folder. Always confirms |
| **[Clean Unused Attachments](https://github.com/sense5/clean-unused-attachments)** | Reverse-indexing algorithm — scans all markdown to build reference map, finds unreferenced files |
| **[Clear Unused Images](https://github.com/ozntel/oz-clear-unused-images-obsidian)** | Image-specific cleanup. Options: Obsidian trash, OS trash, permanent delete |
| **[Content-Addressed Attachments](https://www.obsidianstats.com/plugins/content-addressed-attachments)** | Stores files by content hash — duplicate attachments collapse to single copy. Prevents duplication at source |
| **[Consistent Attachments and Links](https://github.com/dy-sh/obsidian-consistent-attachments-and-links)** | Move notes with attachments, enforce strict markdown format, `Check Vault Consistency` + `Reorganize Vault` commands |

### D. Formatting & Standardization

| Plugin | Scope |
|--------|-------|
| **[Linter](https://github.com/platers/obsidian-linter)** | 70+ rules across YAML, headings, spacing, content. Batch: `Lint all files`. Auto-lint on save. Specific rules: remove trailing spaces, enforce heading capitalization, sort frontmatter keys, format tags, consistent list markers, blank line enforcement |
| **[YAML Toolkit](https://forum.obsidian.md/t/new-plugin-yaml-toolkit-for-obsidian-batch-manipulate-front-matter-with-conditional-rules/109674)** | Batch frontmatter manipulation with conditional rules (if tag=X, add property Y) |
| **[Update Relative Links](https://www.obsidianstats.com/plugins/update-relative-links)** | Batch-fix relative paths after file moves — both auto (on move) and manual (whole vault) |

### E. Duplicate Detection

| Plugin | Method |
|--------|--------|
| **[Duplicate Note Finder](https://github.com/iwwx/obsidian-duplicate-finder)** | Exact title match, exact content match, content similarity score. Side-by-side comparison view |
| **[Duplicate Detector](https://www.obsidianstats.com/plugins/duplicate-detector)** | Highlights duplicate lines within a single note |
| **[Alias Management](https://www.obsidianstats.com/plugins/alias-management)** | Find notes with similar aliases/filenames — catches near-duplicates |

---

## 4. Python Tooling (`obsidiantools`)

`pip install obsidiantools` — built on [[Pandas]] + [[NetworkX]].

### Key Capabilities

```python
import obsidiantools as otools

vault = otools.Vault("/path/to/your/vault").connect()

# Orphan detection
vault.isolated_notes          # Notes with 0 inlinks AND 0 outlinks
vault.isolated_media_files    # Unreferenced images/PDFs
vault.isolated_canvas_files   # Unreferenced .canvas files

# Link analysis
vault.backlinks_index         # All backlinks in vault
vault.get_backlinks("note")   # Backlinks for specific note
vault.nonexistent_notes       # Wikilinks pointing to nothing

# Metadata
vault.get_tags("note")        # Tags for a note
vault.tags_index              # All tags across vault

# Graph export — pipe to NetworkX for PageRank, centrality, etc.
G = vault.graph               # NetworkX DiGraph
```

### Advanced: Graph Health Metrics

```python
import networkx as nx

G = vault.graph
pagerank = nx.pagerank(G)
orphans = [n for n, d in G.degree() if d == 0]
hubs = sorted(pagerank, key=pagerank.get, reverse=True)[:10]
isolated_clusters = list(nx.weakly_connected_components(G))

print(f"Orphans: {len(orphans)}")
print(f"Top 10 hubs: {hubs}")
print(f"Disconnected clusters: {len(isolated_clusters)}")
```

---

## 5. Obsidian CLI Ops (Third-Party)

`pip install obsidian-cli-ops` — standalone graph analysis tool, no running Obsidian needed.

| Command | What it does |
|---------|-------------|
| `obsidian-cli-ops graph-metrics` | PageRank, degree centrality, clustering coefficients |
| `obsidian-cli-ops graph-metrics --verbose` | + top hubs, orphans, broken links |
| `obsidian-cli-ops orphans` | Isolated notes with zero connections |
| `obsidian-cli-ops broken-links` | Wikilinks pointing to nonexistent files |
| `obsidian-cli-ops ego-graph <note>` | ASCII visualization of a note's neighborhood |

Metrics: PageRank, degree centrality (in/out/total), eigenvector centrality, clustering coefficient, density, degree distribution.

---

## 6. Automation Patterns

### A. Obsidian Cron Plugin

Schedule commands inside Obsidian: `Linter: Lint all files` every Sunday, `File Cleaner Redux: Clean files` monthly. Supports sync-awareness (waits for Obsidian Sync to complete before running).

### B. System Cron + Official CLI

```cron
# Weekly orphan report — Monday 9 AM
0 9 * * 1 /usr/bin/obsidian orphans --vault ~/Vaults/obsidian-vault >> ~/Desktop/vault-health.log

# Nightly unresolved link check
0 2 * * * /usr/bin/obsidian unresolved --vault ~/Vaults/obsidian-vault >> ~/Desktop/vault-health.log
```

### C. Claude Code `/schedule` (Remote Agent)

Use `/schedule` to create a recurring Claude Code agent that:
- Runs `/check-links` weekly
- Generates a health report note
- Auto-fixes trivial issues (missing frontmatter, broken formatting)

### D. Extend `nightly.py`

Your existing `Engine/Scripts/nightly.py` already does task counting + git commit. Add:
- `obsidiantools` orphan scan → log to daily note
- Broken link count → track in [[Datacore-Stats]]
- Attachment size audit → flag files > 10MB

---

## 7. Brainstorm: Claude Code-Native Workflows

Things plugins **can't** do that Claude Code **can**:

### Intelligent Orphan Triage
- `/note-organizer` doesn't just *find* orphans — it reads content, suggests where to link them, or recommends archival. Plugins list orphans; Claude *reasons* about them.

### Semantic Duplicate Detection
- Plugins match by title/content hash. Claude can identify notes that cover the same concept with different wording (e.g., "HTTP Status Codes" vs "REST Response Codes").

### Frontmatter Schema Enforcement
- `/obsidian-yaml-frontmatter` can audit against your [[Datacore-Operations|Datacore schemas]] — flag notes where `status` isn't one of `backlog|today|in_progress|done`, or where `deadline_type` is missing.

### Cross-Reference Density Analysis
- Claude can identify notes that *should* link to each other based on content overlap but don't — proactive link suggestion, not just broken link repair.

### Attachment Provenance Tracking
- For each orphaned image, Claude can search note history (git blame) to find which note originally referenced it and why the link broke.

### Smart Archive Decisions
- Read old notes → check last-modified date, link count, relevance to active projects → recommend archive/keep/merge.

---

## 8. Recommended Maintenance Protocol

### Weekly (5 min)

1. `/check-links` → fix or remove broken links
2. Review `obsidian orphans` output → link or archive

### Monthly (15 min)

1. `Linter: Lint all files` → enforce formatting
2. File Cleaner Redux → prune unused attachments
3. `/obsidian-yaml-frontmatter` → audit frontmatter consistency
4. `/note-organizer` → consolidate duplicates, suggest new connections

### Quarterly (30 min)

1. `obsidiantools` graph analysis → identify disconnected clusters
2. Duplicate Note Finder → merge near-duplicates
3. Attachment size audit → compress or offload large files
4. Review Relics/ → permanently delete or restore

---

## Related

- [[Obsidian CSS Snippets]] — visual customization layer
- [[Datacore]] — SSOT database, schema enforcement target
- [[Docker]] — containerized vault tooling
- [[Templates|Templater Operations]] — template consistency ensures clean notes at creation
- [[ZFS]] — snapshot-based vault backup (if on [[TrueNAS Scale]])
- [[Homelab Architecture]] — hosting vault sync infrastructure

---

## Sources & References

### Plugins
- [Janitor](https://github.com/Canna71/obsidian-janitor)
- [File Cleaner Redux](https://github.com/husjon/obsidian-file-cleaner-redux)
- [Find Orphaned Files](https://github.com/Vinzent03/find-unlinked-files)
- [Linter](https://github.com/platers/obsidian-linter) — [Rules Reference](https://platers.github.io/obsidian-linter/settings/yaml-rules/)
- [Broken Links](https://github.com/ipshing/obsidian-broken-links)
- [Broken Links Cleaner](https://github.com/sarwarkaiser/obsidian-broken-links-cleaner)
- [Nuke Orphans](https://github.com/sandorex/nuke-orphans-plugin)
- [Clean Unused Attachments](https://github.com/sense5/clean-unused-attachments)
- [Content-Addressed Attachments](https://www.obsidianstats.com/plugins/content-addressed-attachments)
- [Consistent Attachments and Links](https://github.com/dy-sh/obsidian-consistent-attachments-and-links)
- [Duplicate Note Finder](https://github.com/iwwx/obsidian-duplicate-finder)
- [YAML Toolkit](https://forum.obsidian.md/t/new-plugin-yaml-toolkit-for-obsidian-batch-manipulate-front-matter-with-conditional-rules/109674)
- [Obsidian Cron](https://github.com/cdloh/obsidian-cron)
- [Vault Cleaner](https://github.com/obsidianmd/obsidian-releases/pull/10123)

### CLI & Tooling
- [Obsidian CLI Docs](https://help.obsidian.md/cli)
- [Obsidian CLI Complete Guide (Frank Anaya)](https://frankanaya.com/obsidian-cli/)
- [Obsidian CLI Ops](https://data-wise.github.io/obsidian-cli-ops/)
- [obsidiantools (PyPI)](https://pypi.org/project/obsidiantools/) — [GitHub](https://github.com/mfarragher/obsidiantools)

### Community
- [Vault Maintenance Forum Thread](https://forum.obsidian.md/t/vault-maintenance/58695)
- [Best Obsidian Plugins 2026](https://www.dsebastien.net/the-must-have-obsidian-plugins-for-2026/)
- [9 Vault Management Plugins](https://danielprindii.com/blog/9-obsidian-plugins-for-your-vault-management)
- [Clean Obsidian Vault Guide](https://www.ganesshkumar.com/articles/2026-02-04-clean-obsidian-vault/)
- [Agentic Note-Taking with Claude Code](https://www.stefanimhoff.de/agentic-note-taking-obsidian-claude-code/)
- [Claude Code Inside Obsidian](https://dev.to/numbpill3d/claude-code-inside-obsidian-the-setup-that-10xd-my-thinking-20e8)
