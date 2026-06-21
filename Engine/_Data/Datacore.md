---
created: 2026-03-19
tags:
  - obsidian
  - plugin
  - data-management
  - query-engine
aliases:
  - Datacore plugin
  - datacorejs
  - datacorejsx
status: reference
---

# Datacore

Reactive query engine for [[Obsidian]] by **blacksmithgu** (creator of [[Dataview]]). Successor to Dataview with 2-10x faster performance, [[React]]/JSX-based views, and block-level querying. Currently **v0.1.28** (alpha).

## Core Insight

Datacore is NOT a database. It's an **indexer + query engine + renderer**. It reads your entire vault (every file, section, block, task, frontmatter field) into an in-memory index, then lets you query and display that data using JSX components. Think of it as a reactive lens over your existing notes — not a place to store data.

## Architecture

```
Vault Files → FileImporter (web workers) → Datastore (in-memory index) → Query Engine → JSX Views
```

- **Indexes**: pages, sections, blocks, tasks, list-items, canvas nodes, attachments, PDFs
- **Metadata sources**: YAML frontmatter, inline fields (`key:: value`), intrinsic fields (`$name`, `$path`, `$tags`)
- **Storage**: Multi-index structure with B-Trees for field queries, inverted indices for types/tags/links
- **Reactivity**: File change → re-index → revision bump → event broadcast → subscribed views re-render (no flicker)

## Query Language

### Object Types
| Query | Matches |
|-------|---------|
| `@page` | All markdown pages |
| `@file` | All files (including non-md) |
| `@section` | All sections (headings) |
| `@block` | All blocks |
| `@task` | All tasks (`- [ ]` / `- [x]`) |
| `@list-item` | All list items |
| `@codeblock` | All code blocks |
| `@datablock` | Inline YAML blocks |

### Combinators & Filters
```
@page and #game                          // type + tag
@page and #game and rating >= 9          // + field expression
@task and $completed = false             // intrinsic field
@page and path("Projects")              // folder filter
@page and exists(deadline)              // field existence
@page and connected([[My Note]])        // link graph
@page and linkedto([[Target]])          // inbound links
@page and linkedfrom([[Source]])        // outbound links
!#archived                               // negation
@task and childof(@section and $name = "Today")  // hierarchy
parentof(@task and #important)          // reverse hierarchy
```

### Expression Syntax
- Comparison: `=`, `!=`, `>`, `<`, `>=`, `<=`
- Functions: `contains()`, `date()`, `dur()`, `exists()`
- Combinators: `and`, `or`, `!` (not)

## Codeblock Types

| Language | Description |
|----------|-------------|
| `datacorejs` | JavaScript |
| `datacorejsx` | JSX (most common) |
| `datacorets` | TypeScript |
| `datacoretsx` | TypeScript + JSX |

## API Reference (Key Hooks & Functions)

### Reactive Hooks (for views)
```javascript
dc.useQuery(query, {debounce?})      // → array of matched objects (reactive)
dc.useFullQuery(query, {debounce?})  // → {results, duration, revision}
dc.useCurrentFile({debounce?})       // → current file metadata (reactive)
dc.useCurrentPath({debounce?})       // → current file path string
dc.useIndexUpdates({debounce?})      // → current revision number
dc.useArray(array, fn, deps?)        // → processed array with Data Array utils
```

### Direct Queries (non-reactive, one-shot)
```javascript
dc.query(queryString)                // → results array (throws on error)
dc.tryQuery(queryString)             // → Result type (safe)
dc.fullquery(queryString)            // → {results, duration, revision}
```

### Built-in Components
```jsx
<dc.Table columns={COLUMNS} rows={data} />        // sortable table
<dc.VanillaTable columns={COLUMNS} rows={data} />  // plain table
<dc.List rows={data} renderer={fn} />              // list view
<dc.List rows={data} paging={10} />                // paginated list
<dc.List rows={data} renderer={dc.embed} />        // embedded list
<dc.Card title="X" content="Y" footer="Z" />      // card
<dc.Callout title="X" collapsible={true}>...</dc.Callout>
<dc.Markdown content={mdString} />                 // render markdown
<dc.Stack>...</dc.Stack>                           // layout container
```

### Utilities
```javascript
dc.resolvePath(path, sourceFile?)    // resolve relative paths
dc.fileLink(path)                    // create Link object
dc.parseLink("[[note]]")            // parse wiki-link string
dc.evaluate("1 + 2")                // evaluate expression → 3
dc.require(dc.headerLink(p, s))     // import from other codeblocks
dc.coerce.date("2026-03-19")        // type coercion utilities
```

