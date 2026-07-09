# Context Management

Here's the most common complaint from developers who've been using AI coding assistants for a while: "It was working great at the start, but after a while it starts forgetting things, making mistakes it wouldn't have made earlier, and I have to repeat myself constantly."

That's not the AI getting worse. That's context degradation. Understanding it — and working with it instead of against it — is the skill that separates developers who get consistent 10x productivity from those who get occasional bursts of good output followed by frustration.

---

## What "Context Window" Actually Means

Forget the technical definition for a second. Here's the practical version:

An AI model's context window is its working memory. Everything it "knows" during your session lives in that window: your conversation history, the files you've shared, the instructions you've given, the code it's written. When something falls out of the window, it's gone. The model isn't being forgetful or lazy — it literally cannot see what's no longer in its context.

This is why the AI "forgets" what you told it three hours ago. It didn't forget. Your conversation history got long enough that the early messages are no longer in the window, and it genuinely cannot access them. It's working from a truncated view of your session.

Modern models have large context windows — tens or hundreds of thousands of tokens. But "large" is relative. A busy session with lots of code being shared and generated can fill 100k tokens faster than you'd expect. And even within a window, quality degrades with length. Instructions buried in message 2 of a 40-message conversation are less reliably followed than instructions in message 38. The model isn't weighting everything equally — recency matters.

The implications:

- **Frontloading context is more reliable than including it midway through a session.** If you need the AI to know something important, it should be in the project context file or the first message of the session, not introduced when it becomes relevant.
- **Long sessions accumulate noise.** Every failed attempt, every correction, every tangent is taking up context space and adding potential interference. A fresh session with clean context often produces better results than a long session that's drifted.
- **The AI's apparent "understanding" of your project is a function of what's currently in its context.** It doesn't retain learning between sessions. Every new session starts from zero unless you've provided persistent context.

---

## The Three Context Layers

Context in AI-assisted coding comes from three distinct places. Understanding which layer to use for which kind of information is the core skill.

### Layer 1: Project Context (CLAUDE.md / AGENTS.md / Cursor Rules)

Project context is persistent across sessions. It lives in files — typically `CLAUDE.md` at the repo root for Claude Code, `AGENTS.md` for multi-agent setups, `.cursor/rules/` for Cursor. These files are automatically included in context when you start a session in that directory.

Project context is for information that is *always true* about the project:
- Tech stack and versions
- Architecture decisions that aren't obvious from the code
- Conventions the AI would otherwise guess wrong
- What the AI should never do in this codebase
- How to run/test/build the project

This is where most developers underinvest. A weak or missing project context file means you're re-explaining the same things every session, and the AI is making assumptions about your project that may be wrong.

### Layer 2: Session Context (Conversation History)

Session context is what you've said and what the AI has said during the current conversation. It's temporary — it doesn't persist between sessions unless you explicitly carry it forward.

Session context is for information that's true *for this session*:
- The specific task you're working on today
- Files you've opened and their current state
- Decisions you've made in this session
- Corrections you've given to AI output

Session context naturally fills up and degrades over time. This is the main reason long sessions go sideways.

### Layer 3: File Context (@-mentions, attached files)

File context is what you explicitly share with the AI — specific files, specific sections, search results. In Claude Code it's `/read` and file contents in prompts; in Cursor it's `@file` mentions.

File context is for *just-in-time* information: the specific file you're modifying right now, the specific function you need the AI to understand, the specific test output that's failing.

File context is powerful because it's precise. Instead of hoping the AI "knows" how your error handler works, you show it. But it's also expensive — sharing large files burns through your context window. Be selective.

**The key insight:** put things in the right layer. If you're telling the AI your error format every single session, it belongs in Layer 1. If you're sharing a 500-line file "just in case," you're probably wasting Layer 3.

---

## Writing Project Context Files That Actually Work

This is where people go wrong most often. They either skip the project context file entirely ("the AI should figure it out from the code"), or they write something that sounds comprehensive but doesn't actually help.

