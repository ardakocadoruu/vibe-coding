# Claude Code

Claude Code is Anthropic's CLI for agentic coding. You give it a task, it reads your codebase, writes code, runs commands, fixes errors, and comes back with a result. The difference from a chatbot is that it actually executes — it's not suggesting what you might do, it's doing it.

This guide assumes you want to actually use it effectively, not just get it running.

---

## Installation and authentication

### Install

```bash
npm install -g @anthropic-ai/claude-code
```

You need Node 18+. Check with `node --version`. If you're on an older version, use `nvm` or `fnm` to update.

Verify the install:

```bash
claude --version
```

### Authenticate

```bash
claude
```

On first run, it'll open a browser for OAuth. Sign in with your Anthropic account. If you're using an API key directly (for CI or team setups):

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

Put it in `.env` or your shell profile if you want it to persist.

### First run

```bash
cd your-project
claude
```

You're in an interactive session. Type a task, hit Enter. The complexity is in what you give it to work with — which is what the rest of this guide covers.

---

## `CLAUDE.md` — the most important file you'll write

Before you do anything else with Claude Code on a real project, write a `CLAUDE.md` file in your project root.

This file is automatically read at the start of every session. Claude Code uses it as its working context — the "what is this project, what are the rules, what do I need to know" brief. A good `CLAUDE.md` is the difference between an agent that gets things right on the first pass and one that produces something you have to rewrite.

### What to put in it

**Project overview.** One paragraph: what this thing is, what it does, who uses it. "A B2B SaaS for construction project management" is useful. "A web application" is not.

**Stack and versions.** List the actual technologies and versions. The model needs to know whether to use Python 3.9 syntax or 3.12, whether you're on React 17 or 18, whether it's SQLAlchemy 1.4 or 2.0 (the API is different). Guessing gets things wrong.

**Project structure.** Where things live. `src/`, `tests/`, `scripts/`, what's in each. For a monorepo, map the packages and what each one owns.

**Development commands.** How to run the project, run tests, run linting, build. These should be copy-paste ready. Claude Code runs these commands to verify its work — if the commands are wrong or missing, it can't self-check.

**Coding conventions.** The things you'd tell a new engineer on day one. Framework-specific patterns, error handling style, what to avoid.

**What NOT to do.** This is as important as what to do. Explicit "don't"s prevent the most common mistakes. "Don't use raw SQL outside repositories." "Don't add new npm dependencies without noting it." "Don't change the public API surface without discussing it first."

**Known quirks.** Anything weird about the project that isn't obvious. "The staging database URL has to be set manually before running migrations." "Tests must run in band — there's a known issue with the test database." "The build script is slow, don't run it just to check syntax."

### What not to put in it

- **Personality prompts.** "You are an expert engineer who cares about code quality." Wasted tokens that don't change behavior.
- **Generic best practices.** "Write clean, readable code." If it's not specific to your project, skip it.
- **Outdated information.** A stale `CLAUDE.md` is worse than no `CLAUDE.md` — the model follows incorrect instructions confidently.
- **Everything.** It's not a wiki. Keep it under 200 lines. The model reads the whole thing every session, so shorter means more relevant.

### Example 1: Solo project (TypeScript CLI tool)

```markdown
# scribe — local note-taking CLI

A CLI tool for managing markdown notes from the terminal. Notes are stored in ~/.scribe/notes/.
No server, no sync, no cloud — deliberately offline.

## Stack
- TypeScript 5.3, compiled with tsc (no bundler)
- Node 20+
- Commander.js for CLI
- gray-matter for frontmatter parsing
- fzf (system dependency, not npm) for fuzzy finding

## Project structure
src/
  commands/    # One file per CLI command (new, edit, search, delete, list)
  lib/         # Shared utilities (fs, frontmatter, config)
  types.ts     # All shared types, no inline type definitions elsewhere
index.ts       # Entry point, just wires up Commander

## Running
npm run build        # compile TypeScript
npm run dev          # ts-node src/index.ts (for quick testing)
npm test             # vitest

## Conventions
- All file paths go through lib/paths.ts — never construct paths manually with string concatenation
- Errors are thrown as typed Error subclasses (see src/types.ts for the error hierarchy)
- No class components — everything is functions
- If a function has >4 parameters, use an options object
- Public API of each command module: { name, description, handler }

## Don't
- Don't add network functionality — this tool is deliberately offline
- Don't change the note frontmatter schema without updating lib/frontmatter.ts and the migration script
- Don't use process.exit() in library code — only in index.ts
- Don't assume the notes directory exists — always check with lib/fs.ensureDir()

## Tests
- Vitest, all tests in __tests__/ co-located with the source file they test
- Use tmp directories (os.tmpdir()) for any tests that touch the filesystem — clean up after
```

