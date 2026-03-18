---
title: Managing Obsidian Vaults with Git
type: learning
topic: workflows
created: 2026-03-18
status: initial
source: Claude conversation - Learning Obsidian and Claude Tools
tags:
  - learning/git
  - learning/obsidian
  - learning/workflows
  - learning/claude-code
---

# Managing Obsidian Vaults with Git

An Obsidian vault is just a folder of text files — the ideal shape for version control. A `git init` in your vault root and you're running. This is a well-established pattern among developers using Obsidian.

## Why It Matters

The primary benefits are:

- **Safety net for AI agents.** When you give [[claude-code-overview|Claude Code]] or [[claude-code-overview|Claude Cowork]] write access to hundreds of interlinked files, the ability to `git diff` what changed, review the delta, and `git revert` if something went wrong is basic risk management. This is especially true for destructive operations like vault refactoring, bulk [[yaml-frontmatter-explained|frontmatter]] updates, or folder restructuring.
- **Backup and portability.** Push to a private GitHub repo and your vault is backed up off-machine. Clone it onto another device and you have multi-device access without paying for Obsidian Sync.
- **Distribution.** A mature vault can be shared via cloning — useful for team knowledge bases, shared runbooks, or template vaults others can start from.
- **Vault archaeology.** Git history gives you a timeline of how your thinking evolved — what a note said three months ago, when links were added, how concepts developed over time.

## Practical Setup

### .gitignore
```
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/cache
.trash/
```

> [!tip] Plugin configs
> Some people keep `.obsidian/plugins/` and `.obsidian/snippets/` in the repo so plugin configuration is versioned and portable. Others gitignore the entire `.obsidian/` folder and treat the vault as pure content. Either approach works.

### The Claude Code Safety Workflow

A practical discipline for AI-assisted vault sessions:
```bash
# Before any Claude Code session
cd ~/vaults/learning-obsidian
git add -A && git commit -m "pre-session snapshot"

# Run Claude Code, let it do its work

# After the session, review what changed
git diff --stat
git diff  # inspect specific changes

# If happy
git add -A && git commit -m "CC: built initial vault from conversation export"

# If not happy
git checkout .  # discard everything
# or selectively revert specific files
```

> [!tip] Automate the snapshot
> You can codify this in your [[the-claude-md-convention|CLAUDE.md]] — instruct Claude Code to run `git add -A && git commit -m "pre-CC snapshot"` as its first action in any session.

## Sync as an Alternative to Obsidian Sync

Using Git for multi-device sync works but is explicit commit-and-pull rather than real-time. The trade-off is that you need to remember to commit and push, and merge conflicts are possible if you edit on two devices without syncing. In practice, markdown merge conflicts are trivial to resolve compared to code conflicts.

## Sensitive Vaults

For work vaults containing client-specific information, use a private repo at minimum. Consider whether your employer's obligations permit pushing to a cloud-hosted repo at all — a self-hosted Gitea instance is the usual answer for highly sensitive content.

## Attachments: The One Friction Point

If your vault accumulates images, PDFs, or other binary files, repo size can grow fast. Standard solutions:

- Gitignore the attachments folder and back up separately
- Use Git LFS for large files
- Keep attachments minimal and link to external sources

For a text-heavy learning vault this is rarely an issue.

## Bottom Line

For a developer, not putting your vault in Git is leaving free value on the table. The setup cost is five minutes and a `.gitignore` file. Combined with [[claude-code-and-obsidian-patterns|Claude Code workflows]], it gives you the confidence to let an AI agent operate freely on your vault knowing you can always roll back.