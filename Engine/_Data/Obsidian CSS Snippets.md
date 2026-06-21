---
created: 2026-03-19
tags:
  - topic
  - obsidian
  - css
  - customisation
  - skill-reference
status: active
---

# Obsidian CSS Snippets

CSS snippets are `.css` files in `.obsidian/snippets/` that override theme and default styles. Obsidian auto-detects changes on save. This note is **skill-building reference material** — everything Claude needs to write correct CSS snippets.

## How Snippets Work

- **Location**: `.obsidian/snippets/*.css`
- **Activation**: Settings → Appearance → CSS snippets → toggle on
- **Config**: `appearance.json` stores `"enabledCssSnippets": ["name1", "name2"]` (no `.css` extension)
- **Cascade order**: Obsidian defaults → Theme → Snippets → Plugin styles (highest specificity wins)
- **Hot reload**: Obsidian detects file changes and applies instantly on save

## CSS Cascade & Specificity

```
Obsidian defaults (lowest)
  ↓ Theme overrides defaults
    ↓ Snippets override theme
      ↓ Plugin styles (highest specificity)
```

- **Prefer CSS variables** over hardcoded values for theme compatibility
- **Avoid `!important`** unless overriding plugin styles — use specificity instead
- **Scope with cssclasses** for per-note styling to avoid global side effects

## Per-Note Styling: `cssclasses`

Add to frontmatter to scope styles to specific notes:

```yaml
---
cssclasses:
  - wide-page
  - custom-headers
---
```

The class is applied to the note's `.markdown-preview-view` and `.markdown-source-view` containers. Target with:

```css
.wide-page .markdown-preview-sizer { max-width: 100%; }
.custom-headers h1 { color: var(--color-red); }
```

**Vault example**: `arcane.css`, `sovereign.css`, `wanderer.css` all use this pattern — each snippet scopes via `.arcane`, `.sovereign`, `.wanderer` cssclass.

## Dark / Light Mode Targeting

```css
.theme-dark { --my-bg: #1e1e2e; }
.theme-light { --my-bg: #ffffff; }

/* Combine with cssclasses */
.theme-dark .my-note h1 { color: #cdd6f4; }
.theme-light .my-note h1 { color: #1e1e2e; }
```

**Body classes**: `body.is-mobile`, `body.is-tablet`, `body.is-desktop` for device targeting.

## DOM Structure & Key Selectors

### Workspace Hierarchy

```
body (.theme-dark | .theme-light)
└── .app-container
    └── .workspace
        ├── .workspace-ribbon.mod-left
        ├── .workspace-split.mod-left-split   (left sidebar)
        ├── .workspace-split.mod-root          (main content)
        │   └── .workspace-leaf
        │       └── .workspace-leaf-content[data-type="markdown"]
        │           ├── .view-header
        │           └── .view-content
        │               ├── .markdown-source-view  (editing)
        │               │   └── .cm-editor
        │               │       └── .cm-s-obsidian
        │               └── .markdown-preview-view (reading)
        │                   └── .markdown-preview-sizer
        └── .workspace-split.mod-right-split  (right sidebar)
```

### Common Selectors

| Selector | Targets |
|----------|---------|
| `.markdown-preview-view` | Reading view content |
| `.markdown-source-view` | Editing view (live preview + source) |
| `.cm-editor` / `.cm-s-obsidian` | CodeMirror 6 editor |
| `.workspace-leaf-content[data-type="X"]` | Specific pane types (markdown, graph, canvas) |
| `.workspace-split.mod-left-split` | Left sidebar |
| `.workspace-split.mod-right-split` | Right sidebar |
| `.workspace-ribbon.mod-left` | Left ribbon icons |
| `.nav-file-title` | File explorer items |
| `.graph-view.color-fill` | Graph node fill |
| `.view-header` | Note title bar |
| `.status-bar` | Bottom status bar |
| `.modal-container` | Modal/dialog backdrop |

### Editor-Specific (CodeMirror 6)