### Example 2: Team project (Python API)

```markdown
# Dispatch API

Internal REST API for routing support tickets to the right team. Runs in production on AWS ECS.

## Stack
- Python 3.12
- FastAPI 0.110
- SQLAlchemy 2.0 (async), asyncpg driver
- Alembic for migrations
- Pydantic v2 for all validation
- pytest + httpx for tests

## Project structure
app/
  api/           # FastAPI routers, one per resource
  models/        # SQLAlchemy ORM models
  schemas/       # Pydantic request/response models
  services/      # Business logic
  repositories/  # Database access — all SQL lives here
  core/          # Config, database session, security
tests/
  api/           # Integration tests (real DB, real HTTP)
  services/      # Unit tests with mocked repositories

## Running
make dev         # starts API with uvicorn --reload
make test        # pytest
make lint        # ruff + mypy
make migrate     # alembic upgrade head (requires DATABASE_URL set)

## Conventions
- Every router function calls a service function. No business logic in routers.
- Service functions don't import from SQLAlchemy — they call repository methods
- All database calls go through async context managers (async with get_session() as session)
- Return Pydantic schemas from all router functions — never raw ORM objects
- HTTP errors: raise HTTPException in routers only. Services raise domain exceptions (app/exceptions.py)
- Logging: use structlog, not stdlib logging

## Database
- Never write raw SQL (use SQLAlchemy query API)
- Every schema change needs an Alembic migration: alembic revision --autogenerate -m "description"
- Test database is a separate schema on the same Postgres instance (set TEST_DATABASE_URL in .env)

## Don't
- Don't add new endpoints without an integration test
- Don't change a public endpoint's response schema without a versioning discussion
- Don't put secrets in the code or comments
- Don't use datetime.now() — use datetime.now(UTC) (timezone-aware)
```

### Example 3: Monorepo

```markdown
# acme-platform monorepo

Three packages in one repo. They share types and utilities but deploy independently.

## Packages
packages/
  api/       # Node.js REST API (Express, Prisma, PostgreSQL)
  web/       # Next.js 14 frontend (app router, Tailwind)
  worker/    # Background job processor (BullMQ, Redis)
shared/
  types/     # Shared TypeScript types (no runtime code)
  utils/     # Shared utilities (validation, formatting)

## Running individual packages
cd packages/api && npm run dev
cd packages/web && npm run dev
cd packages/worker && npm run dev

## Running everything
npm run dev  # from root — starts all three with concurrently

## Testing
npm test                    # runs tests in all packages
npm test --filter api       # tests in one package only

## Shared types
Add new types to shared/types/. Import as @acme/types in any package.
Run npm run build:types after changing shared types.

## Dependency rules
- api, web, and worker can import from @acme/types and @acme/utils
- NO package imports from another package directly

## Don't
- Don't import between packages directly (use shared/ for code that needs sharing)
- Don't add a dependency to shared/ that isn't needed by all packages
- Don't run database migrations manually in CI — the deploy script handles it
- Don't change shared types without checking both web and api usages
```

---

## The slash commands worth knowing

Inside a Claude Code session, slash commands control behavior and context.

```
/help          # list all commands
/status        # show current token usage and context
/clear         # clear conversation history (start fresh)
/compact       # summarize and compress the conversation to free up context
/memory        # view and edit CLAUDE.md and project memory
/model         # switch models mid-session
/permissions   # view what the agent is allowed to do
```

**The ones you'll actually use:**

`/compact` — when a long session is getting expensive or the model starts losing track of earlier context. It summarizes the conversation and loses the verbatim history but keeps the semantic content. Use this before starting a new stage of a long task.

`/clear` — when a session has gone off the rails. Start fresh. Don't try to recover a bad session by adding more instructions on top of it.

`/memory` — lets you edit `CLAUDE.md` and project-level memory from inside the session. If you realize you need to add a rule mid-session, do it here instead of switching to your editor.

`/model` — switch between Claude models. Use Opus when you need deep reasoning on a hard problem. Use Sonnet for the execution phase once the plan is clear.

---

## Session management — continuing context effectively

