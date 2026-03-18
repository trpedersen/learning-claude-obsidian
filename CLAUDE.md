# Vault Conventions — Learning Obsidian and Claude Tools

This is an Obsidian vault containing learning notes about Obsidian, Claude Code, and Claude Cowork. Follow these conventions when creating or editing notes.

## Frontmatter (mandatory on every note)

```yaml
---
title: [descriptive title]
type: learning
topic: [one of: obsidian, claude-code, cowork, frontmatter, workflows]
created: YYYY-MM-DD
status: [one of: initial, revised, complete]
source: [where the information came from]
tags:
  - [use format: learning/subtopic]
---
```

## File and Folder Structure

- Notes go in `/notes/`
- MOC (Map of Content) files go in the vault root, prefixed with `MOC -`
- This CLAUDE.md stays in the vault root
- Use kebab-case filenames (e.g., `what-obsidian-solves.md`)

## Linking

- Use `[[wikilinks]]` between notes wherever one topic references another
- Prefer descriptive link text where helpful: `[[yaml-frontmatter|YAML frontmatter]]`
- Do NOT use markdown-style links `[text](url)` for internal vault links

## Formatting

- Use callout blocks (`> [!tip]`, `> [!example]`, `> [!info]`) for practical tips, examples, and key insights
- Include code blocks for any YAML or configuration examples
- Keep a conversational, explanatory tone — these are learning notes, not dry reference docs
- Use headings (`##`, `###`) to structure notes but avoid going deeper than `###`

## Tags

- Always use the `learning/` prefix (e.g., `learning/obsidian-basics`, `learning/workflows`)
- Tags go in the frontmatter `tags` list, not inline in the note body

## When Adding New Notes

1. Create the file in `/notes/` with kebab-case naming
2. Add full frontmatter with all required fields
3. Add `[[wikilinks]]` to related existing notes
4. Update the relevant MOC file to include the new note
5. Ensure at least one other note links back to the new note (no orphans)
