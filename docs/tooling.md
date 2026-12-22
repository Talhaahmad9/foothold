# Tools, plugins and token habits

Checked on 22 December 2026. Tick what is installed. What was already in VS Code was not visible when this was written.

## Install once

- [ ] Node 22.12 or newer. Vitest 5 needs it.
- [ ] Python 3.8 or newer, only for `security-guidance`.
- [ ] `npm install -g typescript-language-server typescript`, for `typescript-lsp`.

## Plugins

In the Claude Code panel, type `/plugins`. If the list is empty, add `anthropics/claude-plugins-official` on the Marketplaces tab. Choose "Install for you".

| Plugin | Use | Why | Cost |
| --- | --- | --- | --- |
| `typescript-lsp` | Now | Jumps to definitions and reports type errors, so Claude opens fewer files | Lowers use |
| `security-guidance` | Now | Warns on risky edits, and reviews changes and commits | Uses extra tokens. Its model reviews use the newest Opus by default. Set `SECURITY_REVIEW_MODEL` to a cheaper model if it eats your limit |
| `frontend-design` | From step 6 | Steers away from generic AI design | Small. Our `ui` skill wins where they disagree, because this is a work tool |
| `claude-md-management` | Monthly | Checks that `CLAUDE.md` is still short and true | Only when used |

All four are published by Anthropic in its official marketplace.

**Skip for now**

- `superpowers`, `feature-dev` and `code-review` start several agents. That costs more and hides the steps you want to learn.
- `supabase` gives Claude direct access to the real database. Migrations are safer and teach more.
- `context7` fetches library docs. Next.js already ships its docs inside `node_modules`, so try that first.

A plugin can run code on your computer. Install only from sources you trust, and remove what you stop using.

## Built in, no plugin needed

- `/code-review low` at the end of a stage. `/security-review` before anything goes online.
- Output styles: this repo uses Explanatory, which adds short notes on why. Switch to Learning for more practice, or Concise when you already know the topic. The first two write more, so they use more tokens.

## Settings that are yours to make

- New chats in recent versions start in auto mode, which edits without asking. To see each edit first, set `claudeCode.initialPermissionMode` to `manual` in your VS Code user settings. A repo cannot set this for you.
- Use plan mode for any step that touches more than three files.

## Saving tokens without losing quality

1. Run `/clear` after every step. Old chat is sent again with each message, so this saves the most.
2. Name the file and the goal: "add a unique rule to companies in `src/db/schema.ts`", not "improve the database".
3. Use Sonnet for steps the plan marks "light", and Opus for the rest.
4. Lower the effort with `/effort` for small edits.
5. Press Escape as soon as it goes the wrong way, then `/rewind`.
6. Run one test file while working, and `npm run check` once at the end.
7. Check `/usage` weekly. It names what is using your limit.

Sources: [costs](https://code.claude.com/docs/en/costs), [plugins](https://code.claude.com/docs/en/plugins/install), [output styles](https://code.claude.com/docs/en/output-styles), [VS Code settings](https://code.claude.com/docs/en/vs-code-settings), [marketplace](https://github.com/anthropics/claude-plugins-official).
