---
created: 2026-03-25
tags:
  - topic
  - obsidian
  - automation
  - pkm
  - tagging
status: active
---

# Obsidian Auto-Tagging

Five-layer system for automatic tag assignment, enforcement, and maintenance in Obsidian. Sourced from actual GitHub READMEs, changelogs, and Linter docs — not search summaries.

---

## Current Vault State

| Location | Tag Status | Format |
|----------|-----------|--------|
| `Codex/` | All tagged | Mixed — some `[inline]`, some `- multiline` |
| `Ops/` | Tagged, sparse | `project`, `NEA`, `computer-science` |
| `Engine/_Data/` | No `tags:` field | Uses `type:` and `contains:` by design |
| `Engine/Templates/` | Template variables | Templater syntax, not real tags |
| `Relics/` | Varies | Legacy files, inconsistent |

**Linter**: Installed, all 7 tag YAML rules **disabled**, `lintOnSave: false`
**Templater**: Folder templates **disabled** — no auto-frontmatter on creation

---

## Layer 1 — Format Enforcement: Linter (Installed)

Doesn't generate tags. Normalises whatever exists. Runs on save.

Source: [Linter YAML Rules](https://platers.github.io/obsidian-linter/settings/yaml-rules/)

### Rules to Enable

#### `format-yaml-array`
Forces all YAML arrays to one format. Your Codex notes use mixed styles — this fixes it on every save.

| Option | Type | Default | Set To |
|--------|------|---------|--------|
| `Format YAML tags section` | bool | `true` | `true` |
| `Format YAML aliases section` | bool | `true` | `true` |
| `Default YAML array section style` | enum | `single-line` | keep |
| `Force key values to be multi-line arrays` | string | empty | `tags` |

Set `force-multi-line-array-style: "tags"` → tags always render as:
```yaml
tags:
  - homelab
  - storage
```
Never as `tags: [homelab, storage]`.

**Warning**: "Nesting YAML arrays may result in unexpected results." Multi-line arrays auto-remove empty values.

#### `format-tags-in-yaml`
Strips `#` from YAML tag values. No config options.

Before: `tags: [#one, #two, #nested/four]`
After: `tags: [one, two, nested/four]`

#### `move-tags-to-yaml`
Collects inline `#tags` from note body → moves to frontmatter.

| Option | Type | Default | Set To |
|--------|------|---------|--------|
| `Body tag operation` | enum | `Nothing` | `Remove whole tag` |
| `Tags to ignore` | string | empty | blank |

With `Remove whole tag`: body `#test` gets moved to frontmatter AND deleted from body text. `Nothing` leaves the body copy intact.

#### `dedupe-yaml-array-values`
Removes duplicate tags. Case-sensitive — `computer` and `Computer` both kept.

| Option | Type | Default | Set To |
|--------|------|---------|--------|
| `Dedupe YAML tags section` | bool | `true` | `true` |
| `YAML Keys to Ignore` | string | empty | blank |

#### `insert-yaml-attributes`
Auto-inserts YAML fields if missing from frontmatter.

| Option | Type | Default | Set To |
|--------|------|---------|--------|
| `Text to insert` | string | `aliases:\ntags:` | `tags:\n` |

Every note without a `tags:` field gets one on save. Won't overwrite existing values.

#### `sort-yaml-array-values`
Alphabetical sort of tag arrays.

| Option | Type | Default | Set To |
|--------|------|---------|--------|
| `Sort YAML tags section` | bool | `true` | `true` |
| `Sort Order` | enum | `Ascending Alphabetical` | keep |

### Rules to Skip

| Rule | Why |
|------|-----|
| `yaml-key-sort` | Reorders ALL frontmatter keys — breaks `_Data/` schemas that depend on key order |
| `yaml-timestamp` | Adds `date created`/`date modified` — conflicts with your `date:` field |
| `remove-yaml-keys` | Nuclear — permanently strips specified keys on save |

### Global Settings to Change

| Setting | Current | Set To | Why |
|---------|---------|--------|-----|
| `lintOnSave` | `false` | `true` | Passive enforcement on every save |
| `foldersToIgnore` | `[]` | `["Engine/_Data", "Engine/Templates"]` | Protect database schemas + template variables |
| `commonStyles.tagArrayStyle` | `"single-line"` | `"multi-line"` | Match your dominant Codex format |

### What This Fixes
- ✅ `[inline]` vs `- multiline` inconsistency → unified on save
- ✅ Stray `#tags` in body text → migrated to frontmatter
- ✅ Notes missing `tags:` field → field auto-inserted
- ✅ Duplicate tags → removed
- ✅ Unsorted tags → alphabetised

### What This Doesn't Fix
- ❌ No tag *generation* — only formats what exists
- ❌ Won't add meaningful tags to untagged notes
- ❌ Won't enforce a taxonomy — any string is valid

---

## Layer 2 — Rule-Based: Folder → Tag

Deterministic. No AI, no API cost, no hallucination. Maps CORE folder structure to base tags.

### AutoTags (thisisozy) — Move-Aware

Source: [GitHub README](https://github.com/thisisozy/obsidian-auto-tags)

**Mechanism**: Right-click folder → "Automatic tags" → assign comma-separated tags. All notes in that folder get those tags written to YAML frontmatter.

**Key behaviours**:
- **Creation**: New notes inherit folder's tags automatically
- **File move**: Moving a note between folders **removes old folder's tags and adds new folder's tags**
- **Folder rename/delete**: Updates internal database automatically
- **Frontmatter creation**: Creates `---` block if missing
- **Parent inheritance**: Toggle to inherit parent folder tags (e.g., `Engine/` tag cascades to `Engine/_Data/`)
- **Recursive toggle**: Apply to all existing nested files, or only new ones

**Config per folder (right-click menu)**:
- Tags (comma-separated)
- Recursive (bool)
- Auto-removal on move (bool)

**Utilities**:
- `Refresh all automatic tags` — rewrites ALL file tags in folder. **⚠️ Destructive: overwrites manual tag edits.**
- `Reset folder-tag database` — clears all mappings

**CORE mapping**:

| Folder | Tags | Recursive |
|--------|------|-----------|
| `Codex/` | `topic` | yes |
| `Ops/` | `project` | yes |
| `Relics/` | `archived` | yes |
| `Engine/_Data/` | `database` | no |
| `Engine/Templates/` | `template` | no |

**Limitations**:
- ❌ Not in community plugin registry — manual install from GitHub releases
- ❌ Tag removal on move can strip manually-added tags if they match folder tags
- ❌ No glob patterns — strictly folder-level
- ❌ No creation date filter — refresh rewrites everything

### Automatic Tags (Jamalam360) — Creation-Only

Source: [GitHub README](https://github.com/Jamalam360/obsidian-automatic-tags)

**Mechanism**: Settings panel with glob-pattern → tag mappings. Fires **only on note creation**.

**Config format** (simplified glob):
```
*: all              ← every new .md file gets 'all' tag
Codex/: topic       ← notes created in Codex/ get 'topic'
Ops/: project       ← notes created in Ops/ get 'project'
Relics/: archived
Engine/_Data/: database
```

**Key behaviours**:
- Glob matching against file path at creation time
- Writes to frontmatter, creates if missing
- One setting field — no per-folder UI

**Limitations**:
- ❌ Creation-only — moving files does NOT update tags
- ❌ No tag removal — only adds
- ❌ No recursive refresh
- ❌ Last release: v1.1.1 (April 2024) — low maintenance
- ✅ In community plugin registry — one-click install

### Templater (Installed) — DIY

**Mechanism**: Enable folder templates → map `Codex/` to a template with hardcoded `tags:` in frontmatter. Can use `tp.file.folder()` for dynamic tags.

```yaml
---
tags:
  - <% tp.file.folder() === "Codex" ? "topic" : "project" %>
---
```

**Requirements**: Enable `Trigger Templater on new file creation` + `Enable folder templates` in settings.

**Limitations**:
- ❌ Only fires on Obsidian UI creation (not file move, not external creation)
- ❌ Template syntax errors silently fail
- ❌ Need separate templates per folder or complex conditionals
- ✅ Already installed — zero new plugins

### Comparison

| Feature | AutoTags | Automatic Tags | Templater |
|---------|----------|---------------|-----------|
| Tags on creation | ✅ | ✅ | ✅ |
| Updates on file move | ✅ | ❌ | ❌ |
| Removes old folder tags | ✅ | ❌ | ❌ |
| Community plugin | ❌ (manual) | ✅ | ✅ (installed) |
| Glob patterns | ❌ | ✅ | ❌ |
| Parent inheritance | ✅ | ❌ | DIY |
| Batch refresh existing | ✅ (destructive) | ❌ | ❌ |
| Config UI | Right-click menu | Settings text field | Template files |
| Last updated | 2025 | Apr 2024 | Active |

---

## Layer 3 — AI-Based: Content → Tags

Analyses note content via LLM. Generates semantic tags. Requires API key or local Ollama.

### AI Tagger Universe (niehu2018) — Most Feature-Complete

Source: [GitHub README](https://github.com/niehu2018/obsidian-ai-tagger-universe) · [Full Changelog](https://github.com/niehu2018/obsidian-ai-tagger-universe/releases)

**Tagging modes**:

| Mode | Behaviour |
|------|-----------|
| Generate New | Creates entirely new tags from content |
| Predefined Tags | Matches ONLY against existing vault tags |
| Hybrid | Combines generation + matching (recommended) |
| Custom | Uses a custom tag list from a file you define |

**Tag format options**: kebab-case, camelCase, PascalCase, snake_case, Original (as of v1.0.16)

**Hierarchical tags**: `science/biology/genetics` — depth 1-3 levels, configurable, disabled by default (added v1.0.15)

**Provider support**:

| Category | Providers |
|----------|-----------|
| Local | Ollama (`localhost:11434`), LM Studio, LocalAI, any OpenAI-compatible endpoint |
| Cloud | OpenAI, Claude, Gemini, Groq, Grok, Mistral, DeepSeek, Cohere, GLM (Zhipu AI), MiMo (Xiaomi), Minimax, SiliconFlow, Aliyun, Bedrock, Vertex AI, OpenRouter |

**Commands**:
- `Generate tags` — current note
- `Generate from selection` — highlighted text only
- `Tag folder` — batch tag entire folder
- `Tag vault` — batch tag everything
- `Clear tags` — strip tags (preserves other frontmatter)
- `Collect all vault tags` — build tag index
- `Export tags` — CSV or JSON export (v1.0.16)
- `Flatten hierarchical tags` — convert nested to flat (v1.0.15)
- `Bulk Tag Rename` — rename across vault (v1.0.16)

**Configuration**:

| Setting | Type | Notes |
|---------|------|-------|
| Service type | enum | Local vs Cloud |
| AI provider | enum | See table above |
| Endpoint URL | string | Custom endpoint support |
| API key | string | Per-provider |
| Model name | string | Dynamic loading for Ollama |
| Temperature | float | Empty = provider default, 0 = deterministic |
| Tag limit | int | 0-10 per note |
| Tag language | enum | EN, CN, JP, DE, FR, ES, RU + more |
| Tag format | enum | kebab-case, camelCase, etc. |
| Nested tags | bool + depth | 1-3 levels |
| Excluded paths | string | Skip during batch |
| Replace vs append | bool | Overwrite or merge existing tags |
| Request timeout | int | 15s–300s, default 60s (v1.0.17) |
| Preserve existing tags | bool | Merge AI tags with existing (v1.0.17) |
| Debug mode | bool | Enhanced logging |

**Tag network visualization**: Interactive graph showing tag relationships. Configurable repulsion/distance. Node size = frequency. Click to view containing docs.

**Tag Analytics Dashboard** (v1.0.16): Usage statistics, orphaned tag detection, smart deduplication.

**Known issues from changelog**:
- Earlier versions: malformed tag output (`tag:matchedExistingTags-foo`) — fixed v1.0.14+
- Missing ribbon icons — fixed v1.0.15
- LM Studio HTTP 502/503 — improved error hints v1.0.17
- CORS with Claude API — fixed v1.0.16
- Memory leaks — patched v1.0.16
- ReDoS vulnerability — patched v1.0.16

**What's missing**:
- ❌ No auto-tag on save — must trigger manually or via batch
- ❌ Batch on large folders can hit cloud rate limits
- ❌ No file-move awareness — doesn't update on folder change
- ❌ Forum reports of setup difficulty with local models

### LLM Tagger (djayatillake) — Auto-Tag on Save

Source: [GitHub README](https://github.com/djayatillake/obsidian-llm-tagger) · v1.1.2 (April 2025)

**Mechanism**: Ollama-only. Tags on create/modify (auto-mode) or manually. Generates tags + optional brief summary.

**Key features**:
- **Auto-tag on modify**: Fires when you save a note — the only plugin with true passive tagging
- **Auto-tag on file close**: Tags when you close a note after editing
- **Editing detection**: Skips files currently being edited — tags on close instead
- **Unchanged file detection**: Won't re-tag if content hasn't changed
- **Tag whitelist**: Define allowed tags — LLM constrained to your list
- **Summary generation**: Writes 1-2 sentence summary alongside tags
- **Exclusion patterns**: `daily.md`, `templates/`, `*.excalidraw`, `meeting-notes/*`
- **Custom Ollama URL**: Connect to remote instances
- **Batch**: "Start Tagging" button for vault-wide, "Untag all" to strip

**Settings**:

| Setting | Type | Notes |
|---------|------|-------|
| Ollama URL | string | Default `http://localhost:11434` |
| Model | dropdown | Any installed Ollama model (llama2, mistral, etc.) |
| Default tags | string | Comma-separated whitelist |
| Auto-tag toggle | bool | Enable/disable passive tagging |
| Exclusion patterns | string | Glob patterns for skip |

**UI**: Robot icon in sidebar → model selection → tag input → "Start Tagging" / "Tag current document" / "Untag current document"

**Advantages over AI Tagger Universe**:
- ✅ True auto-tag on save (no manual trigger)
- ✅ Zero API cost — Ollama is free
- ✅ Simpler config — fewer modes, less complexity
- ✅ Unchanged file detection — efficient

**Disadvantages**:
- ❌ Ollama-only — no cloud fallback
- ❌ Tag quality depends entirely on local model (small models = generic tags)
- ❌ No vault tag awareness — uses whitelist, not tag index
- ❌ No hierarchical tags
- ❌ No tag format control (no kebab-case enforcement)
- ❌ Summary feature can clutter notes if unwanted
- ❌ No tag analytics or visualization

### AI Tagger (lucagrippa) — Multi-Provider Middle Ground

Source: [GitHub README](https://github.com/lucagrippa/obsidian-ai-tagger)

**Mechanism**: One-click tagging. Analyses note content + your vault's tag history. Returns up to 5 existing + 3 new tags.

**Supported models**:

| Provider | Models | Token Limit |
|----------|--------|-------------|
| OpenAI | GPT-4o mini, GPT-4o | 128K |
| Mistral | Small, Large, Nemo | 32K-128K |
| Anthropic | Claude 3.5 Haiku/Sonnet, Opus | 200K |
| Google | Gemini 1.5 Flash/Flash-8B/Pro | 1M |
| Groq | Llama 3 8B/70B, Llama 3.1 8B/70B | 8K-128K |
| Ollama | Llama 3.2, Mistral Nemo, Qwen 2.5 | 128K |

**Features**:
- One-click (wand icon) for current note
- Selection-based (highlight → command palette → "Generate tags")
- Batch tagging (right-click files/folders)
- Custom API endpoints (for Ollama: `http://localhost:11434`)
- Lowercase tag forcing
- Context awareness — considers existing vault tags to avoid duplicates

**Tag generation limits**: Fixed — 5 existing tags + 3 new tags per note. Not configurable.

**Limitations**:
- ❌ Fixed 5+3 limit — can't adjust
- ❌ No hierarchical tags
- ❌ No tag format control
- ❌ No auto-tag on save
- ❌ No tag analytics
- ❌ Last major update ~1 year ago

### Auto Tag (CtrlAltFocus) — OpenAI-Only with Preview

Source: [GitHub README](https://github.com/CtrlAltFocus/obsidian-plugin-auto-tag)

**Mechanism**: Sends note to OpenAI, gets tags, preview before insertion.

**Unique features**:
- **Preview before insertion**: See suggested tags and accept/reject each one individually
- **Demo mode**: Enabled by default — try without API key
- **Predictable vs creative toggle**: Control randomness of suggestions
- **Cost estimation popup**: Shows estimated API cost before running
- **Language detection**: Returns tags in the note's detected language

**Tag formats**: kebab-case, snake_case, camelCase, PascalCase, and more

**Cost**: GPT-3.5 is "very cheap" — start with $1-2/month limit

**Limitations**:
- ❌ OpenAI-only (no Claude, no Ollama, no local models)
- ❌ No batch operations (as of v0.3.0)
- ❌ No vault tag awareness — generates in isolation
- ❌ Beta status — "If you find bugs..."
- ❌ No auto-tag on save

### AI Tagger Comparison

| Feature | AI Tagger Universe | LLM Tagger | AI Tagger | Auto Tag |
|---------|-------------------|------------|-----------|----------|
| Local model (Ollama) | ✅ | ✅ (only) | ✅ | ❌ |
| Cloud providers | 16+ | ❌ | 6 | OpenAI only |
| Auto-tag on save | ❌ | ✅ | ❌ | ❌ |
| Auto-tag on file close | ❌ | ✅ | ❌ | ❌ |
| Batch tagging | ✅ (folder/vault) | ✅ (vault) | ✅ (files/folders) | ❌ |
| Vault tag awareness | ✅ (full index) | Whitelist only | ✅ (history) | ❌ |
| Hierarchical tags | ✅ (1-3 levels) | ❌ | ❌ | ❌ |
| Tag format control | 5 formats | ❌ | Lowercase only | 5+ formats |
| Preview before insert | ❌ | ❌ | ❌ | ✅ |
| Tag analytics | ✅ (dashboard, graph) | ❌ | ❌ | ❌ |
| Tag import/export | ✅ (CSV/JSON) | ❌ | ❌ | ❌ |
| Bulk rename | ✅ | ❌ | ❌ | ❌ |
| Summary generation | ❌ | ✅ | ❌ | ❌ |
| Cost estimation | ❌ | Free (Ollama) | ❌ | ✅ |
| Community plugin | ✅ | ✅ | ✅ | ✅ |
| Last release | Mar 2026 | Apr 2025 | ~2024 | ~2024 |
| Maintenance | **Active** | Active | Low | Low |

---

## Layer 4 — CLI & Agent: Programmatic Tagging

### tag-manager (thrawn01) — Go CLI + MCP Server

Source: [GitHub README](https://github.com/thrawn01/tag-manager)

**Full command reference**:

| Command | Purpose | Key Flags |
|---------|---------|-----------|
| `list` | Show all tags with usage counts | `--min-count`, `--pattern`, `--json` |
| `find` | Find files containing specific tags | `--tags`, `--max-results`, `--json` |
| `replace` | Rename/replace tags across vault | `--old`, `--new`, `--replacements`, `--dry-run` |
| `untagged` | Find files without any tags | `--json` |
| `validate` | Check tag syntax, get suggestions | `--tags`, `--json` |
| `file-tags` | Show tags for specific files | `--files`, `--json` |
| `info` | Detailed tag info (files, counts) | `--tags`, `--max-files-per-tag` |

**Smart tag filtering** (automatic false positive removal):
- Hex colors: `#ff0000` → excluded
- GitHub issues: `#123` → excluded
- URL fragments: `#section` → excluded
- High digit ratio: `#abc123456789` (>50% digits) → excluded
- Short tags: `#go`, `#js` (<3 chars) → excluded (configurable)
- Noise keywords: `#bibr123`, `#ftn1` → excluded

**Batch replace** (multiple at once):
```bash
tag-manager replace --replacements="js:javascript,py:python,ts:typescript" --root=/vault --dry-run
```

**MCP integration**:
```bash
claude mcp add -s project tag-manager -- tag-manager -mcp
```

**Config** (YAML):
```yaml
exclude_dirs: [".git", ".obsidian", "Relics"]
exclude_patterns: ["*.excalidraw.md", "*.canvas"]
min_tag_length: 3
max_digit_ratio: 0.5
```

**Limitations**:
- ❌ Requires Go install or binary download
- ❌ Tag management only — no AI generation
- ❌ Not an Obsidian plugin — CLI tool
- ✅ Powerful for bulk cleanup and auditing

### Claude Code `/tag` Command (DIY — Zero Install)

**Concept**: A `.claude/commands/tag.md` command that reads note content, analyses against vault taxonomy, writes tags to frontmatter.

**Implementation sketch**:
1. Read target note content
2. Glob `Codex/` → extract all existing `tags:` values → build taxonomy
3. Analyse content → match existing tags + suggest 1-2 new ones
4. Enforce kebab-case, multi-line YAML format
5. Write to frontmatter via Edit tool

**Advantages**:
- ✅ Zero API cost beyond Claude Code subscription
- ✅ Full vault context — sees everything, not just the note
- ✅ Enforces YOUR exact tag schema
- ✅ Chain: `/new` → creates note → `/tag` → tags it
- ✅ Batch: "tag all untagged notes in Codex/"

**Disadvantages**:
- ❌ Manual trigger — no auto-on-save
- ❌ Requires Claude Code running
- ❌ You build and maintain the command

---

## Layer 5 — Tag Maintenance (Post-Tagging)

### Tag Wrangler (pjeby)

Source: [GitHub README](https://github.com/pjeby/tag-wrangler)

Not auto-tagging — **tag lifecycle management** after tags exist. Operates via right-click context menu in Tags view.

**Core operations**:

| Operation | Detail |
|-----------|--------|
| **Rename** | Uses Obsidian's parse data to find real tag instances — won't match `[foo](#bar)` markdown links. Updates ALL files. |
| **Merge** | Rename `#devops` to existing `#dev-ops` → merges. Warns before executing. **Not reversible.** |
| **Hierarchical rename** | Rename `#homelab` → `#infrastructure` renames all children (`#homelab/nas` → `#infrastructure/nas`). Can refactor depth: `#x/y` → `#x` converts `#x/y/z` → `#x/z`. |
| **Drag-and-drop** | Reorganise tags in the tag pane by dragging (v0.6.0+) |
| **Tag pages** | Create a note with tag as alias. Alt-click tags to open/create. Hover-preview respects Page Preview settings. |
| **Search/exclude** | Context menu: new search with tag, require tag, exclude tag |

**YAML handling**:
- Works with YAML frontmatter tags
- **Warning**: Block scalars (`<` or `|`) may affect indentation
- **Warning**: YAML aliases (`*`) expanded in place, not modified at anchor
- Case-insensitive matching (Obsidian default)

**Progress**: Large rename operations show progress dialog with abort option. Aborting does NOT undo previous changes.

**Canvas**: Does NOT support `.canvas` files — Obsidian lacks full tag indexing in canvas.

**Sync warning**: Background sync (Dropbox, GDrive, Resilio) can cause partial renames if files change mid-operation. Sync first, rename after.

**Developer API**: `tag-wrangler:contextmenu` event for external plugin integration. `tag-page:will-create` / `tag-page:did-create` events for tag page hooks.

### Frontmatter Tag Suggest (jmilldotdev)

Source: [GitHub README](https://github.com/jmilldotdev/obsidian-frontmatter-tag-suggest) · v0.4.1 (April 2022)

**What it does**: Autocomplete dropdown when cursor is on a line starting with `tags:` or `tag:` in YAML frontmatter. Shows existing vault tags.

**Why it matters**: Obsidian's native autocomplete requires `#` which makes YAML tags invalid. This plugin gives autocomplete without the hash.

**Limitation**: Last updated April 2022. No config options. Simple but functional. May conflict with newer Obsidian property editor.

---

## Tag Taxonomy Design

Before choosing tools, define your taxonomy:

### Format Rules
- **kebab-case** everywhere: `computer-science` not `computerScience`
- **Singular**: `project` not `projects`
- **No `#`** in YAML — Linter strips automatically
- **Multi-line arrays** — Linter enforces

### Tag Dimensions (Orthogonal)

| Dimension | Examples | Purpose |
|-----------|---------|---------|
| **Domain** | `homelab`, `computer-science`, `maths`, `obsidian` | What it's about |
| **Type** | `topic`, `project`, `database`, `template` | What kind of note |
| **Specificity** | `storage`, `networking`, `media`, `hardware` | Subdomain detail |

Avoid a `status` tag dimension — that's what frontmatter `status:` field is for.

### Anti-Patterns
- ❌ Tags duplicating folder (`codex-note` tag in `Codex/` — redundant, folder implies it)
- ❌ Tags duplicating links (`homelab-architecture` tag when `[[Homelab Architecture]]` exists)
- ❌ One-off tags (1 note = noise, not taxonomy)
- ❌ Overlapping synonyms (`self-hosting` vs `selfhosted` — pick one, use Tag Wrangler to merge)
- ❌ Over-tagging (>5 tags per note = diminishing returns)

---

## Recommendation Stack

| Priority | Layer | Tool | Effort | Impact |
|----------|-------|------|--------|--------|
| **1** | Format | **Linter** (enable 6 rules) | Config change | Fixes all format inconsistency on every save |
| **2** | Folder → Base Tag | **Automatic Tags** (community plugin) | Install + config | Auto-assigns `topic`/`project`/`archived` on creation |
| **3** | Maintenance | **Tag Wrangler** | Install | Bulk rename/merge when taxonomy evolves |
| **4** | Content → Smart Tags | **AI Tagger Universe** or Claude Code `/tag` | Install plugin or build command | Semantic tagging from content analysis |
| **5** | Manual Assist | **Frontmatter Tag Suggest** | Install | Autocomplete prevents typos (if still compatible) |

**Why Automatic Tags over AutoTags for Layer 2**: Community plugin registry (one-click install) vs manual GitHub download. AutoTags has move-awareness but also has the destructive refresh risk. Your vault is small — you move files rarely. Creation-time tagging is sufficient. If you start moving files between CORE folders often, switch to AutoTags.

**Why AI Tagger Universe for Layer 4**: Most actively maintained (March 2026 release), most providers (16+), only plugin with tag analytics dashboard, hierarchical tags, bulk rename, CSV/JSON export. The full package. Pair with Ollama for zero-cost local tagging.

**Minimum viable**: Layer 1 + Layer 2. Enable Linter rules (already installed, just config changes) + install Automatic Tags. Two changes, one plugin. 80% of the problem.

---

## Related

- [[Obsidian Vault Maintenance]] — broader vault hygiene
- [[Datacore]] — queries against tagged data, benefits from consistent taxonomy
- [[Vault Organisation Frameworks]] — CORE structure that folder-tagging maps to
- [[Obsidian Design and UI Plugins]] — UI layer
- [[Obsidian CSS Snippets]] — can style tags by name via CSS

---

## Sources & References

### Plugin READMEs (scraped directly)
- [AI Tagger Universe — GitHub](https://github.com/niehu2018/obsidian-ai-tagger-universe)
- [AI Tagger Universe — Changelog](https://github.com/niehu2018/obsidian-ai-tagger-universe/releases)
- [AI Tagger — GitHub](https://github.com/lucagrippa/obsidian-ai-tagger)
- [Auto Tag — GitHub](https://github.com/CtrlAltFocus/obsidian-plugin-auto-tag)
- [AutoTags — GitHub](https://github.com/thisisozy/obsidian-auto-tags)
- [Automatic Tags — GitHub](https://github.com/Jamalam360/obsidian-automatic-tags)
- [LLM Tagger — GitHub](https://github.com/djayatillake/obsidian-llm-tagger)
- [Tag Wrangler — GitHub](https://github.com/pjeby/tag-wrangler)
- [Frontmatter Tag Suggest — GitHub](https://github.com/jmilldotdev/obsidian-frontmatter-tag-suggest)

### CLI Tools (scraped directly)
- [tag-manager — GitHub](https://github.com/thrawn01/tag-manager)
- [Auto Tagger CLI — GitHub](https://github.com/kipeum86/obsidian-auto-tagger)

### Documentation (scraped directly)
- [Linter YAML Rules — Full docs](https://platers.github.io/obsidian-linter/settings/yaml-rules/)
- [Linter Rules Reference — GitHub](https://github.com/platers/obsidian-linter/blob/master/docs/rules.md)

### Directories
- [ObsidianStats — Auto-tagging plugins](https://www.obsidianstats.com/tags/auto-tagging)
- [ObsidianStats — AI Tagger Universe](https://www.obsidianstats.com/plugins/ai-tagger-universe)
- [ObsidianStats — LLM Tagger](https://www.obsidianstats.com/plugins/llm-tagger)
