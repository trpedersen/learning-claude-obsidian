---
title: Cowork and Obsidian Patterns
type: learning
topic: cowork
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/cowork
  - learning/workflows
  - learning/obsidian-workflows
---

# Cowork and Obsidian Patterns

[[claude-cowork-overview|Cowork]] brings a different flavour of agentic interaction to [[what-obsidian-is|Obsidian]] vaults compared to [[claude-code-and-obsidian-patterns|Claude Code patterns]]. Where Claude Code excels at heavy transformation, Cowork shines at everyday vault interaction, maintenance, and knowledge discovery.

## Vault Interrogation

Point Cowork at your vault and ask questions about your own knowledge base. "What topics do I write about most?", "Find all notes mentioning Power BI and summarise the key insights", "What connections exist between my ADO notes and my Power Platform notes?" Cowork reads your files and provides answers grounded in your actual content.

## Connection Discovery

Cowork can review your notes and suggest links you missed — creating a suggestions note with proposed `[[wikilinks]]` for you to review and apply. This is particularly valuable as a vault grows, since it's easy to write a new note without realising it relates to something you wrote months ago.

> [!tip] Let Cowork Find the Links You Missed
> As your vault grows, you'll inevitably write notes that relate to existing content without realising it. Periodic connection discovery is one of the highest-value things Cowork can do for vault health.

## Inbox Processing

A common Obsidian pattern is having an "Inbox" folder for quick captures — rough notes, ideas, links you want to process later. Cowork can process these in bulk: adding [[yaml-frontmatter-explained|frontmatter]], applying tags, moving notes to the right folders, and adding links to related existing notes.

## Research Synthesis

Tell Cowork you're starting a new piece of work and ask it to search your vault for everything relevant, then create a synthesis note with an organised outline and citations back to source notes. This is where the accumulated value of a well-linked vault pays off — Cowork can surface connections across your knowledge base that would take significant time to find manually.

## Scheduled Maintenance

This is unique to Cowork — not available in [[claude-code-overview|Claude Code]]. You can set up recurring tasks to review your vault for orphan notes, inconsistent tags, or missing frontmatter, generating a maintenance report periodically.

> [!example] Weekly Vault Health Check
> Schedule a weekly task that scans for notes missing required frontmatter fields, identifies orphan notes with no links, and flags inconsistent tag usage — producing a report you can review each Monday.

## The Pattern

All of these patterns share a common quality: they treat your vault as a living system that benefits from regular attention and care. Cowork makes that maintenance approachable enough to actually happen, which is where [[the-three-tool-relationship|the three-tool relationship]] delivers its greatest value.
