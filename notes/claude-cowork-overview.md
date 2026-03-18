---
title: Claude Cowork Overview
type: learning
topic: cowork
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/cowork
  - learning/ai-tools
---

# Claude Cowork Overview

## What Cowork Is

Cowork is Anthropic's desktop-based agentic tool, built into the Claude Desktop app. It uses the same agentic architecture that powers [[claude-code-overview|Claude Code]], but accessible without opening a terminal. You point it at a folder on your computer, describe what you want done, and it plans and executes multi-step tasks autonomously — creating, editing, and organising files on your behalf.

Cowork launched as a research preview in January 2026 for Mac, followed by a Windows release in February 2026 with full feature parity. It's available on all paid Claude plans (Pro, Max, Team, Enterprise).

## Key Capabilities

- **Multi-step task execution** — Cowork breaks complex requests into subtasks and works through them, keeping you informed of progress.
- **Parallel workstreams** — For complex tasks, it can coordinate multiple sub-agents working simultaneously.
- **Global and folder instructions** — Set standing instructions that apply to all sessions, or folder-specific instructions that activate when working in a particular directory.
- **Plugins** — Customisable packages that bundle skills, connectors, and sub-agents for specific domains.
- **Scheduled tasks** — Using `/schedule`, you can set up tasks that run automatically. This is unique to Cowork and not available in Claude Code.
- **Connectors** — Integration with external services like Google Drive, Gmail, Asana, Notion, and more.
- **Claude in Chrome pairing** — When combined with Anthropic's browser agent, Cowork can perform tasks requiring web interaction.

> [!info] GUI-Based, Not Terminal-Based
> Cowork is designed for people who want agentic file operations without needing to work in a terminal. It provides the same fundamental capability — an AI agent operating on your local files — through an approachable desktop interface.

## The Relationship to Claude Code

Think of Cowork and [[claude-code-overview|Claude Code]] as complementary tools on a spectrum. Cowork is the approachable, GUI-based entry point for everyday knowledge work. Claude Code gives more granular control through shell commands and scripting. Many people use both — Cowork for day-to-day work, Claude Code for heavy construction. See [[cowork-vs-claude-code|Cowork vs Claude Code]] for a deeper comparison.
