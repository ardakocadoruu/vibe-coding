# Cursor

Cursor is a fork of VS Code with AI baked into the editor at a level that actually changes how you work. Not just autocomplete — it can read your whole codebase, understand what you're trying to do, and make multi-file edits from a single instruction. The trick is knowing how to drive it.

This guide is for people who've installed Cursor and want to get past the "it's just GitHub Copilot with a chat window" phase.

---

## Setup from scratch

### Installation

Download from [cursor.sh](https://cursor.sh). It's a drop-in replacement for VS Code — your extensions, keybindings, and settings import automatically. Do that import. It saves 30 minutes.

### Settings worth changing immediately

Open `Cursor Settings` (⌘+Shift+J, not the VS Code settings ⌘+,).

**Model selection.** In 2026, Claude Sonnet is the default workhorse for most edits. Switch to Claude Opus or o3 for complex multi-file work where you need the model to reason carefully before touching things. The faster models are better for tab completion. Set them independently — you don't need your tab completion model to be the same as your Composer model.

**Privacy mode.** If you're working on anything proprietary, turn this on. Your code won't be used for training. It's under Settings → General → Privacy Mode.

**Codebase indexing.** Turn it on. It's under Features → Codebase Indexing. Without it, `@codebase` searches are slower and shallower. With it, Cursor builds a local embedding index of your repo and can actually find relevant code across thousands of files.

**Auto-accept imports.** Under Features → Cursor Tab → Auto-import. Saves dozens of micro-decisions per day.

**Docs indexing.** You can point Cursor at external documentation URLs and it'll index them. Add the docs for whatever libraries you use most — `@docs` becomes genuinely useful once you do this.

### Extensions to install

Cursor inherits your VS Code extensions. The ones that actually improve AI workflows:

- **GitLens** — blame, history, and diff views that give you context when reviewing AI-generated changes
- **Error Lens** — inline error display, so you see linter errors at the line level without switching to the Problems panel
- **Pretty TypeScript Errors** — if you're in TypeScript, this makes the AI's error-fixing loops much faster because the errors are actually readable
- **REST Client** — test API endpoints inline in `.http` files; useful for having Cursor write and test API calls in the same session

Skip the AI-adjacent extensions (GitHub Copilot, Tabnine, etc.). They'll conflict with Cursor's tab completion.

---

## `.cursorrules` — the most underused feature

`.cursorrules` is a file you put in your project root. Cursor includes it in the context of every AI request in that project. Think of it as your standing instructions to the model.

Most people either skip this entirely or write something vague like "write clean code." That's a waste. A good `.cursorrules` file can cut the back-and-forth editing loop by 40%.

### What to put in it

**Stack specifics.** Tell the model what you're using and why. Not just "React" but "React 18 with the app router, we don't use class components, we use Zustand for state not Redux."

**Code style rules that matter.** Not "follow best practices" (useless). Actual rules: "All async functions return `Result<T, E>` not throw. Never use `any` in TypeScript. Error messages go through the `logger` module, not `console.log`."

**File structure conventions.** "Components go in `src/components/[ComponentName]/index.tsx`. Each component has a co-located `*.test.tsx` and optionally a `*.stories.tsx`."

**What to avoid.** "Don't install new dependencies without asking. Don't change the database schema without noting it. Don't refactor code that isn't directly related to the task."

**Testing expectations.** "Every new function gets a unit test. Tests use Vitest. Mocks go in `__mocks__` directories."

### What not to put in it

- Long motivational preambles ("You are an expert senior engineer...")
- Contradictory instructions
- Rules so specific they only apply to one file
- Anything over ~150 lines — the model starts ignoring the ends of very long rule files

### Example 1: Web app (Next.js + TypeScript)

```
# Project: Marketing site + dashboard
# Stack: Next.js 14 (app router), TypeScript strict, Tailwind, Prisma, PostgreSQL

## Code style
- Use `const` over `let` everywhere possible
- No default exports (except page.tsx and layout.tsx which Next.js requires)
- Import order: React → Next → external → internal → types
- All dates are UTC internally, formatted for display at the component level

## Component rules
- Server Components by default. Add "use client" only when needed (event handlers, hooks, browser APIs)
- Props interfaces are named `[ComponentName]Props`, defined in the same file
- No inline styles — Tailwind only. No arbitrary values unless there's no utility equivalent

## Data fetching
- Server Components fetch directly from Prisma (no API roundtrip)
- Client Components fetch via `/api/*` routes, never import server code
- All Prisma calls are in `src/lib/db/` modules, not in components or API routes

## Error handling
- API routes return `{ data, error }` shape — never throw HTTP errors naked
- Server actions use the `action()` wrapper in `src/lib/safe-action.ts`

## Testing
- Unit tests with Vitest, component tests with Testing Library
- Test files live next to the component: `Button.test.tsx` next to `Button.tsx`
- Don't mock Prisma — use the test database defined in `.env.test`

## Don't
- Don't use `pages/` directory — we're fully on app router
- Don't add dependencies without calling it out in your response
- Don't change `schema.prisma` without noting it explicitly
- Don't use `fetch` directly — use the `api` client in `src/lib/api.ts`
```

### Example 2: CLI tool (Go)

```
# Project: File sync CLI tool
# Stack: Go 1.22, Cobra for CLI, no ORM (raw sql), SQLite for state

## Code style
- Exported functions have godoc comments
- Errors are wrapped with context: `fmt.Errorf("loading config: %w", err)`
- No panic in library code. Panics are acceptable in main() for unrecoverable startup errors
- Use `slog` for logging, not `log` or `fmt.Println`

## Structure
- `cmd/` — Cobra commands, one file per command
- `internal/` — all business logic, not exported
- `pkg/` — genuinely reusable packages (currently only `pkg/fsutil`)
- `main.go` is minimal — just calls `cmd.Execute()`

## CLI design
- Every command has a `--dry-run` flag
- Output is human-readable by default, JSON with `--json`
- Long operations show progress with a spinner (use `internal/progress` package)
- Exit code 0 = success, 1 = user error, 2 = unexpected error

## Testing
- Table-driven tests for all non-trivial functions
- Integration tests in `*_integration_test.go`, skipped unless `INTEGRATION=1`
- Don't mock the filesystem — use `t.TempDir()`

## Don't
- Don't use goroutines without explaining why in a comment
- Don't return errors that expose internal paths to the user
- Don't change the database schema without adding a migration in `internal/migrate/`
```

### Example 3: API service (Python + FastAPI)

```
# Project: Internal API service
# Stack: Python 3.12, FastAPI, SQLAlchemy 2.0 (async), Alembic, PostgreSQL, Pydantic v2

## Code style
- Type hints on everything — parameters, return types, class attributes
- Pydantic models for all request/response shapes, never raw dicts across boundaries
- SQLAlchemy models in `app/models/`, Pydantic schemas in `app/schemas/`
- Use `from __future__ import annotations` in all files

## Async rules
- All database calls are async (use `async with session` not `with session`)
- Don't mix sync and async in the same function unless you use `run_in_executor`
- Background tasks go through FastAPI's `BackgroundTasks`, not `asyncio.create_task`

## Error handling
- Raise `HTTPException` only in router functions
- Service layer raises domain exceptions from `app/exceptions.py`
- Log exceptions with `logger.exception()` to capture stack traces

## Database
- Never write raw SQL outside of `app/repositories/`
- All schema changes go through Alembic migrations
- Queries that might return many rows use `.yield_per()` or pagination

## API design
- All endpoints are versioned: `/api/v1/...`
- Successful responses: 200 for fetches, 201 for creates
- Pagination uses `?limit=&offset=` query params, returns `{ items, total, limit, offset }`

## Testing
- Use `pytest` with `pytest-asyncio`
- Test database is a separate PostgreSQL schema, not SQLite
- Each test gets a fresh transaction, rolled back after

## Don't
- Don't import from `app.main` in tests (circular imports)
- Don't use `datetime.now()` — use `datetime.utcnow()` or `datetime.now(UTC)`
- Don't commit secrets or connection strings, even in tests
```

---

## Composer vs Chat vs Inline Edit — when to use which

These are three different interfaces and they're optimized for different things.

### Inline Edit (⌘+K)

Use this for: single-file, single-function changes. You select code, hit ⌘+K, describe what you want, and get a diff you can accept or reject.

It's the fastest loop in Cursor. No context window overhead, no chat history to manage. The model sees the file you're in, the selection, and your instruction.

Best for:
- Rewriting a function with a different approach
- Adding error handling to existing code
- Changing an interface/type
- Fixing a specific linter error
- Generating a test for a specific function you're looking at

Don't use it for: anything that touches more than one file.

### Chat (⌘+L)

Use this for: questions, exploration, and getting answers before you write code.

Chat is where you think out loud with the model. "What's the best way to handle this?" "Where is X called from?" "Explain what this code does." "What would break if I changed this?"

Best for:
- Understanding code you didn't write
- Exploring approach options before committing
- Asking questions about your codebase with @-mentions
- Getting a second opinion on architecture

Don't use it for: actually making changes. Chat generates text, not edits.

### Composer (⌘+I)

Use this for: everything else. Multi-file changes, new features, refactors, anything that needs a "plan then execute" approach.

Composer is the powerful one. It can read files, write files, run terminal commands, and iterate. The model works in an agent loop — it reads what it needs, makes changes, checks results, and continues.

Best for:
- Building a feature from scratch
- Refactoring across multiple files
- Any task that needs "do steps 1-5 in order"

The tradeoff: Composer is slower to start and has more context overhead. Don't reach for it when ⌘+K would do the job.

---

## The "plan in chat, implement in Composer" workflow

This is the most effective Cursor workflow for non-trivial features:

**Step 1: Plan in Chat.**

Open Chat and describe what you want to build. Ask the model to outline an approach. @-mention the relevant files so it has context. Push back on the plan if something feels off. The goal is a clear, agreed plan before any code is written.

**Step 2: Refine until the plan is right.**

Keep going in Chat until you agree on: which files will change, what the interface looks like, what the implementation strategy is. This costs nothing — text is cheap. Undoing a bad 10-file Composer run is not cheap.

**Step 3: Switch to Composer and execute.**

Now open Composer and give it the plan. Not a vague description — the actual plan you worked out in Chat. Reference specific files, specific function names, specific requirements.

**Step 4: Review the diff carefully.**

Composer will show you what it changed. Read it. Look for: files you didn't expect to be touched, logic that doesn't match the plan, missing error handling, changed interfaces that might break other things.

---

## Context management: @-mentioning files effectively

Context is the most important thing you manage in a Cursor session. The model can only work with what it can see.

### The @ menu options

- `@Files` — include a specific file in context
- `@Folders` — include all files in a directory
- `@Code` — include a specific function or class (via symbol search)
- `@Docs` — search your indexed documentation
- `@Web` — search the web for current information
- `@Codebase` — semantic search across your indexed codebase
- `@Git` — include recent commits or diffs

### How to use them well

**Be specific, not broad.** `@src/lib/auth.ts` is better than `@src/lib`. Including a whole folder dumps a lot of irrelevant code into the context window, which dilutes the relevant code.

**Include the files that will be changed AND the files that will be affected.** If you're changing a function signature, include both the implementation file and the files that call it.

**Use `@Code` for large files.** If you have a 1000-line file but only care about one function, use `@Code` to include just that symbol.

**`@Codebase` is for when you don't know where something lives.** It's slower but smart — it does a semantic search and pulls in relevant chunks.

### Avoiding context pollution

Context pollution is when you have too many files in context that don't contribute to the current task. Symptoms: the model starts hallucinating code that looks like it came from the wrong part of the codebase, edits are in the wrong style, it references things that don't exist.

Fix it by starting a fresh Composer session and being more selective about @-mentions.

---

## Common mistakes (and how to fix them)

### 1. Accepting diffs too fast

The UX of Cursor makes accepting diffs easy. Too easy. People click "Accept All" without reading, especially after several good edits in a row.

**Fix:** Treat every diff like a code review. Read the changed lines. If a file you didn't expect changed, figure out why before accepting.

### 2. Giving vague prompts to Composer

"Add authentication" produces something you'll spend two hours fixing. The model has to guess what auth means in your context, what libraries you're using, what the flow should be.

**Fix:** Write your prompts like you're writing a ticket for a contractor who doesn't know your codebase. Specifics, edge cases, and constraints.

### 3. Letting Composer run too long without checkpoints

If something goes wrong 12 steps in, you've got a mess. The model might also drift — start with the right plan and gradually diverge from it.

**Fix:** Break large tasks into stages. Do stage 1, review, approve, then give stage 2.

### 4. Not using `.cursorrules`

Working without `.cursorrules` means you re-explain your stack and conventions every session, and the model still gets things wrong half the time.

**Fix:** Write the file. It takes 30 minutes once and pays off every session.

### 5. Using Composer for tiny changes

Opening Composer to fix a typo or add a parameter is like driving to the corner store.

**Fix:** Use inline edit (⌘+K) for small, single-file changes.

### 6. Not indexing the codebase

Without codebase indexing, `@Codebase` is slow and shallow.

**Fix:** Enable indexing in Cursor Settings → Features → Codebase Indexing.

---

## Where Cursor falls short

**Long, multi-step agentic tasks.** Composer works best when you're in the loop, reviewing at each step. For true "go do this whole thing" tasks, Claude Code is better suited.

**Very large files.** If a single file is 3000+ lines, inline edit and Composer both struggle. Break the file up, or use `@Code` to point at specific symbols.

**Context persistence across sessions.** Every new session starts fresh. Your `.cursorrules` and well-named files are doing the work of "remembering" your project.

**Debugging with runtime state.** Cursor can read your code and suggest fixes, but it can't see what's actually happening at runtime. Give it error messages, stack traces, and logs — the more specific, the better.

**Hallucinating API surfaces.** The model sometimes confidently uses an API method that doesn't exist, especially for libraries that changed after the training cutoff. Always verify unfamiliar method calls against actual documentation.

---

## Advanced: multi-file edits and tab completion patterns

### Multi-file edits in Composer

**Name the files you want changed.** "Update the auth middleware" is ambiguous. "Update `@src/middleware/auth.ts` and the corresponding test in `@src/middleware/auth.test.ts`" is not.

**Review in the diff view, not the chat.** Composer's diff view shows you exactly what changed. The chat text summary is often incomplete.

**Let it read before it writes.** If you mention a file it hasn't seen yet, it'll read it before making changes. This is good — don't stop it.

### Tab completion patterns

Cursor Tab suggests entire blocks, not just the next token. It watches your recent edits and tries to continue the pattern.

**Let it learn from what you just did.** If you just refactored one function to use a new error handling pattern, tab completion on the next similar function will often suggest the same pattern.

**It works across lines.** The suggestion might span 10 lines. Read it before you accept it (Tab).

**Reject gracefully.** If the suggestion is wrong, just keep typing. Don't fight it.

---

## Real example: building a feature end-to-end with Cursor

Scenario: adding a webhook system to an Express API.

**Step 1: Write the `.cursorrules` entry.** Add webhook-related conventions: where webhook code lives, what the event format looks like, what your error handling pattern is.

**Step 2: Plan in Chat.**
```
I want to add a webhook system to this Express API.
Current project structure: @src/
A working example of a similar feature: @src/services/email.ts

Walk me through what files I'll need and what the event delivery flow should look like.
```

Work through the plan. Agree on: `webhook` model, `WebhookService`, delivery queue, retry logic, and endpoints.

**Step 3: Implement in Composer — stage 1.**
```
Create the Webhook database model and migration.
Reference the existing User model for style: @src/models/user.ts

The webhook model needs: id, user_id, url, events (array of strings), secret, created_at, is_active.
```

Review. Run the migration. Verify it looks right.

**Step 4: Stage 2 — the service layer.**
```
Create @src/services/webhook.ts — the WebhookService class.

It needs:
- register(userId, url, events, secret): creates a webhook
- list(userId): returns user's webhooks
- deliver(event, payload): finds webhooks subscribed to event, sends POST to each URL
  - Signs the payload with HMAC-SHA256 using the webhook secret
  - Retries up to 3 times with exponential backoff

Reference the email service for style: @src/services/email.ts
```

**Step 5: Stage 3 — the API routes.**
```
Create webhook routes in @src/routes/webhooks.ts and register them in @src/routes/index.ts.

POST   /webhooks       → register
GET    /webhooks       → list
DELETE /webhooks/:id   → delete

Require auth middleware (see @src/middleware/auth.ts for how to apply it).
Return 404 if webhook doesn't belong to the authenticated user.
```

**Step 6: Tests.**
```
Write unit tests for WebhookService in @src/services/webhook.test.ts.
Test the deliver() method — mock HTTP calls with nock.
Test the retry logic specifically.
```

**Step 7: Review the whole thing.** Open each changed file. Check the HMAC signing, the retry logic, the auth check. The scaffolding is AI-generated; the correctness review is yours.

---

## Quick reference

| Action | Shortcut |
|--------|----------|
| Open Composer | ⌘+I |
| Open Chat | ⌘+L |
| Inline Edit | ⌘+K |
| Accept tab completion | Tab |
| Reject tab completion | Escape |
| Accept Composer diff | Click "Accept" or ⌘+Enter |
| Open Cursor Settings | ⌘+Shift+J |
| New Composer session | ⌘+N in Composer panel |