### What a weak CLAUDE.md looks like

```markdown
# Project

This is a web application built with React and Node.js.

## Stack
- Frontend: React
- Backend: Node.js
- Database: PostgreSQL

## Running the project
npm install
npm start
```

This is almost useless. "React and Node.js" doesn't tell the AI anything it couldn't infer. There's no information about conventions, constraints, decisions, or the gotchas that actually matter.

### What a strong CLAUDE.md looks like

```markdown
# NotesApp — AI Context

## What this is
A note-taking API and React frontend. Single-user for now. The API is the important
part — the frontend is thin. Focus on API correctness over frontend polish.

## Stack (specific versions matter)
- Node.js 20, Express 4.18
- PostgreSQL 15 via node-postgres (pg) — no ORM, raw SQL with parameterized queries
- React 18, no UI framework (custom CSS, not Tailwind)
- Jest + Supertest for API tests, React Testing Library for UI
- bcrypt for passwords, jsonwebtoken for auth tokens

## Architecture decisions (don't second-guess these)
- Stateless JWTs only — no server-side sessions, no refresh tokens
- No transactions except where explicitly noted — the DB is fast enough for our scale
- All database queries live in src/models/, never in route handlers
- Route handlers are thin: validate input, call model, format response
- No middleware for business logic — middleware is for auth and error handling only

## Conventions
- Error responses: { error: string, code?: string } — never { message: ... }
- Success responses: 200 for retrieval, 201 for creation, 204 for deletion
- All timestamps in ISO 8601 UTC
- Environment variables: see .env.example — never commit actual .env
- Imports: CommonJS (require), not ES modules — the project predates ESM support

## Do not
- Add ORMs (Sequelize, Prisma, TypeORM, etc.)
- Add TypeScript — this project intentionally stays JS
- Add UI libraries (Bootstrap, Material UI, etc.)
- Write model functions that include business logic
- Handle errors in model functions — let them throw, handle in route

## Testing conventions
- Integration tests for all API routes (test the actual HTTP layer, not internals)
- Unit tests only for complex pure functions
- Test database is configured in src/__tests__/setup.js — don't mock the database
- Each test file should be independently runnable

## Running / building
npm test              # runs all tests
npm run test:watch    # watch mode
npm start             # starts on port 3000 (or $PORT)
npm run db:migrate    # run migrations in src/db/migrations/ in order

## Current state / known issues
- The notes search feature (GET /notes?q=) is slow on large datasets — optimization pending
- User deletion cascade is not implemented yet
- No rate limiting — do not add it without discussing first
```

Notice the difference. The strong version:
- Names specific library versions
- Explains *why* architectural decisions were made
- Has explicit "do not" constraints
- Describes conventions the AI would otherwise have to guess
- Notes the current state of the project

Every one of those bullets is something you'd otherwise have to explain in a prompt, or that the AI would get wrong on first try.

### Before/After: The impact of a good context file

**Without the context file**, this prompt:
```
Add a search endpoint to the notes API
```

Produces: An endpoint using Sequelize (because the AI defaulted to an ORM), TypeScript-style JSDoc comments, a response format with `{ message: "Success", data: [...] }`, and a database query in the route handler.

**With the context file**, the same prompt produces: Raw SQL parameterized query in `src/models/note.js`, error format `{ error: string }`, the query in the model layer, conventional response structure. Requires zero correction.

### Writing your own context file

Answer these questions for your project and you have 80% of a good context file:

1. What would an experienced developer need to know on their first day to not make wrong assumptions?
2. What decisions have you made that look optional but aren't?
3. What have you already told the AI (or wished you'd told it) in past sessions?
4. What would make you cringe if an AI added it to your codebase?

---

## Context Pollution

Context pollution is what happens when your session history becomes a liability instead of an asset.

It starts subtly. You ask the AI to try something. It tries. It doesn't work. You correct it. It tries something slightly different. That doesn't work either. Now you have three attempts in your context — two failed approaches that are contributing noise to every subsequent response. The AI isn't ignoring those failed attempts; they're affecting its understanding of what you want.

Pollution compounds. By the time you've done ten rounds of iteration on a hard problem, you have:
- The original misunderstanding
- Multiple failed attempts
- Corrections that may have been partially applied
- Workarounds built on top of bad foundations
- Contradictory instructions from when you changed direction

The AI is trying to synthesize all of that into coherent responses, and it's getting harder. The output quality drops. You correct it. More noise.

### Signs of context pollution

- The AI keeps repeating a mistake you've already corrected
- It's building on an approach you explicitly abandoned
- It's solving a different problem than the one you're asking about
- You can see it "remembering" something from a failed attempt that's now irrelevant
- Your prompts are getting longer because you're adding more and more "don't do X" clauses

### How to prevent it

**Stay on task within a session.** Don't mix debugging a bug and adding a new feature in the same session. Context drift happens when you switch topics.

**End sessions at natural boundaries.** Finish the task, verify it, then close the session. Don't let sessions sprawl across multiple features.

**Don't iterate forever.** After three failed attempts on the same thing, start fresh. The context isn't helping anymore.

**Be explicit about abandoning approaches.** If you tried something and it didn't work, say so explicitly: "Let's abandon that approach entirely. Starting fresh: I want to..." This helps, though it doesn't eliminate the noise from the failed attempts.

**Use focused context.** Don't share more files than necessary. Each file you share takes up space and can introduce irrelevant associations.

---

## The Fresh Session Pattern

Sometimes the most productive thing you can do is start over.

This sounds counterintuitive. You've been working with the AI for an hour. It knows the context. Starting fresh means re-explaining everything. But here's the thing: if the session has gone sideways, it doesn't know the context anymore — it knows a corrupted, noisy version of the context. A fresh session with clean context often produces better results in twenty minutes than the original session would have in another two hours.

### When to start fresh

- You're on iteration 4+ on the same problem
- The AI's responses are getting weirder, not better
- You've changed direction significantly within the session
- The session is more than an hour old and you're working on a new subtask
- You can feel yourself fighting the conversation history

### How to start a fresh session effectively

Don't just open a new chat and paste the same prompt. Synthesize what you've learned from the failed session:

1. **Write a session handoff note.** What did you try? What didn't work? What did you learn? This takes 5 minutes and is the single most useful thing you can do before a fresh session.

2. **Update your project context file** if you discovered something that should be persistent (a constraint you forgot to document, a pattern you want to enforce).

3. **Start the fresh session with the synthesized context,** not the original prompt. You now know more than you did when you started.

**Example handoff note format:**

```markdown
## Handoff — [timestamp]

### What I was trying to do
Add full-text search to the notes endpoint using Postgres's tsvector

### What I tried
- Approach 1: Add tsvector column with trigger — worked but slow on large tables
- Approach 2: Create separate search index — ran into permission issues in dev
- Approach 3: pg_trgm extension — the AI kept confusing this with ts_vector

### What I know now
- pg_trgm is installed (confirmed with \dx in psql)
- The notes table has 500k rows in production — index type matters
- The existing query in src/models/note.js at line 45 is where to add this

### Fresh session prompt
Starting over on the notes search feature. Using pg_trgm for full-text search.
The table has 500k rows so index performance matters. pg_trgm is already installed.
[Attach: src/models/note.js, src/db/schema.sql]
Task: Add GET /notes?q= that does full-text search using pg_trgm's similarity function.
Return results ordered by similarity score. Existing result format is { id, title, body, created_at }.
```

That fresh session will produce better results faster than continuing the original one.

---

## Context Files for Different Project Types

Here are templates you can adapt. The key is specificity — generic placeholders help no one.

### Backend API (Node.js/Python/Go)

```markdown
# [Project Name] — AI Context

## What this is
[One sentence on what the API does and who uses it]

## Stack
- Runtime: [Node 20 / Python 3.12 / Go 1.22]
- Framework: [Express 4.18 / FastAPI 0.110 / Gin 1.9]
- Database: [Postgres 15 / MySQL 8 / SQLite] via [pg / SQLAlchemy / database/sql]
- Auth: [JWT / sessions / API keys] — [library name and version]
- Testing: [Jest + Supertest / pytest / go test]

## Architecture
- [Where queries live — models/ or repositories/]
- [Where business logic lives]
- [Middleware responsibilities]
- [Request/response conventions]

## Conventions
- Error format: [exact JSON shape]
- Success format: [exact JSON shape and status codes]
- Logging: [library, log levels used, format]
- Config: [how env vars are managed]
- Imports: [style — CommonJS/ESM/absolute/relative]

## Do not add
- [Libraries or patterns you've decided against]
- [Approaches that look reasonable but are wrong for this project]

## Testing
- [What kind of tests exist]
- [How to run them]
- [What to test vs what not to test]

## Running
[Commands to start, build, migrate, seed]
```

### React Frontend

```markdown
# [Project Name] Frontend — AI Context

## What this is
[What the app does, who uses it]

## Stack
- React [version], [CRA / Vite / Next.js]
- State: [Redux / Zustand / Context / local only]
- Styling: [CSS modules / Tailwind / styled-components / plain CSS]
- Data fetching: [React Query / SWR / fetch / axios]
- Testing: [React Testing Library + Jest / Vitest / Playwright]
- Router: [React Router 6 / Next.js router]

## Component conventions
- [Functional components only? Class components anywhere?]
- [Where components live and how they're organized]
- [Naming conventions]
- [How props are typed — PropTypes / TypeScript / nothing]

## State management rules
- [What goes in global state vs local state]
- [How async state is handled]
- [Where side effects live]

## Do not
- [UI libraries not in use]
- [State patterns you've decided against]
- [Performance optimizations that would be premature]

## API integration
- [Where API calls live]
- [How auth tokens are sent]
- [How errors are handled and displayed]
```

### Full-Stack (Monorepo)

```markdown
# [Project Name] — AI Context

## Structure
- /packages/api — [backend stack]
- /packages/web — [frontend stack]
- /packages/shared — [shared types/utilities]

## Working conventions
- When I ask about the API, work in /packages/api
- When I ask about the frontend, work in /packages/web
- Shared types live in /packages/shared — update them when the API contract changes

## [Include backend and frontend sections from above]

## Cross-cutting concerns
- [How frontend calls backend — base URL, auth headers, error handling]
- [Deployment — how it's built and shipped]
- [Environment variables — what exists in each package]
```

### Data / ML Project

```markdown
# [Project Name] — AI Context

## What this is
[What the project does, what data it works with]

## Environment
- Python [version]
- Key libraries: [numpy, pandas, scikit-learn, etc. with versions]
- Data storage: [where data lives — S3, local, DB]
- Notebooks vs scripts: [when to use which]

## Data conventions
- [Column naming conventions]
- [How missing values are handled]
- [Data types and expected ranges]
- [Train/test/validation split strategy]

## Code conventions
- [How to structure a new model/experiment]
- [Logging experiments — MLflow / W&B / manual]
- [How to save/load models]
- [Reproducibility requirements — seeds, etc.]

## Do not
- [Approaches that have been tried and rejected]
- [Libraries that conflict with the existing stack]
```

---

## Quick Reference: Context Layer Cheat Sheet

| Information type | Layer | How to provide it |
|-----------------|-------|-------------------|
| Stack and versions | Project | CLAUDE.md |
| Architecture decisions | Project | CLAUDE.md |
| Coding conventions | Project | CLAUDE.md |
| "Never do X" rules | Project | CLAUDE.md |
| This session's task | Session | First message |
| Decisions made today | Session | Conversation |
| The specific file I'm editing | File | @mention / attach |
| A function I want matched | File | @mention / paste |
| Test output for a failing test | File | Paste inline |
| The error I'm debugging | File | Paste inline |

When in doubt: if you've explained it more than once across sessions, it goes in the project context file.