By default, each `claude` invocation starts a new session. To continue where you left off:

```bash
claude --continue
```

This resumes your last session. Useful when you were in the middle of something and had to stop.

To resume a specific session by ID:

```bash
claude --resume <session-id>
```

Find session IDs in `~/.claude/sessions/`.

### When to continue vs. when to start fresh

**Continue when:** You're mid-task and stopped for an external reason. The plan is still good, the model wasn't drifting.

**Start fresh when:** The session went badly, you changed direction, or the task is genuinely different from the last one. Context from a failed session pollutes the new task.

**Use `/compact` when:** The session is long and you're starting a new phase. You want the model to remember what it built but not the entire history of how it got there.

---

## Agentic mode: when to use `--dangerously-skip-permissions` and when NOT to

By default, Claude Code asks for permission before running shell commands, modifying files, or doing anything irreversible.

```bash
claude  # default — asks before actions
```

`--dangerously-skip-permissions` skips those confirmations:

```bash
claude --dangerously-skip-permissions
```

### When it's fine to use

- **Throwaway environments.** Running in a Docker container, a CI sandbox, or a cloned repo you'll delete.
- **Well-scoped tasks with a clear CLAUDE.md.** You've described exactly what the agent should and shouldn't touch.
- **You're watching it.** You're at your desk, following along, ready to interrupt.
- **CI pipelines.** You want the agent to run fully automated in a sandboxed environment.

### When NOT to use it

- **Production systems.** Don't run an autonomous agent with skip-permissions against a live database or production server.
- **Unfamiliar codebases.** If you don't know what's in there, you don't know what the agent might do to it.
- **Long unattended runs on important repos.** Even on a dev repo, a long autonomous run can make many changes you didn't intend.
- **When the task is vague.** Vague task + full autonomy = high variance output.

---

## Sub-agents and parallel tasks

Claude Code can spawn sub-agents for parallel work.

```bash
claude "Write tests for the user service and the payment service in parallel"
```

The agent will recognize these as independent tasks and run them concurrently.

### When parallel tasks help

- Independent files with no shared state
- Test writing (each test file is isolated)
- Documentation generation
- Linting/fixing across multiple modules

### When they don't

- Tasks with ordering dependencies ("add the function, then write tests for it")
- Tasks that modify the same files
- Anything where the second task needs output from the first

---

## MCP server integration

Claude Code supports the Model Context Protocol (MCP), which lets you connect external tools and data sources to the agent.

### Adding an MCP server

```bash
claude mcp add <server-name> <command>
```

For example, adding a Postgres MCP server:

```bash
claude mcp add postgres npx @modelcontextprotocol/server-postgres postgresql://localhost/mydb
```

Adding a filesystem server for a specific directory:

```bash
claude mcp add project-docs npx @modelcontextprotocol/server-filesystem /path/to/docs
```

### View configured servers

```bash
claude mcp list
```

### Useful MCP servers for development workflows

- **`@modelcontextprotocol/server-postgres`** — query your database directly; useful for schema exploration and generating queries that match real data
- **`@modelcontextprotocol/server-github`** — interact with GitHub issues, PRs, and code; useful for "fix the issue described in #123"
- **`@modelcontextprotocol/server-filesystem`** — expose specific directories without making them part of the project
- **`@modelcontextprotocol/server-brave-search`** — web search from inside the agent; useful when it needs to look up current library APIs

MCP servers persist across sessions — you add them once per project.

---

## The `--print` flag for CI pipelines

The `--print` flag (or `-p`) runs a single prompt non-interactively and prints the output, then exits. This is how you use Claude Code in CI.

```bash
claude --print "Review the changes in this PR for obvious bugs"
```

Or pipe content to it:

```bash
git diff HEAD~1 | claude --print "Summarize these changes in 3 bullet points"
```

### Common CI patterns

**Automated code review on PRs:**