| Selector | Targets |
|----------|---------|
| `.cm-line` | Individual text line |
| `.cm-header.cm-header-1` through `-6` | Heading levels in editor |
| `.cm-formatting-header` | The `#` symbols |
| `.cm-strong` | Bold text |
| `.cm-em` | Italic text |
| `.cm-link` | Link text in editor |
| `.cm-url` | URL portion of link |
| `.cm-hmd-internal-link` | Wiki-link in editor |
| `.cm-inline-code` | Inline code |
| `.HyperMD-codeblock` | Code block lines |
| `.HyperMD-quote` | Blockquote lines |
| `.HyperMD-list-line` | List item lines |
| `.cm-active` | Currently active/focused line |

### Reading View Specific

| Selector | Targets |
|----------|---------|
| `.markdown-preview-view h1`–`h6` | Headings |
| `.markdown-preview-view blockquote` | Blockquotes |
| `.markdown-preview-view pre > code` | Code blocks |
| `.markdown-preview-view .internal-link` | Wiki-links |
| `.markdown-preview-view .external-link` | External links |
| `.markdown-preview-view .tag` | Tags |
| `.markdown-preview-view .callout` | Callout blocks |
| `.markdown-preview-view .task-list-item` | Task checkboxes |
| `.markdown-preview-view table` | Tables |
| `.markdown-preview-view img` | Images |
| `.markdown-preview-view .frontmatter` | YAML frontmatter block |

## CSS Variables Reference

### Foundations — Colors (~470 total variables across all categories)

```css
/* Neutral scale — light / dark defaults */
--color-base-00   /* #ffffff / #1e1e1e */
--color-base-05   /* #fcfcfc / #212121 */
--color-base-10   /* #fafafa / #242424 */
--color-base-20   /* #f6f6f6 / #262626 */
--color-base-25   /* #e3e3e3 / #2a2a2a */
--color-base-30   /* #e0e0e0 / #363636 */
--color-base-35   /* #d4d4d4 / #3f3f3f */
--color-base-40   /* #bdbdbd / #555555 */
--color-base-50   /* #ababab / #666666 */
--color-base-60   /* #707070 / #999999 */
--color-base-70   /* #5a5a5a / #bababa */
--color-base-100  /* #222222 / #dadada */

/* Accent (HSL, user-configurable in Settings > Appearance) */
--accent-h: 254   /* hue */
--accent-s: 80%   /* saturation */
--accent-l: 68%   /* lightness */

/* Semantic backgrounds */
--background-primary
--background-primary-alt
--background-secondary
--background-secondary-alt
--background-modifier-border
--background-modifier-form-field
--background-modifier-success
--background-modifier-error
--background-modifier-cover     /* rgba overlay */

/* Semantic text */
--text-normal
--text-muted
--text-faint
--text-accent
--text-accent-hover
--text-error
--text-on-accent
--text-highlight-bg             /* rgba */
--text-selection                /* rgba */

/* Interactive */
--interactive-normal
--interactive-hover
--interactive-accent
--interactive-accent-hover

/* Extended colors (each has -rgb variant for rgba() use) */
--color-red       /* #e93147 / #fb464c */
--color-orange    /* #ec7500 / #e9973f */
--color-yellow    /* #e0ac00 / #e0de71 */
--color-green     /* #08b94e / #44cf6e */
--color-cyan      /* #00bfbc / #53dfdd */
--color-blue      /* #086ddd / #027aff */
--color-purple    /* #7852ee / #a882ff */
--color-pink      /* #d53984 / #fa99cd */
--color-red-rgb   /* 233,49,71 / 251,70,76 — use in rgba() */
```

### Foundations — Typography

```css
--font-interface-theme    /* UI elements */
--font-text-theme         /* Editor/reading content */
--font-monospace-theme    /* Code blocks */
--font-text-size          /* Base font size */

/* Size scale */
--font-ui-small, --font-ui-medium, --font-ui-large

/* Weight values */
--font-normal, --font-medium, --font-semibold, --font-bold
--bold-modifier           /* Bold text weight increase */

/* Line height */
--line-height-normal, --line-height-tight
```

### Foundations — Layout

```css
--border-width
--radius-s, --radius-m, --radius-l, --radius-xl

/* Scrollbar */
--scrollbar-active-thumb-bg
--scrollbar-bg
--scrollbar-thumb-bg
```

### Component Variables

