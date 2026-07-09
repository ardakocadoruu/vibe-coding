# Context Files

Context files are the single highest-leverage thing you can add to an AI-assisted workflow. They're the difference between AI that feels like a capable new hire and AI that feels like a confused intern asking you the same questions every day.

---

## What is a context file?

A context file is a document you write once that tells the AI:

- What this project is
- How this project is structured
- What conventions to follow
- What NOT to do (most important)
- What commands to run

Different tools read different filenames:

| File | Read by |
|------|---------|
| `CLAUDE.md` | Claude (claude.ai, Claude Code, API) |
| `AGENTS.md` | Claude Code subagents, multi-agent frameworks |
| `.cursorrules` | Cursor IDE |
| `.github/copilot-instructions.md` | GitHub Copilot |

The content is similar across all of them. The audience differs.

---

## Why they matter

Without a context file, every session starts from zero. The AI doesn't know your naming conventions, your preferred error handling style, your test framework, or the three things that always break when someone "helps."

With a well-written context file, you get consistent, on-convention output from the first message. The AI knows what it's working with.

One afternoon of writing pays forward every session that follows.

---

## What to put in a context file

The most common mistake is making context files too long and too abstract. A 2,000-word context file that reads like a company wiki gets ignored (by the AI and by you).

Good context files are:

- **Specific** — "We use `zod` for all runtime validation" beats "We follow best practices"
- **Opinionated** — Tell the AI what you actually want, not what sounds reasonable
- **Constraint-forward** — The "What NOT to do" section is more valuable than anything else
- **Maintainable** — If it's a chore to update, you won't update it, and it'll drift into lies

---

## Files in this directory

| File | What's in it |
|------|-------------|
| [`CLAUDE.md.template`](./CLAUDE.md.template) | Template for Claude context files, with two complete examples |
| [`AGENTS.md.template`](./AGENTS.md.template) | Template for multi-agent workflows and Claude Code subagents |
| [`.cursorrules.template`](./.cursorrules.template) | Template for Cursor IDE rules, with three project-type examples |

Each template is annotated with comments explaining why each section exists. Comments use `<!-- WHY: ... -->` markers so you can strip them when you copy the template into your project.