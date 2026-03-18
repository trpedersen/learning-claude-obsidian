---
title: Claude Code Overview
type: learning
topic: claude-code
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/claude-code
  - learning/ai-tools
---

# Claude Code Overview

## What Claude Code Is

Claude Code is Anthropic's command-line agentic coding tool. You run it from a terminal, it gets full context of your project directory, and it can read, write, and modify files autonomously. It's not just a chat interface that produces code snippets — it operates directly on your filesystem, can run shell commands, and works iteratively toward a goal.

## The Key Difference: Filesystem Agency

The fundamental difference from chatting with Claude in a web interface is that Claude Code has *agency over your local files*. You can point it at a directory and say "refactor this module" or "generate markdown files from this specification" and it will:

1. Read the existing structure
2. Plan the work
3. Execute it — creating, editing, and organising files as needed

> [!info] Terminal-Based, Not Chat-Based
> Claude Code runs in your terminal, not in a browser. This gives it direct access to your filesystem, shell environment, and development tools. It's designed for people comfortable with command-line workflows.

## How It Differs from Web Chat

In the web interface, Claude produces text responses that you copy-paste into your project. With Claude Code, it *is* working in your project — reading files, understanding context, making changes, and verifying results. The feedback loop is much tighter and the scope of what it can accomplish in a single interaction is much larger.

## Why It Matters for Obsidian

Because [[what-obsidian-is|Obsidian]] vaults are just folders of markdown files, Claude Code can work with them natively — no API integration needed. You point Claude Code at your vault directory and it reads and writes the same `.md` files Obsidian renders. This makes Claude Code exceptionally powerful for [[claude-code-and-obsidian-patterns|bulk vault operations, transformation, and maintenance]].

## The Bigger Picture

Claude Code sits alongside [[claude-cowork-overview|Cowork]] as one of two agentic tools that can operate on your files. Where Claude Code provides power and granular control from the terminal, Cowork offers a more approachable GUI-based experience. Together with Obsidian, they form [[the-three-tool-relationship|a complementary three-layer system]].
