---
title: The Three-Tool Relationship
type: learning
topic: workflows
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/workflows
  - learning/obsidian-workflows
  - learning/ai-tools
---

# The Three-Tool Relationship

[[what-obsidian-is|Obsidian]], [[claude-code-overview|Claude Code]], and [[claude-cowork-overview|Claude Cowork]] form a complementary three-layer system over the same set of files. They're not competing — each serves a distinct role.

## The Three Layers

**Obsidian** is the durable knowledge layer. Your vault, your files, your structure, your thinking. It's where knowledge lives, rendered into something you can navigate, explore, and think with. It provides the [[core-obsidian-concepts|concepts]] — wikilinks, graph view, MOCs, Dataview — that turn markdown files into a living knowledge system.

**Cowork** is your everyday vault assistant. [[cowork-and-obsidian-patterns|Maintenance, queries, connection discovery, research synthesis, inbox processing]]. It's approachable, GUI-based, and designed for the kind of regular interaction that keeps a vault healthy and useful. Its unique capability for scheduled tasks means it can automate recurring maintenance.

**Claude Code** is your power tool for heavy transformation. [[claude-code-and-obsidian-patterns|Bulk generation from source material, scripted data processing, complex vault construction and restructuring]]. It's terminal-based and gives you the granular control needed for large-scale operations.

## How They Work Together

> [!info] The Shared Foundation
> All three tools operate on the same set of files. A note created by Claude Code is immediately visible in Obsidian and queryable by Cowork. A link suggested by Cowork enriches the graph that Obsidian renders. [[yaml-frontmatter-explained|Frontmatter]] added by any tool is available to all the others. There's no synchronisation or import/export — it's all the same folder of markdown files.

The [[the-claude-md-convention|CLAUDE.md convention]] ensures consistency across all interactions. Whether you're working in Claude Code or Cowork, the same conventions apply because they're both reading from the same instruction file.

## The Natural Workflow

A typical lifecycle might look like this:

1. **Construction** (Claude Code) — Generate initial vault structure from source material, with consistent frontmatter and wikilinks
2. **Exploration** (Obsidian) — Browse the graph, read notes, identify gaps, refine your understanding
3. **Maintenance** (Cowork) — Process inbox notes, discover missing connections, scheduled health checks
4. **Extension** (Either tool) — Add new source material, create synthesis notes, expand topic areas
5. **Repeat** — The vault grows and compounds over time

> [!tip] The Principle
> You design the system. Claude Code builds and maintains it at scale. Cowork helps you interact with it daily. Obsidian renders it into something you can think with. The knowledge is always yours — the tools just help you work with it more effectively.

See [[cowork-vs-claude-code|Cowork vs Claude Code]] for a detailed comparison of when to reach for each tool.