```css
/* Headings */
--h1-size through --h6-size
--h1-weight through --h6-weight
--h1-color through --h6-color
--h1-line-height through --h6-line-height
--heading-spacing, --heading-formatting

/* Navigation (file explorer) */
--nav-item-color, --nav-item-color-hover, --nav-item-color-active
--nav-item-background-hover, --nav-item-background-active
--nav-item-padding
--nav-indentation-guide-width, --nav-indentation-guide-color

/* Tables */
--table-border-color, --table-border-width
--table-header-background, --table-header-color
--table-row-background-hover, --table-row-alt-background

/* Lists */
--list-indent, --list-spacing
--list-marker-color

/* Metadata / Properties */
--metadata-background, --metadata-padding
--metadata-label-font-size, --metadata-label-color
--metadata-input-background

/* Checkbox */
--checkbox-size, --checkbox-radius
--checkbox-color, --checkbox-marker-color
--checkbox-border-color

/* Tags */
--tag-size, --tag-color, --tag-color-hover
--tag-background, --tag-background-hover
--tag-border-color, --tag-border-width, --tag-radius
--tag-padding-x, --tag-padding-y, --tag-weight

/* Callouts */
--callout-border-width, --callout-border-opacity
--callout-padding, --callout-radius, --callout-blend-mode
--callout-title-color, --callout-title-size, --callout-title-weight
--callout-content-padding, --callout-content-background
/* Type colors: --callout-bug, --callout-default, --callout-error,
   --callout-example, --callout-fail, --callout-important,
   --callout-info, --callout-question, --callout-success,
   --callout-summary, --callout-tip, --callout-todo,
   --callout-warning, --callout-quote */

/* Code */
--code-background, --code-size, --code-white-space
/* Syntax: --code-normal, --code-comment, --code-function,
   --code-keyword, --code-operator, --code-property,
   --code-punctuation, --code-string, --code-tag, --code-value */

/* Blockquote */
--blockquote-background-color, --blockquote-border-thickness
--blockquote-border-color, --blockquote-font-style, --blockquote-color

/* Links */
--link-color, --link-color-hover, --link-decoration
--link-decoration-hover, --link-weight
--link-unresolved-color, --link-unresolved-opacity
--link-external-color, --link-external-decoration

/* Embeds */
--embed-background, --embed-border-start, --embed-border-end
--embed-padding, --embed-font-style, --embed-max-height

/* Inline title */
--inline-title-color, --inline-title-font, --inline-title-size
--inline-title-weight, --inline-title-line-height

/* Canvas (plugin) */
--canvas-background, --canvas-dot-pattern
--canvas-color-1 through --canvas-color-6

/* Graph (plugin) */
--graph-text, --graph-line, --graph-node
--graph-node-unresolved, --graph-node-focused
--graph-node-tag, --graph-node-attachment
```

## Vault Assets in CSS

Use `app://local/` protocol for vault-local fonts and images:

```css
@font-face {
  font-family: 'MyFont';
  src: url('app://local/ABSOLUTE/PATH/TO/font.woff2') format('woff2');
  font-display: swap;
}

.my-class .markdown-preview-view {
  background-image: url('app://local/ABSOLUTE/PATH/TO/image.png');
}
```

**⚠ Limitation**: Requires absolute OS path (not vault-relative). Path changes if vault moves. Encode spaces as `%20`.

## Style Settings Integration

