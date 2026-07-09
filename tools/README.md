# Tools

The tool you pick shapes the entire session. It determines how much context you can hold, how fast you iterate, whether you're fighting the AI or flowing with it. This section is a practitioner's guide — not a marketing page.

## Why tool choice actually matters

Every AI coding tool has a different mental model of what "helping" looks like. Cursor assumes you want to stay in your editor, move fast, and keep your hands on the wheel. Claude Code assumes you want to delegate whole tasks and come back when they're done. Gemini CLI sits somewhere in between, with a bias toward broad file-system awareness.

Picking the wrong tool for a job doesn't just make you slower — it makes the AI less effective. A model fighting a tool's constraints produces worse output than the same model in a context it was designed for.

## The tools covered here

| Tool | Best for | Guide |
|------|----------|-------|
| Cursor | In-editor flow, fast iteration, inline edits | [cursor.md](./cursor.md) |
| Claude Code | Autonomous tasks, refactoring, agentic runs | [claude-code.md](./claude-code.md) |
| Gemini CLI | Large context sweeps, Google ecosystem, MCP | [gemini-cli.md](./gemini-cli.md) |
| Comparison | Picking the right tool, cost breakdown | [comparison.md](./comparison.md) |

## How to pick the right tool

Ask yourself three questions before starting a session:

**1. Do I need to stay in the editor?**
If you're in active development — adding a feature, debugging, working through a specific file — stay in Cursor. The inline edit loop is faster than anything else. You want to see the diff happen in real time, accept or reject it, and keep moving.

**2. Am I delegating a whole task?**
If you can write a clear task description and walk away, Claude Code is the right choice. It'll read files, write code, run tests, fix failures, and come back with a result. The quality of the output depends almost entirely on how well you write your `CLAUDE.md` and your task prompt.

**3. Do I need to sweep a large codebase?**
Gemini CLI's 1M token context window means you can throw an entire monorepo at it and ask questions. That's genuinely useful for audits, onboarding to an unfamiliar codebase, or finding all the places something is used.

## How to combine tools effectively

These tools aren't mutually exclusive. Most experienced developers use two or three in the same workflow:

**The standard combo:** Plan in Claude Code (or chat), implement in Cursor.

Write out what you want to build, use Claude Code to scaffold the structure and write the boring parts, then switch to Cursor to do the detailed, iterative work where you want tight feedback.

**The sweep-then-implement pattern:** Use Gemini CLI to audit or understand a large codebase. Take the findings. Use Cursor or Claude Code to implement the changes.

**The parallel pattern:** Run a long Claude Code agentic session in the background while you work on something else in Cursor. When Claude Code finishes, review the diff in your editor.

The key constraint: don't run two agentic sessions on the same files at the same time. You'll get conflicts and one session will clobber the other's work.

## General principles

**Give context first.** Every tool works better when it understands what it's working in. Write a `CLAUDE.md`, set up `.cursorrules`, or give a clear project description before asking for anything.

**Small tasks beat large tasks.** The more specific your request, the better the output. "Refactor my entire codebase" produces something you'll spend an hour cleaning up. "Extract this function into its own module and update the three call sites" produces something you can ship.

**Review everything.** The tools are fast. That's the point. But fast means you need to stay in the loop — AI-generated code has a specific flavor of bug that's easy to miss if you just accept diffs without reading them. The ones that hurt are the subtle semantic errors: code that compiles, passes tests, and does the wrong thing.

**Trust your instincts when something feels off.** If an agentic run is going in a direction that doesn't feel right, stop it. Recovering from a bad agentic run takes longer than starting over with a better prompt.

## What's not covered here

- GitHub Copilot — it's a tab-completion tool, not an agentic one. It lives in a different category.
- ChatGPT / Claude.ai web — useful for thinking through problems, not for actually writing code in a workflow.
- Self-hosted models — if you're running Ollama or similar, the workflows are different enough that they deserve their own guide.

Start with the [comparison guide](./comparison.md) if you're not sure where to begin.

## Setting up your own `.cursorrules` / `CLAUDE.md` / `GEMINI.md`

The single best thing you can do before starting a project with any of these tools is write your project context file. Here's a minimal template that works across all three tools:

```markdown
# [Project name] — [one-line description]

[Two to four sentences: what it does, who uses it, any important constraints.]

## Stack
- [Language + version]
- [Framework + version]
- [Database / key dependencies]

## Structure
[key directories and what they contain]

## Commands
[run]: ...
[test]: ...
[lint]: ...

## Conventions
- [Most important style rule]
- [Error handling pattern]
- [Testing expectations]

## Don't
- [Most important constraint]
- [Second most important constraint]
```

Fill it in, put it in your repo root, commit it. Takes 20 minutes. Worth it every session.

## How this section is organized

Each tool guide is structured the same way:
1. Installation and initial setup
2. The project config file (`.cursorrules` / `CLAUDE.md` / `GEMINI.md`) with complete examples
3. Core workflows and how to run them
4. Common mistakes and failure modes
5. Where the tool falls short
6. A real end-to-end example

Read the guide for the tool you're starting with. Skim the others to understand when to switch.