```yaml
# .github/workflows/ai-review.yml
- name: Claude Code review
  run: |
    git diff ${{ github.base_ref }}..HEAD > changes.diff
    claude --print "$(cat .claude/review-prompt.md)" < changes.diff
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

**Generating a changelog:**

```bash
git log --oneline v1.0.0..HEAD | claude --print "Write a user-facing changelog from these commits. Group by feature/fix/breaking."
```

**Checking for security issues on commit:**

```bash
git diff --staged | claude --print "Flag any obvious security issues: hardcoded credentials, SQL injection vectors, missing auth checks."
```

**For programmatic use, get JSON output:**

```bash
claude --print "List all TODO comments in src/" --output-format json
```

---

## Common failure modes — and how to recover

### 1. The agent goes off-plan

You asked for feature A and the agent started rewriting B, C, and D along the way.

**Recovery:** Stop the session (Ctrl+C). Run `git diff` to see what changed. `git checkout` the files you didn't want touched. Start a new session with a more constrained prompt: "Only modify these specific files: X, Y."

**Prevention:** Specify explicitly what files should and shouldn't be touched.

### 2. The agent loops

It writes code, runs tests, sees a failure, tries to fix it, creates a new failure, tries to fix that. You've got three new bugs from fixing one.

**Recovery:** Stop the session. Read the original error carefully. Write a fresh prompt that explains the root cause, or asks the agent to explain the error before fixing it. Switching to `/model opus` for the diagnosis phase helps.

**Prevention:** For tricky bugs, ask the agent to explain the problem and its diagnosis before touching any code.

### 3. Context window exhaustion

On very long sessions, the agent starts forgetting earlier context. It re-reads files it already read, asks questions you already answered, or makes changes that contradict what it did earlier.

**Recovery:** `/compact` to summarize and compress. Or start a new session and brief the agent on the current state explicitly.

**Prevention:** Don't let sessions run unbounded on complex tasks. Break them into stages.

### 4. Hallucinated APIs

The agent confidently uses `library.method()` that doesn't exist, especially for newer library versions.

**Recovery:** The error message from the test run will surface it. Tell the agent "that method doesn't exist — here's the actual API: [paste docs]."

**Prevention:** For libraries outside the agent's training data, paste the relevant documentation into your prompt.

### 5. The agent rewrites instead of extends

You asked for a small addition and got a full rewrite of the module.

**Recovery:** Revert, and be explicit in your prompt: "Do not refactor existing code. Only add the function I described. Leave everything else as-is."

---

## Real example: a refactoring session walkthrough

Scenario: you have a 600-line `UserController` file that's doing too many things. You want to split the authentication logic into its own module without breaking anything.

**Step 1: CLAUDE.md check.**

Make sure your `CLAUDE.md` describes where controllers live, where services live, the test pattern, and import conventions.

**Step 2: Start with analysis, not action.**

```
Read @src/controllers/UserController.ts and give me a summary of what it's doing.
Identify which functions are authentication-related vs user-management-related.
Don't make any changes yet.
```

Read the analysis. Agree on what's being extracted.

**Step 3: Define the scope explicitly.**

```
We're going to extract the authentication functions into src/services/AuthService.ts.

Functions to move:
- login()
- logout()
- refreshToken()
- validateSession()

Functions staying in UserController:
- getUser(), updateUser(), deleteUser(), listUsers()

This needs to be a non-breaking refactor — keep the exact function signatures.
First: do a search for what other files import from UserController.
```

**Step 4: Let it find the blast radius.**

The agent searches for other imports. Read what it finds. Now you know every file that'll need updating.

**Step 5: Execute in stages.**

```
Stage 1: Create src/services/AuthService.ts.
Move the four functions I listed. Keep exact signatures.
Don't modify UserController yet.
```

Review the new file. Run the linter.

```
Stage 2: Update UserController.ts.
- Remove the four functions that moved to AuthService
- Add import for AuthService
- Update any internal calls to use AuthService
Don't touch the user management functions.
```

Review. Run `npm test`.

```
Stage 3: Update all the other files that imported auth functions from UserController.
List we found: @src/routes/auth.ts, @src/middleware/session.ts
Update their imports to come from AuthService.
```

Review. Run tests again. Full pass.

**Step 6: Verify the refactor is clean.**

```
Final check: any remaining references to the moved functions in UserController.ts?
Any files still importing auth functions from UserController?
```

Clean refactor, no regressions, done in stages with full review at each step.

---

## Quick reference

```bash
# Start a session
claude

# Continue last session
claude --continue

# Resume specific session
claude --resume <session-id>

# Non-interactive (CI)
claude --print "your prompt"

# Pipe input
echo "review this" | claude --print

# Skip permission prompts (safe environments only)
claude --dangerously-skip-permissions

# Add MCP server
claude mcp add <name> <command>

# List MCP servers
claude mcp list

# In-session commands
/compact       # compress context
/clear         # start fresh
/model         # switch models
/status        # token usage
/memory        # edit CLAUDE.md
```
