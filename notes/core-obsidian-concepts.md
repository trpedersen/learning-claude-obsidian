---
title: Core Obsidian Concepts
type: learning
topic: obsidian
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/obsidian-basics
  - learning/obsidian-concepts
---

# Core Obsidian Concepts

These are the building blocks that make [[what-obsidian-is|Obsidian]] more than a text editor. Understanding these concepts is key to building a vault that works as a genuine knowledge system.

## Vaults

A vault is simply a folder on your filesystem that Obsidian treats as a self-contained knowledge base. All notes, attachments, and configuration live within this folder. You can have multiple vaults for different areas of your life or work, and each vault is completely independent.

## Wikilinks and Bidirectional Links

The `[[double bracket]]` syntax creates links between notes. What makes this powerful is that links are **bidirectional** — if Note A links to Note B, Obsidian shows that connection on both notes. You don't have to maintain links in both directions manually; the backlink panel on any note shows you everything that references it.

> [!tip] Descriptive Link Text
> You can use `[[filename|display text]]` to make links read naturally in context. For example, `[[yaml-frontmatter|structured metadata]]` links to the frontmatter note but displays as "structured metadata" in the text.

## Tags

Tags provide a complementary way to categorise notes alongside links. They use the `#tag/subtag` format, supporting nested hierarchies. Tags are good for broad categorisation, while links are better for specific conceptual relationships.

## Graph View

The graph view renders your vault as an interactive network diagram. Densely connected clusters reveal your areas of deep knowledge. Orphan notes (no links in or out) reveal gaps. It's both a navigation tool and a visual diagnostic of your vault's health.

## Maps of Content (MOCs)

A Map of Content is a note that curates links to other notes around a theme or topic area. Think of it as a hand-crafted index — not generated automatically, but deliberately authored to guide navigation through a subject area. MOCs are one of the primary ways people create high-level structure without rigid folder hierarchies.

## Dataview

The Dataview plugin lets you query your vault using a SQL-like syntax, filtering and sorting notes based on [[yaml-frontmatter-explained|YAML frontmatter]] fields. For someone with a T-SQL background, this is immediately familiar territory.

> [!example] Dataview Query
> ```dataview
> TABLE status, project
> FROM "notes"
> WHERE type = "reference" AND status = "active"
> SORT created DESC
> ```
> This would generate a live table of all active reference notes, sorted by creation date.

## How These Concepts Connect

[[yaml-frontmatter-explained|Frontmatter]] gives your notes structured metadata. Tags and links create the network. Graph view visualises it. MOCs curate it. Dataview queries it. Together, they turn a folder of text files into something that functions as a personal knowledge database — and that structured foundation is exactly what makes vaults so amenable to [[claude-code-and-obsidian-patterns|Claude Code]] and [[cowork-and-obsidian-patterns|Cowork]] workflows.
