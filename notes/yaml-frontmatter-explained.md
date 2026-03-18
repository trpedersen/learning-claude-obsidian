---
title: YAML Frontmatter Explained
type: learning
topic: frontmatter
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/frontmatter
  - learning/obsidian-concepts
---

# YAML Frontmatter Explained

## What It Is

Frontmatter is a block of structured metadata that sits at the very top of a markdown file, delimited by triple dashes (`---`). It uses YAML syntax — essentially key-value pairs with a clean, human-readable format. [[what-obsidian-is|Obsidian]] reads this block and treats it as structured data *about* the note rather than content *within* it.

## Basic Example

```yaml
---
title: OData Query Patterns for ADO Analytics
type: reference
project: Te Au Reka
status: active
created: 2026-03-10
tags:
  - powerbi/datasource
  - ado/odata
---

The rest of your note content starts here...
```

Everything between the two `---` lines is the frontmatter. Everything after it is the note body that renders as normal markdown.

## What It Buys You

The power of frontmatter becomes apparent when you start querying it. The [[core-obsidian-concepts|Dataview]] plugin lets you write queries across your vault that filter on frontmatter fields. You could create a note that automatically lists all notes where `project: Te Au Reka` and `status: active` — a live dashboard of your current working notes, generated dynamically.

> [!info] Notes as Database Records
> Without frontmatter, a note is just text. With it, a note becomes a queryable record in what is effectively a flat-file database. Think of each note as a row, each frontmatter field as a column, and Dataview as your query engine. For someone with a T-SQL background, this mental model maps directly.

## Common Fields

There's no enforced schema — you define whatever fields make sense for your context. Typical ones include:

- `type` — meeting, reference, daily, project, person
- `status` — draft, active, archived
- `project` or `area` — the domain the note belongs to
- `created` and `modified` — dates for tracking
- `tags` — as a YAML list
- `source` — where the information came from
- `aliases` — alternative names Obsidian recognises when linking

## Meeting Note Example

```yaml
---
title: Sprint Review - Dashboard Suite Alpha
type: meeting
project: Te Au Reka
date: 2026-03-14
attendees:
  - "[[Tim]]"
  - "[[Nathan]]"
status: complete
tags:
  - powerbi/sprint-review
---
```

> [!tip] Wikilinks in Frontmatter
> Notice the `attendees` field uses wikilinks inside the YAML — this means those link to other notes in your vault, so you could query "show me all meetings where Tim was an attendee."

## Why It Matters for Claude Tooling

Frontmatter is the primary mechanism by which [[claude-code-overview|Claude Code]] and [[claude-cowork-overview|Cowork]] can operate on your vault intelligently at scale. When you tell Cowork "find all draft reference notes related to Power BI and update their status to active," it can do that precisely because frontmatter gives it structured fields to filter on.

When Claude Code generates notes from source material, including consistent frontmatter means those notes are immediately queryable and integrated into your vault's data layer from the moment they're created.

Frontmatter conventions are also what you'd codify in your [[the-claude-md-convention|CLAUDE.md]] — specifying which fields are mandatory, what values are valid, and how things should be structured — so that every generated note is consistent with notes you create manually.
