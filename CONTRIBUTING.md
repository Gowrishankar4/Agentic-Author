# Contributing

## Most wanted
1. **Genre notes** — what a genre's readers expect (structure, length, tropes to use well), added to the fiction or nonfiction reference.
2. **Interview options** — better default options for a genre or kind of book.
3. **Editor's checklists** — checks an experienced editor would add.
4. **Examples** — short, fully fictional example Book Briefs and pieces in `examples/`.

## Rules
- The author approves every piece. Do not add any path that writes into the book without approval.
- Every question stays click-to-answer, with "Other — type your own".
- Inside `plugins/agentic-author/`: no code blocks, links, scripts or install steps (the Claude directory's automatic check refuses them). Put examples and links in this README or `examples/`.
- `SKILL.md` stays under 500 lines; detail goes in `references/`. Frontmatter keys are only `name` and `description`.
- No real people's private details, and no copied text from published works.

Bump `version` in `plugins/agentic-author/.claude-plugin/plugin.json` and add a CHANGELOG entry for behaviour changes.
