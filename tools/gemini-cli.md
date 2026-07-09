# Gemini CLI

Google's Gemini CLI is an open-source agentic coding tool built on Gemini 2.5 Pro. The headline feature is a 1 million token context window — the largest of any CLI tool in this category. That's not just a bigger number; it genuinely changes what's possible. You can hand it an entire large codebase, full documentation, test suites, and lengthy conversation history and it won't run out of context mid-task.

It's also free at fairly generous limits for personal use (as of 2026), which makes it worth knowing even if you use Claude Code or Cursor for most work.

---

## Installation

### Via npm (recommended)

```bash
npm install -g @google/gemini-cli
```

Verify:

```bash
gemini --version
```

### Via Homebrew (macOS)

```bash
brew install gemini-cli
```

### Authentication

For personal use, authenticate with your Google account:

```bash
gemini auth login
```

This opens a browser for OAuth. You get generous free tier limits under your Google account — no API key needed.

For API key authentication (CI, team setups, or if you've exceeded free tier):

```bash
export GEMINI_API_KEY=your-api-key
```

Get a key from [Google AI Studio](https://aistudio.google.com). API key auth bypasses free tier limits and charges your account.

### First session

```bash
cd your-project
gemini
```

You're in an interactive prompt. Type your task. It'll start reading files and working.

---

## `GEMINI.md` — your project brief

Same concept as Claude Code's `CLAUDE.md`. Create a `GEMINI.md` file in your project root and Gemini CLI reads it at the start of every session.

```bash
touch GEMINI.md
```

The content structure is identical to what works in `CLAUDE.md`:

- What the project is
- Stack and versions
- Directory layout
- Development commands (run, test, lint, build)
- Coding conventions
- Explicit don'ts

One difference worth noting: because Gemini CLI has a much larger context window, it's less critical to keep `GEMINI.md` lean. It can handle a longer brief without the context cost hurting you. That said, keeping it focused still produces better results — the model pays more attention to specific, concrete instructions than long generic ones.

If you're using both Claude Code and Gemini CLI on the same project, you can maintain a single source of truth:

```bash
# Symlink so they both read the same file
ln -s CLAUDE.md GEMINI.md
```

Or keep them separate if the tools have meaningfully different needs.

### Example GEMINI.md

```markdown
# invoice-parser — PDF invoice extraction service

Extracts structured data from PDF invoices using vision models + regex fallback.
Input: PDF files. Output: JSON with line items, totals, vendor info, dates.

## Stack
- Python 3.12
- FastAPI for the HTTP API
- PyMuPDF (fitz) for PDF processing
- Google Cloud Vision API for OCR
- Pydantic v2 for all data models
- pytest for tests

## Structure
src/
  api/        # FastAPI routes
  extractors/ # PDF parsing logic (vision.py, regex.py, merger.py)
  models/     # Pydantic schemas
  utils/      # Shared helpers
tests/        # mirrors src/ structure

## Commands
pip install -e ".[dev]"                        # install with dev deps
pytest                                          # run all tests
pytest -k "test_vision"                         # run specific tests
uvicorn src.api.main:app --reload               # run dev server

## Conventions
- All extractors implement the BaseExtractor protocol in src/extractors/base.py
- New extractors go in src/extractors/, registered in src/extractors/__init__.py
- Vision API calls go through src/utils/vision_client.py — never call the API directly
- All amounts are Decimal, not float — rounding matters here

## Don't
- Don't add dependencies without noting them — the Docker image size is a concern
- Don't change the output schema without updating tests/fixtures/
- Don't call Google Cloud Vision directly outside vision_client.py
```

---

## Sandbox mode — what it does and when it helps

Gemini CLI's sandbox mode runs the agent in an isolated environment — a container with restricted network access and filesystem scope. The agent can still read and write files in your project, but it can't make arbitrary network requests, install system packages, or do things that would affect your broader system.

Enable it:

```bash
gemini --sandbox
```

### What sandbox actually restricts

- Outbound network calls (except to Google's APIs for the model itself)
- System-level package installation
- Access to files outside the project directory
- Certain shell commands depending on the sandbox configuration

### When sandbox helps

**Unfamiliar codebases.** If you're running Gemini CLI on a repo you didn't write — open source you're contributing to, a client's codebase, something you just cloned — sandbox prevents the agent from doing something unexpected to your system.

**Security-sensitive work.** If your project deals with credentials, keys, or PII, sandbox prevents the agent from inadvertently exfiltrating anything via a network call.

**Team environments.** When multiple people might be using the CLI on shared infrastructure, sandbox keeps sessions contained.

### When sandbox gets in the way

**Normal development work on your own projects.** If you trust the project and trust the agent's plan, sandbox adds overhead and blocks useful behaviors like fetching documentation from the web.

**Tasks that need network access.** If you want the agent to look up current API docs, test an endpoint, or clone a dependency, sandbox will block it.

The practical default: run without sandbox on your own projects where you're watching. Enable it when running on unfamiliar codebases or in automated pipelines on shared infrastructure.

---

## MCP tool integration

Gemini CLI has solid MCP support — you can connect external tools and data sources the same way Claude Code does.

### Adding a server

```bash
gemini mcp add <name> <command>
```

Example — adding a Postgres server:

```bash
gemini mcp add db npx @modelcontextprotocol/server-postgres postgresql://localhost/mydb
```

Adding a filesystem server for your docs:

```bash
gemini mcp add docs npx @modelcontextprotocol/server-filesystem /path/to/docs
```

### List and remove servers

```bash
gemini mcp list
gemini mcp remove <name>
```

### MCP servers that work well with Gemini CLI

**`@modelcontextprotocol/server-filesystem`** — the most straightforward one. Point it at a directory (your docs, a reference codebase, an API spec folder) and the agent can read from it without those files being in your project.

**`@modelcontextprotocol/server-postgres`** — database access. Gemini CLI's large context window means it can read your full schema + existing queries + your request and reason about them together. A 50-table schema fits comfortably.

**`@modelcontextprotocol/server-github`** — GitHub integration for issue-driven work. "Fix the bug described in issue #82" becomes a real workflow.

**`@modelcontextprotocol/server-brave-search`** — web search. Useful when you want the agent to look up current library behavior, check documentation, or find examples.

Because of the large context window, Gemini CLI handles MCP results that would overflow other tools. Pull in a large GitHub issue thread, a full database schema, or pages of documentation — it fits.

---

## Strengths vs Claude Code vs Cursor

### Where Gemini CLI is stronger

**Context volume.** 1M tokens is real. You can load an entire large monorepo. You can paste 200 pages of documentation. You can give it a year of commit history. Nothing else comes close for raw context capacity.

**Large codebase audits.** "Read the entire codebase and tell me where the security assumptions are." "Find all the places we're doing X the wrong way." These broad sweeps work better when the model can actually see everything.

**Onboarding to unfamiliar code.** Drop an unfamiliar codebase into context and ask "explain how this works, what are the main components, what are the non-obvious architectural decisions." The breadth of context produces better answers.

**Free tier generosity.** For solo developers and hobbyists, the free usage is more generous than comparable Claude Code usage.

**Google ecosystem integration.** If you're working on GCP projects, Cloud Functions, Firebase, or other Google services, the model has better inherent familiarity with those APIs and best practices.

### Where Claude Code is stronger

**Task execution quality.** On complex, multi-step implementation tasks, Claude Code tends to produce code that needs less revision. The reasoning before action is more thorough.

**Agentic reliability.** For long autonomous runs, Claude Code is less likely to go off the rails. It's better at staying on plan.

**Following specific instructions.** Claude models are notably good at following detailed, constrained instructions. When your `CLAUDE.md` has specific rules, they stick better.

**Sub-agent parallelism.** Claude Code's parallel task execution is more mature.

### Where Cursor is stronger

**In-editor speed.** For active development where you want tight, fast feedback, Cursor's inline edit loop beats any CLI tool.

**Tab completion.** Cursor's context-aware completion is faster for routine coding than either CLI tool.

**Diff review UX.** Reviewing AI-generated changes is much better in an editor with side-by-side diff view.

---

## Best use cases: where Gemini CLI shines

### 1. Codebase-wide understanding

You inherited a large, unfamiliar codebase. Use Gemini CLI to actually understand it before touching anything.

```
Read the entire src/ directory. Give me:
1. A high-level architecture summary
2. The main data models and their relationships
3. The request lifecycle for a typical API call
4. Any patterns that look non-obvious or that I should know before making changes
```

With 1M context, it can actually read the whole thing. With smaller-context tools, you'd have to guide it through sections.

### 2. Cross-cutting audits

Find all instances of a pattern across a large codebase:

```
Read all files in src/. Find every place we're making a database call without 
a transaction wrapper. List the file, line number, and what the call is doing.
```

Or security-style:

```
Read the entire API codebase. Find:
1. Any endpoint that doesn't check authentication
2. Any place user input touches a SQL query without parameterization
3. Any hardcoded credentials or secrets
```

### 3. Documentation generation

Gemini CLI can read your whole codebase and generate meaningful documentation — not the hollow kind that just describes function signatures, but documentation that explains how components fit together.

```
Read all of src/. Write a developer guide that explains:
- How to add a new API endpoint
- How to add a new background job
- How the authentication flow works end-to-end
- Common gotchas we've found in the codebase

Target audience: a new engineer joining the team.
```

### 4. Migration planning

Before touching anything, use Gemini CLI to assess the blast radius:

```
We want to migrate from Moment.js to date-fns.
Read the entire codebase.
Tell me:
1. Every file that imports from moment
2. Every Moment.js function we're using and its date-fns equivalent
3. Any usage patterns that don't have a direct equivalent
4. Your suggested migration order (which files to do first)
```

### 5. Test coverage analysis

```
Read src/ and tests/.
Tell me which source files have no test coverage, which have partial coverage, 
and which are well-covered.
Then write tests for the three most important untested functions.
```

### 6. Large context Q&A in sessions

When you're actively working and want to ask questions about a large system:

```bash
gemini
> @src/ @docs/ what's the correct way to add a new payment method to this system?
```

The `@` syntax lets you reference files and directories. With 1M context, referencing entire directories is actually practical.

---

## Practical tips

**Load context explicitly at the start.** Don't make the agent discover your codebase piece by piece. Start with:

```
Read @src/ and @GEMINI.md before we start. Then tell me what you see so I can confirm your understanding.
```

**Use it for planning even if you implement elsewhere.** Gemini CLI is good for the "figure out what we need to do" phase. Once you have a plan, implement it in Cursor or Claude Code if those are your preferred tools for execution.

**Combine with grep results.** If you've found something with ripgrep that you want the agent to understand in context, pipe the results:

```bash
rg "useSelector" --json | gemini -p "What Redux state are we using most? Where is the most complex state selection happening?"
```

**Free tier usage.** The free tier uses Gemini 2.5 Pro with rate limits. If you hit limits mid-session, you'll see a rate limit message. Wait a minute and continue, or add an API key to bypass limits.

**Don't use it for small, focused tasks.** The 1M context window is a strength for broad work. For a focused two-file edit, it's overkill — Cursor inline edit or a targeted Claude Code session is faster.

---

## Quick reference

```bash
# Install
npm install -g @google/gemini-cli

# Start session
gemini

# Start with sandbox
gemini --sandbox

# Non-interactive
gemini -p "your prompt"

# Authentication
gemini auth login         # personal account
export GEMINI_API_KEY=... # API key

# MCP
gemini mcp add <name> <command>
gemini mcp list
gemini mcp remove <name>

# In-session
/help      # commands
/clear     # fresh context
/compact   # compress context
/model     # switch model
```
