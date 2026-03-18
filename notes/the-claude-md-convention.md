---
title: The CLAUDE.md Convention
type: learning
topic: claude-code
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/claude-code
  - learning/workflows
  - learning/conventions
---

# The CLAUDE.md Convention

## What It Is

`CLAUDE.md` is a file you place in the root of your project directory (or [[what-obsidian-is|Obsidian vault]]) that gives [[claude-code-overview|Claude Code]] standing instructions about how to work within that context. It bridges Claude Code's agentic behaviour with your vault's specific structure and conventions.

## Why It Matters

Without a CLAUDE.md, every Claude Code session starts from scratch — you'd need to re-explain your vault's conventions each time. With one, Claude Code automatically reads it at the start of each session and follows your rules consistently. It's the closest thing to a "formula" that exists — not a formula for *what* to do, but a way of encoding *how* things should be done.

## What to Include

For an Obsidian vault, your CLAUDE.md should codify:

- **Frontmatter conventions** — which [[yaml-frontmatter-explained|YAML fields]] are mandatory, what values are valid
- **Linking style** — `[[wikilinks]]` vs markdown links, when to use descriptive link text
- **File organisation** — where different types of notes go, naming conventions
- **Formatting rules** — callout block usage, heading levels, code block conventions
- **Tag conventions** — format, hierarchy, common prefixes

> [!example] Example CLAUDE.md
> ```
> This is an Obsidian vault for technical project documentation.
>
> Conventions:
> - All notes use YAML frontmatter with fields: type, project, status, created, tags
> - Link to other notes using [[wikilinks]], not markdown links
> - Daily notes go in /daily/ with format YYYY-MM-DD.md
> - MOC (Map of Content) notes are prefixed with "MOC -"
> - Use callout blocks (> [!note]) for important caveats
> - Tags use the format #domain/subtopic (e.g., #powerbi/datamodel)
> ```

## The Broader Pattern

CLAUDE.md works for [[claude-cowork-overview|Cowork]] too — Cowork reads folder-level instructions similarly, so your conventions file serves both tools. This means you write it once and both Claude Code and Cowork respect the same structure.

> [!tip] Living Document
> Your CLAUDE.md should evolve as your vault conventions mature. When you decide on a new tagging scheme or add a new required frontmatter field, update the CLAUDE.md so future sessions stay consistent.

This convention is one of the key practices discussed in [[claude-code-and-obsidian-patterns|Claude Code and Obsidian patterns]], and it plays a central role in [[the-three-tool-relationship|the three-tool relationship]] by ensuring consistency across all interactions with your vault.
