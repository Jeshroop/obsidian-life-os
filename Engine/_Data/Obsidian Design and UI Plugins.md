---
created: 2026-03-23
tags:
  - topic
  - obsidian
  - plugin
  - design
  - ui
  - customisation
status: active
---

# Obsidian Design and UI Plugins

Every design/UI plugin installed in this vault — what it does, how it's configured, how it connects to other plugins, and what to watch out for.

## Plugin Inventory

| Plugin | Version | Purpose | Configured? |
|--------|---------|---------|-------------|
| [[#Iconic]] | 1.1.8 | Icons + colors for tabs, files, bookmarks, tags, properties, ribbon | ❌ Empty |
| [[#Iconize]] | 2.14.7 | Icons for files, folders, notes, links | ❌ Empty |
| [[#Style Settings]] | 1.0.9 | GUI for CSS variables (themes, snippets, plugins) | ❌ No config file |
| [[#Supercharged Links]] | 0.13.10 | Style links based on frontmatter properties | ❌ No config file |
| [[#File Tree Alternative]] | 2.6.0 | Split folder/file view (Evernote-style) | ❌ **Disabled** — superseded by make.md |
| [[#make.md]] | 1.3.4 | Spaces, banners, stickers, flow editor, folder notes | ✅ Fixed (`firstLaunch: false`, `onboardingCompleted: true`) |
| [[#Image Converter]] | 1.4.2 | Convert, compress, resize, annotate images | ❌ No config file |
| [[#Homepage]] | 4.3.1 | Open `Homepage.md` on vault launch | ✅ Configured |
| [[#Excalidraw]] | — | Drawing, diagramming, visual thinking | ✅ Configured |
| [[#Plotly]] | — | Interactive charts (Plotly.js in markdown) | ❌ No config file |
| [[#Calendar]] | 1.5.10 | Calendar sidebar widget for daily notes | ✅ Works with periodic-notes |

---

## ✅ Resolved Conflicts (2026-03-24)

### Iconic + Iconize — Overlap Disabled (Both Kept)

Both plugins handle icons but now have **separate responsibilities**:

| Surface | Owner | Why |
|---------|-------|-----|
| Tab icons | **Iconic** | `showMarkdownTabIcons: true` |
| Bookmark icons | **Iconic** | Native support, Iconize has known bugs here |
| Tag pill icons | **Iconic** | `showTagPillIcons: true` |
| Property icons | **Iconic** | Only Iconic supports this |
| Ribbon icons | **Iconic** | Only Iconic supports this |
| File/folder tree icons | **Iconize** | Icon packs, frontmatter-driven |
| Inline note icons | **Iconize** | `:icon:` syntax, `iconsInNotesEnabled: true` |
| Link icons | **Iconize** | `iconsInLinksEnabled: true` |
| Frontmatter icons | **Iconize** | `icon` field in YAML → auto-assign |

**Config enforced:** Iconize `iconInTabsEnabled: false`, `iconInTitleEnabled: false`. Iconic `showAllFileIcons: false`, `showAllFolderIcons: false`. Zero overlap.

### make.md — Sole File Explorer (FTA Disabled)

**File Tree Alternative disabled** — make.md is a strict superset. Everything FTA does (split folder/file panes, search within folders, note counts), make.md does plus banners, stickers, spaces, flow editor, folder notes, and inline context.

`firstLaunch` and `onboardingCompleted` flags fixed — make.md will no longer show the setup wizard.

---

## Individual Plugin Deep Dives

### Iconic

**What it does:** Right-click any file, folder, tab, bookmark, tag, property, or ribbon command → set a custom icon and color. 1,300+ Lucide icons + 1,900+ emojis. Rule-based auto-assignment by file path patterns.

**Current state:** All icon maps empty (`appIcons: {}`, `fileIcons: {}`, `tagIcons: {}`, etc.). No rules defined.

**Key settings to configure:**
- `fileRules` / `folderRules` — auto-assign icons based on path patterns (e.g., all files in `_Data/` get 🗃️)
- `showMarkdownTabIcons: true` — already on, shows icons in tabs
- `showTagPillIcons: true` — already on, shows icons in tag pills

**Pairs with:** [[Obsidian CSS Snippets]] for color customization beyond built-in options.

Sources: [GitHub — Iconic](https://github.com/gfxholo/iconic) · [ObsidianStats](https://www.obsidianstats.com/plugins/iconic)

---

### Iconize

**What it does:** Add icons to files, folders, and inline text. Download icon packs (Font Awesome, Remix Icon, Simple Icons, Devicons, etc.). Insert icons in notes with `:icon-name:` syntax. Frontmatter field `icon` can auto-assign per note.

**Current state:** No rules, no recently used icons. `iconsInNotesEnabled: true` and `iconsInLinksEnabled: true` are on. Icon packs stored in `.obsidian/icons/`.

**Key settings to configure:**
- `iconInFrontmatterEnabled: false` → set to `true` to auto-show icons from YAML `icon` field
- `iconInTabsEnabled: false` → leave off if using Iconic for tabs
- Download at least one icon pack: Font Awesome or Lucide

**Pairs with:** [[#Supercharged Links]] — Iconize puts icons on files; Supercharged Links puts icons on *links to* those files based on frontmatter.

Sources: [Iconize Docs](https://florianwoelki.github.io/obsidian-iconize/) · [GitHub](https://github.com/FlorianWoelki/obsidian-iconize)

---

### Style Settings

**What it does:** Scans all loaded CSS (theme, snippets, plugins) for `/* @settings */` comment blocks. Exposes every declared variable as a GUI toggle, slider, color picker, or dropdown in `Settings → Style Settings`. No config file until you change something.

**Current state:** Completely untouched — no `data.json` exists. Waiting for CSS that declares `@settings` blocks.

**How it connects:**
- Any snippet in [[Obsidian CSS Snippets]] can expose settings by adding `/* @settings */` YAML blocks
- Themes with Style Settings support (e.g., Minimal, AnuPpuccin, Primary) light up dozens of options automatically
- [[#Supercharged Links]] uses Style Settings to let you configure link styling through GUI instead of raw CSS

**Key concept:** Style Settings itself does nothing without CSS that declares settings. It's the GUI layer, not the styling engine.

Sources: [GitHub](https://github.com/mgmeyers/obsidian-style-settings) · [ObsidianStats](https://www.obsidianstats.com/plugins/obsidian-style-settings)

---

### Supercharged Links

**What it does:** Reads frontmatter from every linked note and injects it as `data-link-*` attributes on the `<a>` element. This lets CSS target links based on their target note's metadata.

Example: a note with `status: active` makes every `[[link]]` to it get `data-link-status="active"`. Then CSS like:

```css
/* Color active project links green */
.data-link-icon[data-link-status="active"] {
  color: var(--color-green) !important;
}

/* Add emoji before people links */
.data-link-icon[data-link-tags*="#person" i]::before {
  content: "👤 ";
}

/* Show status on hover */
.data-link-icon-after[data-link-status]:hover::after {
  content: " ► " attr(data-link-status);
}
```

**Current state:** No config file — no target attributes selected yet.

**Setup steps:**
1. Open Supercharged Links settings
2. Add target attributes: `status`, `tags`, `type` (match your Datacore schema fields)
3. Create CSS snippet with rules (or use Style Settings GUI if snippet declares `@settings`)

**Pairs with:** [[#Style Settings]] for GUI control, [[Obsidian CSS Snippets]] for the actual CSS rules, [[Datacore]] for the frontmatter it reads from.

Sources: [GitHub](https://github.com/mdelobelle/obsidian_supercharged_links) · [Setup Guide](https://deepwiki.com/mdelobelle/obsidian_supercharged_links/5-user-guide) · [Bryan Jenks Guide](https://www.bryanjenks.dev/blog/supercharge-your-links-in-obsidian-comprehensive-guide)

---

### File Tree Alternative

**What it does:** Replaces the default file explorer with a split-pane view — folders on top, files on bottom (Evernote-style). Click a folder → see its contents in the file list. Pin favorites, search within folders, see note counts per folder.

**Current state:** Fully configured. Vertical Evernote view, folder note count on, opens on start.

**Key config:**
- `evernoteView: "Vertical"` — split layout active
- `folderCount: true` / `folderCountOption: "notes"` — shows `(5)` next to folders
- `openViewOnStart: true` — auto-opens its panel
- `showFilesFromSubFolders: true` — includes nested files

**Conflict:** Overlaps with make.md's Spaces navigator. See [[#make.md vs File Tree Alternative — Two File Explorers]].

Sources: [GitHub](https://github.com/ozntel/file-tree-alternative) · [DeepWiki](https://deepwiki.com/ozntel/file-tree-alternative)

---

### make.md

**What it does:** A comprehensive UI enhancement layer. Replaces/augments the file explorer with "Spaces" — virtual folders that can contain files from anywhere. Adds:

- **Banners** — header images on notes (`banner` frontmatter field)
- **Stickers** — emoji/icon on notes (`sticker` frontmatter field)
- **Flow Editor** — inline editing of embedded notes without leaving the current note
- **Folder Notes** — click a folder to open a note with the same name (like Notion pages)
- **Inline Context** — show frontmatter properties below the title visually
- **Flow Menu** — `/` slash command menu for blocks (tables, callouts, etc.)

**Current state:** Partially configured. Key flags:

| Setting | Value | Meaning |
|---------|-------|---------|
| `onboardingCompleted` | `false` | Never finished setup wizard |
| `firstLaunch` | `true` | make.md thinks it hasn't been properly launched |
| `spacesEnabled` | `true` | Spaces navigator is on |
| `openSpacesOnLaunch` | `true` | Opens Spaces panel on startup |
| `banners` | `true` | Banner images enabled |
| `spacesStickers` | `true` | Stickers enabled |
| `enableFolderNote` | `true` | Folder notes active |
| `hideFrontmatter` | `true` | Hides YAML in reading view |
| `saveAllContextToFrontmatter` | `true` | Writes make.md metadata back to YAML |
| `basicsSettings.flowMenuEnabled` | `true` | `/` menu active |
| `basicsSettings.editorFlow` | `true` | Flow editor on |
| `basicsSettings.editorFlowStyle` | `"minimal"` | Minimal flow embed style |

**Frontmatter fields make.md uses:**
- `banner` — URL or vault path to header image
- `banner_y` — vertical offset for banner positioning
- `sticker` — emoji or icon identifier
- `color` — accent color for the note
- `aliases` — display name in Spaces

**⚠️ Important:** `saveAllContextToFrontmatter: true` means make.md writes its data into your YAML. This is good for portability but means extra fields in frontmatter. Compatible with [[Datacore]] which also reads frontmatter.

Sources: [make.md](https://www.make.md/) · [GitHub](https://github.com/Make-md/makemd) · [XDA Review](https://www.xda-developers.com/makemd-best-obsidian-plugin-organize-beautify-notes/)

---

### Image Converter

**What it does:** Auto-converts pasted/dropped images to your preferred format. Compresses, resizes, annotates, crops, rotates images directly in Obsidian. Batch process entire notes or the whole vault.

**Current state:** No config file — using defaults. Images are pasted as-is with no auto-conversion.

**Key settings to configure:**
- Output format (WEBP recommended — smallest size, universal support)
- Quality (75-85 is the sweet spot for notes)
- Max width (1200px is plenty for note content)
- Auto-rename with variables (date, note name, etc.)

**How it connects:** Processed images go to your attachment folder. Works alongside [[#make.md]] banners — convert banner images to WEBP for smaller vault size.

Sources: [GitHub](https://github.com/xRyul/obsidian-image-converter/) · [ObsidianStats](https://www.obsidianstats.com/plugins/image-converter)

---

### Homepage

**What it does:** Opens a specific note when you launch Obsidian. Can also be triggered from the ribbon icon.

**Current state:** Fully configured. Opens `Homepage.md`, replaces all tabs on startup.

**Config:**
```json
{
  "openMode": "replaceAll",
  "openOnStartup": true,
  "hasRibbonIcon": true,
  "value": "Homepage",
  "kind": "File"
}
```

Sources: [GitHub](https://github.com/novov/obsidian-homepage)

---

### Excalidraw

**What it does:** Full-featured sketching and diagramming inside Obsidian. Create drawings that live as vault files (`.excalidraw.md`). Embed drawings in notes. Link between drawings and notes bidirectionally. LaTeX support. Script engine with 50+ pre-built automation scripts.

**Current state:** Configured. Files go to `Excalidraw/` folder. Autosave on (60s desktop). Colorful dynamic styling. SVG preview mode.

**Key config:**
- `folder: "Excalidraw"` — dedicated folder
- `autosave: true` / `autosaveIntervalDesktop: 60000` — saves every 60s
- `compress: true` — smaller file sizes
- `dynamicStyling: "colorful"` — adapts to Obsidian theme with color
- `previewImageType: "SVGIMG"` — SVG previews in notes
- `desktopUIMode: "tray"` — tools in collapsible tray

**Use cases for your vault:**
- project architecture diagrams
- CS algorithm visualizations
- Maths proof sketches
- System design diagrams for [[Homelab Architecture]]

Sources: [GitHub](https://github.com/zsviczian/obsidian-excalidraw-plugin) · [Getting Started](https://obsidian.rocks/getting-started-with-excalidraw/)

---

### Plotly

**What it does:** Embed interactive [Plotly.js](https://plotly.com/javascript/) charts in markdown notes using `plotly` code blocks. Two modes:

1. **Static** — YAML/JSON payload in a `plotly` block (no JS needed)
2. **Dynamic** — JavaScript via DataviewJS block using `window.renderPlotly()` (can query note data)

**Current state:** No config file. Plugin enabled but unused.

**Example (static bar chart):**
````markdown
```plotly
data:
  - x: [Focus, Discipline, Initiative, Recovery, Output]
    y: [1, 1, 1, 1, 1]
    type: bar
layout:
  title: Stat Levels
```
````

**Pairs with:** [[Datacore]] — query stat data programmatically and render as charts. Could visualize XP progression, task completion rates, stat growth over time.

Sources: [GitHub](https://github.com/Dmytro-Shulha/obsidian-plotly) · [Examples](https://github.com/Dmytro-Shulha/obsidian-plotly/blob/master/examples.md)

---

### Calendar

**What it does:** Sidebar calendar widget. Click a date → open/create that day's daily note. Dots indicate which days have notes. Integrates with Periodic Notes plugin for weekly notes.

**Current state:** Working with `periodic-notes` plugin. No complex config needed.

Sources: [GitHub](https://github.com/liamcain/obsidian-calendar-plugin)

---

## Plugin Dependency Graph

```
Style Settings ← provides GUI for → CSS Snippets
                                      ↑
Supercharged Links → injects data-link-* attributes → CSS targets them
                                      ↑
Frontmatter (status, tags, type) ← read by → Datacore + Supercharged Links

Iconic → tabs, bookmarks, tags, properties, ribbon (UI chrome)
Iconize → files, folders, notes, links, frontmatter-driven (content)
         [overlap disabled — no shared surfaces]

make.md → banners, stickers, flow editor, spaces, folder notes (sole file explorer)
File Tree Alternative → DISABLED (superseded by make.md)

Image Converter → processes images → Assets/ folder
Excalidraw → creates drawings → Excalidraw/ folder
Plotly → renders charts in-note (pairs with Datacore for data)

Homepage → opens Homepage.md on launch
Calendar → sidebar widget → periodic-notes integration
```

## Setup Priority

| Priority | Action | Status |
|----------|--------|--------|
| ~~1~~ | ~~Resolve Iconic/Iconize overlap~~ | ✅ Done — split by surface |
| ~~2~~ | ~~Resolve make.md/FTA overlap~~ | ✅ Done — FTA disabled |
| ~~6~~ | ~~Complete make.md onboarding~~ | ✅ Done — flags fixed |
| **3** | Configure Supercharged Links target attributes | 🔜 Next — unlocks visual link styling |
| **4** | Create CSS snippet for link status styling | After #3 — makes Supercharged Links visible |
| **5** | Configure Image Converter defaults | When adding images — auto-compress saves space |
| **7** | Try Plotly with stat data | When gamification is active — visualize XP/stats |

## Related Topics

- [[Obsidian CSS Snippets]] — the CSS layer that Style Settings and Supercharged Links depend on
- [[Obsidian Vault Maintenance]] — maintenance plugins and workflows
- [[Datacore]] — frontmatter source that Supercharged Links reads
- [[Homelab Architecture]] — Excalidraw diagram candidate