### Object Properties
| Intrinsic (`$`) | Description |
|-----------------|-------------|
| `$name` | File/section title |
| `$path` | File path |
| `$file` | Source file |
| `$link` | Renderable link |
| `$tags` | Tag array |
| `$links` | Link array |
| `$types` | Object type array |
| `$parent` | Parent container |
| `$sections` | Child sections |
| `$ctime` | Created timestamp |
| `$mtime` | Modified timestamp |
| `$completed` | Task completion (boolean) |
| `$status` | Task status character |
| `$text` | List item full text |
| `$cleantext` | Text without markup |

Custom frontmatter fields accessed without `$`: `page.value("rating")` or directly as `page.rating` in expressions.

## Practical Patterns

### Simple Page Table
```datacorejsx
const COLUMNS = [
  { id: "Name", value: p => p.$link },
  { id: "Rating", value: p => p.value("rating") }
];
return function View() {
  const pages = dc.useQuery("@page and #game");
  return <dc.Table columns={COLUMNS} rows={pages} />;
}
```

### Task Dashboard (filtered by date + tags)
```datacorejsx
return function View() {
  const today = new Date().toISOString().split("T")[0];
  const tasks = dc.useQuery(`
    @task
    and (!$scheduled or $scheduled <= date(${today}))
    and contains($tags, "#task")
    and !$completed
  `);
  return <dc.List rows={tasks} />;
}
```

### Folder-Scoped File List with Sorting
```datacorejsx
const COLUMNS = [
  { id: "Name", value: p => p.$link },
  { id: "Created", value: p => p.$ctime },
  { id: "Tags", value: p => p.value("tags") }
];
return function View() {
  const pages = dc.useQuery(`@page and path("Projects")`);
  const sorted = pages?.toSorted((a, b) => b.$ctime - a.$ctime) ?? [];
  return <dc.VanillaTable columns={COLUMNS} rows={sorted} />;
}
```

### Current File Stats
```datacorejsx
return function View() {
  const file = dc.useCurrentFile();
  const tasks = dc.useQuery(`@task and $file = "${file.$path}"`);
  const done = tasks.filter(t => t.$completed).length;
  return <p>{done}/{tasks.length} tasks complete</p>;
}
```

## How People Use It

### Task Management Systems
- **Things 3 clone**: Full task management with clickable checkboxes, recurrence, date tracking — closest to a native app experience inside Obsidian
- **Daily task dashboards**: Filter tasks by scheduled date, tags, completion status, and parent section
- **Project tracking**: Query tasks by project tag, display progress bars

### Interactive Dashboards
- **Vault statistics**: Page counts, tag distributions, recent activity
- **Command lookup tools**: Searchable, filterable tables with copy-to-clipboard
- **Reading trackers**: Tables with inline rating, status, and date editing

### Data Visualisation
- **Progress bars**: Custom React components querying task completion ratios
- **Habit trackers**: Interactive UIs with trend analytics
- **Stat displays**: Live-updating metric dashboards

### Knowledge Organisation
- **Zettelkasten views**: Query notes by link density, creation date, orphan status
- **Literature databases**: Filter sources by rating, read status, topic tags
- **PARA structure views**: Organise notes into Projects/Areas/Resources/Archives dynamically

## Datacore vs Dataview vs Bases

| Dimension | [[Dataview]] | **Datacore** | [[Obsidian Bases]] |
|-----------|------------|------------|------------------|
| **Author** | blacksmithgu | blacksmithgu | Obsidian team |
| **Status** | Stable, mature | Alpha (v0.1.28) | Beta (core plugin) |
| **Query syntax** | DQL (SQL-like) | JSX/React | Visual editor (no code) |
| **Learning curve** | Medium | High (need JS/React) | Low |
| **Performance** | Slow on large vaults | 2-10x faster | Fastest |
| **Interactivity** | Read-only views | Live editing, checkboxes | Live editing |
| **Query granularity** | Pages only | Pages, sections, blocks, tasks | Pages (properties only) |
| **Rendering** | Static tables/lists | React components (anything) | Table views only |
| **Inline fields** | Full support | Opt-in (prefer YAML) | No support |
| **Grouping** | Yes | Via JS | Not yet |
| **Extensibility** | Limited | Unlimited (React) | Limited |

