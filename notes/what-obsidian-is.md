---
title: What Obsidian Is
type: learning
topic: obsidian
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/obsidian-basics
---

# What Obsidian Is

Obsidian is a local-first, markdown-based knowledge management application. The core philosophy is straightforward: your notes are plain `.md` files stored in a folder on your filesystem — what Obsidian calls a **vault**. There's no proprietary database, no cloud dependency, no lock-in. You own your files completely.

## Beyond a Text Editor

What elevates Obsidian beyond a simple markdown editor is its graph-based linking system. You create [[core-obsidian-concepts|bidirectional links]] between notes using `[[double bracket]]` syntax, which over time builds a networked knowledge base rather than a hierarchical folder tree.

Obsidian also supports:

- [[yaml-frontmatter-explained|YAML frontmatter]] for structured metadata on every note
- Tags for flexible categorisation
- Templates for consistent note creation
- A plugin ecosystem with hundreds of community extensions (including Dataview, which lets you query your vault with SQL-like syntax)

## What People Use It For

People use Obsidian for everything from Zettelkasten-style permanent note systems to project documentation, meeting notes, journaling, and technical reference libraries. The flexibility comes from the fact that it imposes very little structure — you build the system that works for you.

> [!info] Local-First Means Future-Proof
> Because your vault is just a folder of markdown files, if Obsidian disappeared tomorrow, every other markdown editor could open your notes. No migration, no export — they're already in the most universal text format.

## How It Fits the Bigger Picture

Obsidian provides the durable knowledge layer in [[the-three-tool-relationship|the three-tool relationship]] with [[claude-code-overview|Claude Code]] and [[claude-cowork-overview|Claude Cowork]]. It's where your thinking lives; the Claude tools help you build and maintain it.