The [Style Settings plugin](https://github.com/mgmeyers/obsidian-style-settings) allows user-configurable snippet options via `/* @settings */` YAML comments:

```css
/* @settings
name: My Snippet
id: my-snippet
settings:
  -
    id: primary-color
    title: Primary Color
    type: variable-color
    format: hex
    default: '#7b68ee'
  -
    id: font-size
    title: Font Size
    type: variable-number-slider
    default: 16
    min: 12
    max: 24
    step: 1
    format: px
  -
    id: font-family
    title: Font Family
    type: variable-text
    default: Inter
  -
    id: heading-style
    title: Heading Style
    type: variable-select
    default: Underlined
    options:
      - Underlined
      - Boxed
      - Plain
  -
    id: section-options
    title: Options
    type: heading
    level: 2
    collapsed: true
*/
```

**All 11 setting types**:

| Type | Purpose | Key properties |
|------|---------|----------------|
| `heading` | Section grouping | `level` (1-6), `collapsed` |
| `info-text` | Display text | `description`, `markdown: true` |
| `class-toggle` | Toggle body class on/off | `default`, `addCommand` |
| `class-select` | Dropdown → body class | `options`, `allowEmpty`, `default` |
| `variable-text` | Text CSS var | `default`, `quotes` |
| `variable-number` | Number CSS var | `default`, `format` (px/rem/em/%) |
| `variable-number-slider` | Slider CSS var | `default`, `min`, `max`, `step`, `format` |
| `variable-select` | Dropdown CSS var | `default`, `options` (string or label/value) |
| `variable-color` | Color picker | `default`, `format`, `opacity`, `alt-format` |
| `variable-themed-color` | Separate light/dark pickers | `default-light`, `default-dark`, `format` |
| `color-gradient` | Generate color stops | `from`, `to`, `step`, `format`, `pad` |

**Color format options** (for `variable-color` / `variable-themed-color`): `hex`, `rgb`, `rgb-values`, `rgb-split`, `hsl`, `hsl-values`, `hsl-split`, `hsl-split-decimal`. Each supports optional `opacity: true`.

**`variable-themed-color`** outputs separate rules:
```css
body.theme-light.css-settings-manager { --accent: #007AFF; }
body.theme-dark.css-settings-manager { --accent: #2DB253; }
```

**Localization**: Add `title.de`, `description.ko` etc. for i18n support.

## Common Snippet Patterns

### 1. Wide Reading Width

```css
.markdown-preview-sizer,
.cm-sizer {
  max-width: 100% !important;
}
```

### 2. Custom Callout Type

```css
.callout[data-callout="mythical"] {
  --callout-color: 139, 105, 20;
  --callout-icon: lucide-crown;
}
```

### 3. Hide UI Elements

```css
.workspace-ribbon { display: none; }           /* Hide ribbon */
.view-header { display: none; }                /* Hide tab title */
.status-bar { display: none; }                 /* Hide status bar */
.titlebar { display: none; }                   /* Hide title bar */
```

### 4. Custom Checkbox Types

```css
input[data-task="!"] + .task-list-item-text {
  color: var(--color-red);
  font-weight: var(--font-bold);
}
input[data-task="!"]::after {
  content: "⚠";
}
```

### 5. Themed Note (cssclasses pattern)

```css
.my-theme {
  --text-normal: #e0dcd0;
  --background-primary: #1a1a2e;
}
.my-theme h1 { color: #ffd700; font-family: 'Orbitron', sans-serif; }
.my-theme blockquote { border-left: 2px solid #7b68ee; }
```

### 6. Reading/Editing Mode Only

```css
/* Only in reading view */
.markdown-preview-view .internal-link { text-decoration: underline; }

/* Only in live preview / source mode */
.markdown-source-view .cm-link { color: var(--color-blue); }
```

## Community Plugin Ecosystem

| Plugin | Downloads | What It Does |
|--------|-----------|-------------|
| **CSS Editor** (Zachatoo) | 60K | Edit snippets in-Obsidian with syntax highlighting, completion, VIM mode, toggle activation |
| **MySnippets** (Chetachi) | 35K | Status-bar quick-toggle menu for snippets without opening Settings |
| **Snippetor** (ebullient) | 10K | GUI generator for custom checkboxes (light/dark per-type) and colored folders — no CSS required |
| **Snippet Commands** (death_au) | 7.5K | Registers each snippet as a Command Palette command / hotkey-bindable toggle |
| **Group Snippets** (Mara-Li) | 5.5K | Group snippets into folders, batch-activate, auto-switch by theme or color mode |
| **Style Settings** (mgmeyers) | ~200K | Defines user-facing config UI for snippets/themes via `/* @settings */` comments |
| **Modular CSS Layout** (efemkay) | snippet collection | Multi-column, wide views, gallery cards via callout and list CSS tricks |

**Key rule**: Obsidian does **not** support subdirectories in `.obsidian/snippets/` — all files must be flat. Use naming prefixes for grouping (e.g., `layout-multi-column.css`, `ui-status-bar.css`).

## Community Snippet Categories (Rushikesh Collection — 104 snippets)

The largest community collection organized by category — useful as a reference for what's possible:

| Category | Count | Notable examples |
|----------|-------|-----------------|
| Callout styling | 21 | Timeline, tabbed, wikipedia infobox, theorem, folder-structure tree |
| Image styling | 8 | Banner, gallery, grid, zoom, image-as-background |
| UI chrome | 7 | Coloured ribbon, hide titlebar, left-aligned header |
| Tab styling | 8 | Safari tabs, compact tabs, gradient icon tabs, stacked minimal |
| Layout/structure | 5 | Card view, multi-column, properties in 2 columns |
| Checkbox styling | 6 | Priority, progress bar, SlRvb's ITS checkboxes |
| File explorer | 4 | Rainbow folder background, folder headers, descriptions |
| Heading styling | 5 | Celtic inline title, colourful underlines, icon before headings |
| Table styling | 3 | Centred, left-column-header, rounded corners |
| Tag styling | 4 | Hide hash, rainbow tags, target specific tag |
| Kanban styling | 3 | Notion-like, tag-based background, custom colors |
| Blockquote | 3 | Three distinct style variants |
| Code blocks | 2 | Two styling variants |
| List styling | 2 | Two unordered list variants |
| Misc/utility | 12 | Spoiler text, tooltip, outline numbering, progress bar, calendar |

**Key patterns discovered:**
- **Callout-as-component**: The dominant community pattern — callouts used as timelines, kanban columns, tabbed UIs, infoboxes, scroll containers
- **Hover-reveal**: `:hover` to keep UI clean (properties on hover, image captions on hover, header on hover)
- **Rainbow/gradient**: `nth-child` + `hsl()` for tags, folders, tabs, canvas cards
- **Tag-conditional styling**: Kanban cards styled by tag content using attribute selectors

## Advanced `cssclasses` Mechanics

### Exact DOM Mapping

`cssclasses` (plural — `cssclass` singular is deprecated as of Obsidian 1.9+) applies the class **directly** to two elements:

```
Reading View:   .markdown-preview-view.my-class
Live Preview:   .markdown-source-view.my-class
```

Note: **no space** — the class is on the same element, not a descendant.

### Correct Selector Patterns

```css
/* Target both modes — use :is() */
:is(.markdown-source-view, .markdown-preview-view).my-class h1 {
    color: gold;
}

/* Target only reading view */
.markdown-preview-view.my-class h1 { color: gold; }

/* Target only live preview (also need CodeMirror selector) */
.markdown-source-view.my-class .cm-header-1 { color: gold; }

/* :not() for inverse — hide inline title everywhere EXCEPT these notes */
:is(.markdown-preview-view, .markdown-source-view):not(.show-title) .inline-title {
    display: none;
}

/* Override CSS variables per-note */
.view-content .wide-page {
    --file-line-width: 100%;
}
```

### Common cssclass Names

| Class | Effect |
|-------|--------|
| `wide-page` | Removes readable line width |
| `readable` | Forces readable width (when globally off) |
| `justified` | `text-align: justify` |
| `writing` | Centers headings + justified + readable width |
| `poem` | Centers all text |
| `kanban` | Unordered lists → horizontal kanban columns |
| `img-grid` | CSS grid on all images in note |
| `two-column-list` | Lists in 2-column CSS columns |
| `three-column-list` | Lists in 3-column CSS columns |
| `dvl` | Spaced Dataview list with backgrounds |
| `dvl-c` | Dataview as Notion gallery cards |
| `t-c` | Center tables |
| `t-w` | Tables fill full width |
| `hc` | Center all headings |
| `no-inline-title` | Hide inline title on this note |

## Modular CSS Layout (MCL) Techniques

The efemkay MCL collection demonstrates the most advanced community CSS patterns:

### Multi-Column Callout (Flexbox Pattern)

```markdown
> [!multi-column]
>
>> [!note]+ Column 1
>> Content here
>
>> [!warning]+ Column 2
>> More content
```

CSS technique — target by `data-callout` attribute:

```css
div[data-callout="multi-column"].callout {
    display: flex;
    flex-wrap: wrap;
    gap: 1em;
}
div[data-callout="multi-column"] .callout-title { display: none; }
div[data-callout="multi-column"] .callout-content { display: contents; }
div[data-callout="multi-column"] .callout {
    flex: 1 1 200px;   /* flex-grow, flex-shrink, min-width */
}
```

Width variants via `data-callout-metadata` (after `|` in callout type):
```markdown
> [!multi-column|center-fixed]   ← layout variant
>> [!note|wide-2]+ Title         ← column width: 2x
```

```css
div[data-callout-metadata*="wide-2"].callout { flex: 2 1 400px; }
div[data-callout-metadata*="float-right"].callout { float: right; }
```

### `:has()` for Tag-Based Activation

```css
/* Grid layout when list contains #mcl/list-grid tag */
ul:has(> li > .tag[href*="mcl/list-grid"]) {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
```

Markdown usage:
```markdown
- #### Section Title #mcl/list-grid
    - [[Item 1]]
    - [[Item 2]]
```

### Float Callout Pattern

```css
div[data-callout-metadata*="float-left"].callout  { float: left; margin-right: 1rem; }
div[data-callout-metadata*="float-right"].callout { float: right; margin-left: 1rem; }
```

## Snippet File Organization

Best practice structure for a snippet file:

```css
/* ========================================
   SNIPPET: Name
   Description: What it does
   Last updated: YYYY-MM-DD
   ======================================== */

/* --- 1. CSS Variables / @settings --- */
/* --- 2. Typography --- */
/* --- 3. Headings --- */
/* --- 4. Links --- */
/* --- 5. Code Blocks --- */
/* --- 6. Blockquotes / Callouts --- */
/* --- 7. Lists / Tasks --- */
/* --- 8. Tables --- */
/* --- 9. UI Elements --- */
/* --- 10. Scrollbar --- */
```

## CLI Snippet Management (Obsidian 1.12+)

Obsidian's built-in CLI enables Claude Code to manage snippets **without GUI interaction**. Enable via Settings → General → Command line interface. Developer commands require `allowDangerousCommands`.

### Snippet Commands

```bash
obsidian snippets                           # List all installed snippets
obsidian snippets:enabled                   # List enabled snippets only
obsidian snippet:enable name="my-snippet"   # Enable a snippet
obsidian snippet:disable name="my-snippet"  # Disable a snippet
```

### CSS Inspection Commands

```bash
# Inspect computed CSS with source locations
obsidian dev:css selector=".workspace" prop=background-color

# Query DOM elements
obsidian dev:dom selector=".workspace-leaf" css=background-color
obsidian dev:dom selector=".nav-file" total          # count elements
obsidian dev:dom selector=".workspace-leaf" attr=class

# Take screenshot for visual verification
obsidian dev:screenshot path=screenshot.png

# Execute arbitrary JS in Obsidian context
obsidian eval code="getComputedStyle(document.querySelector('.workspace')).getPropertyValue('--background-primary')"

# Raw Chrome DevTools Protocol command
obsidian dev:cdp method="Runtime.evaluate" params='{"expression":"document.title"}'
```

### `app.customCss` Internal API (via eval)

```bash
# List all snippet names
obsidian eval code="app.customCss.snippets"

# Get enabled snippets
obsidian eval code="[...app.customCss.enabledSnippets]"

# Enable/disable programmatically
obsidian eval code="app.customCss.setCssEnabledStatus('my-snippet', true)"

# Force snippet list refresh (detect new files)
obsidian eval code="app.customCss.requestLoadSnippets()"
```

### `appearance.json` Schema

Location: `.obsidian/appearance.json`

| Field | Type | Description |
|-------|------|-------------|
| `enabledCssSnippets` | `string[]` | Enabled snippet basenames (no `.css` extension) |
| `cssTheme` | `string` | Active community theme name |
| `theme` | `string` | `"system"` / `"obsidian"` (dark) / `"moonstone"` (light) |
| `accentColor` | `string` | Hex color or empty for default |
| `baseFontSize` | `number` | Base font size (px) |
| `interfaceFontFamily` | `string` | UI font |
| `textFontFamily` | `string` | Note content font |
| `monospaceFontFamily` | `string` | Code font |

### Hot Reload

- Obsidian watches `.obsidian/snippets/` via filesystem watchers
- **Modifying** an already-enabled `.css` file → auto-applies on save
- **New** `.css` files → require `obsidian eval code="app.customCss.requestLoadSnippets()"` or UI reload
- `"css-change"` workspace event fires when CSS updates are detected

## CSS Verification Toolchain (for Claude Code)

Claude Code can't see the UI. These tools bridge that gap:

### Tier 1: Obsidian CLI (Zero Dependencies)

```bash
# Verify a specific CSS property is applied
obsidian dev:css selector=".workspace-leaf" prop=background-color

# Check computed CSS variable values
obsidian dev:dom selector="body" css=--background-primary

# Screenshot before/after comparison
obsidian dev:screenshot path=/tmp/before.png
# ... make CSS changes ...
obsidian dev:screenshot path=/tmp/after.png
```

### Tier 2: CSS Linting (npm)

```bash
npm install -g stylelint stylelint-config-standard
```

**Recommended stylelint config** for Obsidian snippets (`.stylelintrc.json`):

```json
{
  "extends": "stylelint-config-standard",
  "rules": {
    "custom-property-pattern": null,
    "selector-class-pattern": null,
    "property-no-unknown": true,
    "no-duplicate-selectors": true
  }
}
```

```bash
# Validate a snippet
npx stylelint ".obsidian/snippets/my-snippet.css"

# Machine-readable JSON output
npx stylelint ".obsidian/snippets/my-snippet.css" --formatter json
```

Additional tools:
- `@bramus/specificity` — selector specificity calculator (`npm i -g @bramus/specificity`)
- `analyze-css` — CSS quality metrics (`npm i -g analyze-css`)
- `csstree-validator` — W3C spec validation of property values

### Tier 3: Remote Debugging (CDP)

For deeper inspection when CLI `dev:` commands aren't available:

```bash
# Launch Obsidian with debugging port
obsidian --remote-debugging-port=9222

# Verify it's listening
curl -s http://localhost:9222/json/version
```

Then connect via Puppeteer/Playwright or raw WebSocket:

```bash
# Minimal: use websocat to query computed styles
echo '{"id":1,"method":"Runtime.evaluate","params":{"expression":"getComputedStyle(document.querySelector(\".workspace\")).backgroundColor"}}' | websocat ws://localhost:9222/devtools/page/<PAGE_ID>
```

### Tier 4: Screenshot Diffing

```bash
# Using ImageMagick (pre-installed on most Linux)
compare /tmp/before.png /tmp/after.png -metric AE null: 2>&1
# Returns number of different pixels

# Or with pixelmatch (npm)
npm install pixelmatch pngjs
```

### MCP Integration

The [obsidian-devtools-mcp](https://github.com/jjjjguevara/obsidian-devtools-mcp) server provides structured MCP tools over CDP for AI agent integration:
- `obsidian_connect`, `obsidian_execute_js`, `obsidian_capture_screenshot`, `obsidian_get_console_logs`
- Setup: `npm install && npm run build && claude mcp add obsidian-devtools -- node $(pwd)/dist/index.js`

## Key Gotchas for Claude

1. **Both views need styling**: `.markdown-preview-view` (reading) AND `.cm-s-obsidian` / `.cm-editor` (editing) use **different rendering engines** for syntax highlighting — styles in one don't apply to the other, and may not match perfectly
2. **cssclasses is plural** (Obsidian 1.9+): use `cssclasses: [my-class]` not `cssclass`. Applied directly to `.markdown-preview-view` and `.markdown-source-view` elements (no space — same element, not descendant). Target with `.markdown-preview-view.my-class`, NOT `body.my-class`
3. **Font paths**: Must be absolute OS paths with `app://local/` — vault-relative paths don't work in CSS
4. **Theme variable cascade**: Override non-color vars on `body`, color vars on `.theme-dark` / `.theme-light` — not on child elements
5. **CodeMirror 6 classes**: Obsidian uses CM6, not CM5 — selectors like `.cm-s-obsidian`, `.cm-editor`, `.cm-line` (not `.CodeMirror`)
6. **Snippet naming**: Filename becomes the toggle name in settings (use kebab-case, no spaces)
7. **No JS in snippets**: Pure CSS only — use plugins for dynamic behavior
8. **Never use `!important`**: Official docs explicitly prohibit it — "prevents users from customizing styles through snippets." Use specificity instead
9. **Prefer CSS variables over complex selectors**: Class names and DOM nesting may change between Obsidian versions — variables are stable API
10. **No remote assets**: Snippets must not make network calls. Embed fonts/images via base64 data URLs or `app://local/`
11. **Don't modify `--color-black` / `--color-white`**: Used for opacity masks internally
12. **Platform-specific**: Custom scrollbar styling only works on Windows/Linux (not macOS). Inline title vars require Settings > Appearance > Show inline title. Titlebar vars require "Obsidian frame" window style
13. **Discovery**: Use `Ctrl+Shift+I` (Dev Tools) to inspect elements and search `app.css` for variable names

## Sources & References

**Official:**
- [CSS Snippets - Obsidian Help](https://help.obsidian.md/snippets)
- [CSS Variables Reference - Obsidian Dev Docs](https://docs.obsidian.md/Reference/CSS+variables/CSS+variables)
- [About Styling - Obsidian Dev Docs](https://docs.obsidian.md/Reference/CSS+variables/About+styling)
- [Colors Reference](https://docs.obsidian.md/Reference/CSS+variables/Foundations/Colors)
- [Typography Reference](https://docs.obsidian.md/Reference/CSS+variables/Foundations/Typography)
- [CSS Variables DeepWiki Reference](https://deepwiki.com/obsidianmd/obsidian-developer-docs/3.3-css-variables-reference)

**Community Collections:**
- [r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets) — 104 snippets, 17 categories
- [Dmytro-Shulha/obsidian-css-snippets](https://github.com/Dmytro-Shulha/obsidian-css-snippets) — common solutions
- [sailKiteV/Obsidian-Snippets-and-Demos](https://github.com/sailKiteV/Obsidian-Snippets-and-Demos) — visual examples
- [Obsidian CSS Snippet GitHub Topic](https://github.com/topics/obsidian-css-snippet)
- [SlRvb ITS Theme CSS Classes](https://github.com/SlRvb/Obsidian--ITS-Theme/blob/main/Guide/CSS-Classes.md)

**Community Plugins:**
- [Style Settings Plugin](https://github.com/mgmeyers/obsidian-style-settings)
- [CSS Editor Plugin](https://github.com/Zachatoo/obsidian-css-editor)
- [Snippetor Plugin](https://github.com/ebullient/obsidian-snippetor)
- [MySnippets Plugin](https://github.com/chetachiezikeuzor/MySnippets-Plugin)
- [Obsidian Stats - Snippet plugins](https://www.obsidianstats.com/tags/snippet)

**Layout & Technique:**
- [Modular CSS Layout (MCL) docs](https://efemkay.github.io/obsidian-modular-css-layout/)
- [MCL Multi Column source](https://github.com/efemkay/obsidian-modular-css-layout/blob/main/MCL%20Multi%20Column.css)
- [Forum: Common Selectors](https://forum.obsidian.md/t/common-selectors-for-custom-css/1984)
- [Forum: cssclasses in snippets](https://forum.obsidian.md/t/using-cssclasses-in-snippets/100577)
- [Forum: Snippet organization](https://forum.obsidian.md/t/how-to-best-organize-and-separate-css-snippets-see-latter-part-of-the-thread/19446)

**Dev Tools & Verification:**
- [Obsidian CLI Docs](https://help.obsidian.md/cli)
- [Obsidian CLI Landing Page](https://obsidian.md/cli)
- [obsidian-devtools-mcp (AI agent CDP bridge)](https://github.com/jjjjguevara/obsidian-devtools-mcp)
- [Fevol/obsidian-typings (undocumented API types)](https://github.com/Fevol/obsidian-typings)
- [Stylelint CLI Docs](https://stylelint.io/user-guide/cli/)
- [CSSTree Validator](https://github.com/csstree/csstree)
- [@bramus/specificity](https://www.npmjs.com/package/@bramus/specificity)
- [Playwright Electron API](https://playwright.dev/docs/api/class-electron)
- [Chrome DevTools Protocol Reference](https://chromedevtools.github.io/devtools-protocol/)
- [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)

## Related Topics

- [[Datacore]] — uses CSS for custom view styling
- [[Homelab Architecture|Homelab]] — vault customisation part of broader system
- [[Obsidian CLI]] — full CLI reference including dev commands
- [[Chrome DevTools Protocol]] — CDP for Electron app inspection
- [[Obsidian CSS Snippet System]] — the Codex topic note covering snippet *architecture* (cascade, specificity, scoping) — companion to this practical-reference doc
- [[Obsidian CSS Snippet Collections]] — curated collection notes