**Bottom line**: Dataview for simplicity. Datacore for power + speed. Bases for zero-code.

## Critical Implications for This Vault

### The YAML Query Syntax in Context Files Is WRONG
The `_Context/datacore-operations.md` file describes queries like:
```yaml
datacore:
  from: Tasks
  where: status = "today"
  sort: deadline_date ASC
```
**This syntax does not exist.** Datacore uses JSX codeblocks with `dc.useQuery()`. Every template and database reference using this YAML format needs rewriting.

### The Centralised Database Approach WORKS — Via Datablocks
Initial analysis suggested centralised `_Data/` files wouldn't work because Datacore indexes per-page. **Wrong.** Datablocks (`yaml:data` codeblocks) are independently queryable entities. Each datablock in a file is a separate record.

**Architecture (Option C — chosen for this vault):**
- Each `_Data/*.md` file contains multiple `yaml:data` blocks
- Each block = one record (task, event, stat, project, etc.)
- Query with `@datablock and type = "task" and status = "today"`
- Nightly script migrates `- [ ]` captures from daily notes into structured datablocks
- This preserves the centralised mental model while using Datacore's native query engine

```markdown
# In _Data/Datacore-Operations.md:
```yaml:data
type: task
id: task-001
title: Review calculus chapter 5
status: today
context: anywhere
difficulty: medium
stat: focus
```
# Queried with:
dc.useQuery('@datablock and type = "task" and status = "today"')
```

### React/JSX Knowledge Required
Unlike Dataview's simple DQL, Datacore requires JavaScript and basic React. Claude can generate these, but debugging requires understanding JSX syntax.

## Sources & References

- [Datacore GitHub Repository](https://github.com/blacksmithgu/datacore)
- [Datacore Official Documentation](https://blacksmithgu.github.io/datacore/)
- [Datacore Quickstart Guide](https://blacksmithgu.github.io/datacore/quickstart)
- [Datacore Query Reference](https://blacksmithgu.github.io/datacore/data/query)
- [Datacore Codeblock API](https://blacksmithgu.github.io/datacore/code-views/local-api)
- [Datacore JavaScript Views](https://blacksmithgu.github.io/datacore/code-views)
- [Datacore Metadata Reference](https://blacksmithgu.github.io/datacore/data)
- [Datacore Roadmap](https://github.com/blacksmithgu/datacore/blob/master/ROADMAP.md)
- [Datacore DeepWiki Architecture](https://deepwiki.com/blacksmithgu/datacore)
- [Datacore Showcase Thread (Obsidian Forum)](https://forum.obsidian.md/t/datacore-plugin-showcase-thread/93080)
- [Getting Started with Datacore (Obsidian Rocks)](https://obsidian.rocks/getting-started-with-datacore/)
- [Dataview vs Datacore vs Bases (Obsidian Rocks)](https://obsidian.rocks/dataview-vs-datacore-vs-obsidian-bases/)
- [Migration Guide: Dataview to Datacore/Bases (Rob Coles)](https://robcoles.net/posts/dataview-and-inline-to-datacore-bases-and-yaml/)
- [Things 3 Datacore Task System (Obsidian Forum)](https://forum.obsidian.md/t/starter-vault-things-3-full-featured-datacore-task-management-system-zettelkasten-lookup-para-structure/87754)
- [Datacore Simple Sample Code (Obsidian Forum)](https://forum.obsidian.md/t/datacore-simple-sample-code/98484)
- [Why Datacore Might Be Faster Than Dataview (Medium)](https://medium.com/@RooftopRobin/why-datacore-might-just-be-faster-than-dataview-42273fc2e96f)
- [DataCore Game-Changing Successor (Medium)](https://beingpax.medium.com/datacore-the-game-changing-successor-to-obsidians-dataview-plugin-6332563b02ea)

## Related Concepts

- [[Dataview]] — Predecessor, simpler syntax, stable but slower
- [[Obsidian Bases]] — Core plugin alternative, zero-code, table-only
- [[React]] — UI framework powering Datacore views
- [[JSX]] — Syntax extension used in Datacore codeblocks
- [[Obsidian]] — The knowledge management app
- [[YAML Frontmatter]] — Primary metadata source for Datacore
- [[Zettelkasten]] — Note organisation approach Datacore queries support
- [[Kanban]] — Task board plugin that could sync with Datacore views
