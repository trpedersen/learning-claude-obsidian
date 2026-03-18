---
title: Editing and Viewing Notes in Obsidian — A Developer's Primer
type: learning
topic: obsidian
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/obsidian
  - learning/editing
  - learning/101
---

# Editing and Viewing Notes in Obsidian — A Developer's Primer

If you're coming from a conventional markdown editor, Obsidian will feel immediately familiar and subtly different. The file format is the same. The keyboard muscle memory mostly transfers. But Obsidian makes some opinionated choices that are worth understanding upfront.

## Autosave Is the Only Save

There is no save button. No Ctrl+S. No "unsaved changes" indicator. Obsidian writes to the `.md` file on disk continuously as you type. What you see in the editor is what's on the filesystem, always. This matters for [[managing-obsidian-vaults-with-git|Git workflows]] — when you commit, the file already reflects your latest keystrokes.

It also means external tools that modify the same file (like [[claude-code-overview|Claude Code]] or [[claude-cowork-overview|Cowork]]) see their changes reflected in Obsidian immediately, and vice versa.

## Live Preview vs Source Mode vs Reading Mode

Most markdown editors give you two views: raw source on one side, rendered preview on the other. Obsidian takes a different approach with three modes:

**Live Preview** (the default) is something you won't have encountered elsewhere. You edit in what looks like a rendered view — headings are large, bold text is bold, links are clickable — but when your cursor lands on a line, it reveals the raw markdown syntax for that line only. Move your cursor away and it re-renders. It's editing and previewing simultaneously in one pane, which takes about ten minutes to get used to and then feels completely natural.

**Source Mode** is the raw markdown view you're accustomed to. All syntax visible, no rendering. Some people prefer this permanently; others switch into it when they need to see exactly what's going on with a tricky block of formatting or [[yaml-frontmatter-explained|frontmatter]].

**Reading Mode** is a fully rendered, non-editable view. Useful when you're reviewing a note or following links rather than writing.

> [!tip] Switching modes
> Toggle between Live Preview and Source Mode via the menu or `Ctrl/Cmd + E` to flip between editing and reading mode. You can set your default in Settings > Editor.

## Wikilinks Are First-Class

In a standard markdown editor, `[[some text]]` is just literal characters. In Obsidian, it's a live link to another note in your vault. As you type `[[`, Obsidian pops up an autocomplete menu showing all notes in your vault, filtered as you continue typing. This is the core interaction that makes Obsidian different from a general-purpose editor — linking isn't an afterthought, it's the primary way you build structure.

If you link to a note that doesn't exist yet, Obsidian shows it as a greyed-out link. Click it and Obsidian creates the note for you. This is a powerful habit: link freely as you write, and let the vault fill in over time. You don't need to create all the destination notes upfront.

> [!info] Backlinks
> Every note has a backlinks panel (toggle it in the right sidebar) that shows all other notes linking *to* this one. You never need to create bidirectional links manually — if Note A links to Note B, Note B's backlinks panel automatically shows Note A.

## The Sidebar and Navigation

The left sidebar gives you a file explorer (your vault folder tree), a search panel, and a bookmarks panel. The right sidebar typically shows backlinks, an outline of the current note's headings, and optionally a tag pane or graph view.

Navigation feels more like a wiki than a file editor. You click links to move between notes, use `Ctrl/Cmd + O` to quick-open any note by name (similar to a file switcher in a code editor), and `Ctrl/Cmd + Shift + F` for vault-wide search.

> [!tip] Quick switcher
> `Ctrl/Cmd + O` is the command you'll use most. It's the equivalent of a fuzzy file finder — start typing any part of a note's title and it narrows instantly.

## The Graph View

This has no equivalent in a conventional editor. Graph view renders your entire vault as a network diagram — each note is a node, each link is an edge. It's visually striking but also genuinely useful: you can spot clusters of heavily interconnected notes, identify orphans with no links, and get a spatial sense of how your knowledge is structured.

There's also a local graph view that shows only the immediate neighbourhood of the current note — its direct links and their links. This is more practical for day-to-day use than the full vault graph.

## Panes, Tabs, and Splits

Obsidian supports multiple panes side by side, tabbed editing, and split views (horizontal and vertical). You can have a note open for editing on the left and its graph view or backlinks on the right. Or two notes side by side for comparison. The pane model is flexible but simpler than what you'd find in a full IDE — there's no concept of workspaces or saved layouts out of the box, though plugins add this.

## Command Palette

`Ctrl/Cmd + P` opens the command palette — a searchable list of every available action, including those added by plugins. This will feel instantly familiar from any modern code editor. If you're unsure how to do something, the command palette is the first place to look.

## What Obsidian Doesn't Do (Out of the Box)

A few things you might reach for and not find immediately:

- **No integrated terminal.** Obsidian is a knowledge tool, not a development environment. You run Claude Code from a separate terminal. (There are community plugins that embed a terminal, but it's not a core feature.)
- **No Git integration built in.** Version control is external. The community Obsidian Git plugin adds commit/push/pull from within Obsidian, but many developers just use the terminal or a Git GUI alongside.
- **No syntax highlighting for code blocks in edit mode.** Code blocks render with highlighting in Reading Mode and Live Preview, but Source Mode shows them as plain text. This is fine for notes that *contain* code snippets but would be frustrating if you were trying to *write* code here — which isn't really the intended use.
- **No multi-cursor editing.** If you rely on this heavily for text manipulation, you'll notice its absence.

## The Mental Shift

The biggest adjustment isn't technical — it's intentional. In a code editor, you're working on discrete files that belong to a project with a defined scope. In Obsidian, you're building an accumulating, interconnected knowledge base where the value compounds over time. The files aren't deliverables; they're your thinking made durable. The way you name things, the links you create, the [[yaml-frontmatter-explained|frontmatter]] you add — these are investments in your future ability to find and connect ideas.

Once that shift clicks, the editing mechanics become second nature very quickly.