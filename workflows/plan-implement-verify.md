# Plan → Implement → Verify

This is the core loop. Everything else in this repo is a refinement of this loop.

The loop sounds obvious when you say it out loud — plan, build, check. Of course you should do that. But in practice, most vibe-coding sessions collapse into a single phase: implement. You open the chat, describe what you want, accept whatever comes back, and repeat. No planning, no verification. Just prompting and hoping.

That works fine for throwaway scripts and quick experiments. It doesn't work for anything you're going to maintain, ship, or hand to someone else. The plan-implement-verify loop is how you stay in control of AI-assisted work at scale.

---

## The Planning Phase

The planning phase is the part people skip because it feels like delay. It's not. It's the part that determines whether the next two hours are productive or wasted.

Here's the thing: AI models are extremely good at *how* questions. "How do I implement JWT authentication in Express?" — great question for an AI. They're terrible at *what* questions. "What should I build?" is a question only you can answer, and if you don't answer it before you start prompting, the AI will answer it for you, implicitly, through the choices it makes. Those choices will reflect what's common, not what's right for your situation.

### The Project Brief

Before starting any non-trivial AI-assisted work session, fill out a project brief. Not a long document — just enough to force clarity. This takes 10 minutes and regularly saves 2–3 hours of drift.

```markdown
## Session Brief — [date]

### What I'm building
One paragraph. Not what I want to feel like when I'm done. What I'm actually building.
Example: "A password reset flow for the existing Express/Postgres app. User enters email,
gets a token-based link, clicks it, sets new password. Token expires in 1 hour."

### What "done" looks like
Specific, testable outcomes. Not "it works" — what does "works" mean?
Example:
- POST /auth/forgot-password accepts email, creates token, sends email (mocked in dev)
- GET /auth/reset/:token validates token, returns 400 if expired or already used
- POST /auth/reset/:token accepts new password, updates user, invalidates token
- Existing auth tests still pass

### What I'm NOT doing
Explicitly scope out scope creep.
Example: Not building email templates, not adding 2FA, not refactoring the existing auth module.

### Key constraints
What does the AI need to know to not make wrong decisions?
Example: Using bcrypt already installed. Tokens in Postgres, not Redis. No external email
service yet — just log the email content to console in dev. Matches existing error format:
{ error: string, code: string }.

### Unknowns I need to resolve first
Things you'd have to look up or decide before the AI can help you.
Example: What's the token expiry strategy? (Decided: 1 hour, delete on use)
```

The key section is "What I'm NOT doing." That's the one people skip, and it's the one that prevents the AI from building you a full authentication overhaul when you asked for a password reset.

### Before You Start: The Pre-Prompt Checklist

After filling out the brief, ask yourself:

1. **Could I implement this myself if I had to?** Not "would I want to," but could you? If you genuinely don't understand the domain well enough to implement it, you also won't be able to verify the AI's output. Either learn enough to verify first, or use the AI to teach you before using it to build.

2. **Do I know where the code lives?** Which files, which modules, which services. If you don't know, spend five minutes with `grep` and `find` before you start prompting. Asking the AI to "find the right place to add this" in a large codebase is slow and error-prone.

3. **Do I know the existing patterns?** If you're adding to an existing codebase, the AI needs to match existing conventions — error handling, logging, naming, response format. Either tell it explicitly or show it examples.

4. **Have I checked if this already exists?** AI models will happily build you something that's already in your codebase. Before prompting, search for it.

---

## Decomposing Tasks

The biggest skill in AI-assisted development is knowing how to size a task. Too big and the AI loses the thread. Too small and the overhead of all the back-and-forth kills your momentum.

### What "too big" looks like

"Refactor the user authentication system to use JWTs instead of sessions."

This is too big because it requires the AI to:
- Understand the entire existing auth flow
- Make decisions about token storage, expiry, refresh strategy
- Change middleware, route handlers, and probably the database schema
- Handle backward compatibility with existing sessions
- Not break anything

By the time the AI has produced output for a task this large, you have hundreds of lines of code to review, multiple architectural decisions buried in the implementation, and no clear way to verify that the result is correct without running the whole thing. And when something's wrong — and something will be wrong — you have no idea where to look.

### What "too small" looks like

"Write a function that takes a JWT and returns the expiry timestamp."

This is technically fine, but if every prompt is this granular, you'll spend more time managing prompts than the task would have taken to write yourself. You're also losing the benefit of the AI's ability to reason about larger structures — it can't warn you about problems in the surrounding context when all it sees is a single utility function.

### The Goldilocks zone

The right task size is one where:
- You can describe what "done" looks like in 2–3 sentences
- The AI can hold the complete context in its working memory
- The output is reviewable in under 10 minutes
- It's independently testable

In practice, this usually means a single route handler, a single component, a single database migration, a single utility module. Not "the whole auth system" — "the token generation and storage logic."

**Examples:**

| Too big | Goldilocks | Too small |
|---------|-----------|-----------|
| Add authentication to the app | Implement the POST /auth/login route that validates credentials and issues a JWT | Write a function to validate an email format |
| Refactor the database layer | Convert the `users` query functions from raw SQL to the Kysely query builder | Rename a variable |
| Build a reporting dashboard | Build the SQL query and transformation logic for the monthly revenue report | Format a number as currency |
| Write tests for the API | Write integration tests for the /orders endpoints covering CRUD operations and error cases | Write one test case for a 404 response |

### Decomposing a real feature

Say you're adding authentication to a web app. The naive approach is to prompt: "Add JWT authentication to my Express app." The decomposed approach:

```
Task 1: Create the User model and migration
  - users table: id, email, password_hash, created_at, updated_at
  - Validation: email format, password minimum length
  - Don't build any routes yet

Task 2: Implement POST /auth/register
  - Accept email + password
  - Validate input (return 400 with specific errors)
  - Check email uniqueness (return 409 if exists)
  - Hash password with bcrypt
  - Insert user, return 201 with user id and email (no password)

Task 3: Implement POST /auth/login
  - Accept email + password
  - Return 401 with generic "invalid credentials" for both wrong email and wrong password
  - On success: issue JWT with userId and email as payload, 7-day expiry
  - Return token in response body

Task 4: Implement the auth middleware
  - Extract Bearer token from Authorization header
  - Validate and decode JWT
  - Attach decoded user to req.user
  - Return 401 for missing/invalid/expired tokens

Task 5: Protect existing routes
  - Add auth middleware to /api/* routes
  - Verify existing tests still pass
  - Add tests for 401 responses on protected routes
```

Five tasks instead of one. Each can be prompted, reviewed, and tested independently. If Task 3 has a bug, you know exactly where to look. You can also parallelize them if you're using multiple agents (see [`multi-agent.md`](./multi-agent.md)).

---

## The Implementation Phase

You have a plan and a decomposed task list. Now you're prompting. Here's how to do it without generating garbage.

### Writing a good implementation prompt

A good prompt has four things:

1. **Context**: What's the current state of the relevant code? Don't make the AI guess.
2. **Task**: What specifically do you want? Reference your brief.
3. **Constraints**: What choices has the AI already made for it? Format, patterns, libraries.
4. **Output spec**: What do you want back? Just the function? The whole file? Tests too?

Compare these two prompts for the same task:

**Weak prompt:**
```
Add a login endpoint to my Express app
```

**Strong prompt:**
```
I'm adding a login endpoint to an existing Express app.

Current state:
- Using Express 4, Postgres via pg-promise
- User model already exists: { id, email, password_hash, created_at }
- Existing routes follow this pattern: see src/routes/users.js (attached)
- Errors use this format: { error: string, code: string }
- bcrypt is installed for password hashing

Task:
Implement POST /auth/login in src/routes/auth.js
- Accept { email, password } in request body
- Validate both fields are present (400 if missing)
- Look up user by email
- Compare password with bcrypt.compare
- Return 401 with { error: "Invalid credentials", code: "AUTH_INVALID" } for both wrong
  email AND wrong password (don't leak which one failed)
- On success: return 200 with { token: <jwt>, user: { id, email } }
- JWT payload: { userId: user.id, email: user.email }, signed with JWT_SECRET env var, 7-day expiry

Don't write tests yet. Just the route handler.
```

The second prompt will produce something you can use in one shot. The first prompt will produce something generic that probably uses a different error format, maybe uses sessions instead of JWTs, and definitely doesn't match your existing code conventions.

### The output review checklist

Before you accept AI output, check five things:

**1. Does it match your existing patterns?**
Compare the AI's output to code that already exists in the codebase. Error handling format, logging style, async/await vs callbacks, import style. If the AI used `res.status(400).json({ message: "..." })` and your codebase uses `res.status(400).json({ error: "...", code: "..." })`, fix it before moving on. Don't let inconsistency accumulate.

**2. Are the edge cases handled?**
AI models are excellent at happy paths and mediocre at edge cases. For every piece of logic, ask: what happens if the input is null/empty/invalid? What happens if the database is down? What happens if the user doesn't exist? If those cases aren't handled, add them to the next prompt.

**3. Is there anything you don't understand?**
If you can't explain what a block of code does, don't accept it. Ask the AI to explain it. If the explanation doesn't make sense, the code is probably wrong. This isn't about ego — it's about being able to debug it later.

**4. Does it use the right libraries/APIs?**
AI models have training cutoffs and sometimes hallucinate API methods. For any method call that isn't trivially obvious, verify it against the actual docs. This is especially important for newer libraries.

**5. Could you have written it yourself in less time?**
If the answer is yes, the task was too small. Calibrate upward next time.

### Iteration

First output is rarely final. The prompting→reviewing→iterating loop usually takes 2–3 rounds for a Goldilocks-sized task. Here's how to iterate without losing your mind:

- **Be specific about what's wrong.** Not "this isn't right" — "the error response is using `message` but it should be `error`, and the 401 is returning 400."
- **Don't accept partial fixes.** If you asked for three changes and only two were made, say so.
- **Know when to restart.** If you're on iteration 5+ and still fighting the same fundamental issue, the prompt was wrong, not the model. See the next section.

---

## The Verification Phase

The AI's code is not your code until you've verified it. Verification isn't about distrust — it's about the fact that AI output has predictable failure modes, and a five-minute check catches the ones that would cost you an hour later.

### Lightweight verification workflow

#### For a new feature

1. **Read the output top to bottom.** Actually read it. Not skim it — read it. This catches the obvious errors that a glance misses.

2. **Trace the happy path manually.** Walk through the code as if you're the runtime. What happens when a valid request comes in? Does every step make sense?

3. **Trace at least one failure path.** Pick the most likely failure case (invalid input, resource not found, etc.) and trace it. Does the error handling actually fire? Does it return the right thing?

4. **Run it.** In a terminal, with real inputs. Not just the test suite — actually call the endpoint or invoke the function with real data.

5. **Check the tests.** If the AI wrote tests, read them. Are they testing the right things, or are they testing the implementation details? A test that imports an internal function and verifies its behavior is almost always worse than a test that calls the public interface.

#### For a refactor

1. **Diff the behavior, not the code.** What changed functionally? The structure changed — that's the point — but the inputs/outputs should be identical.

2. **Run the existing test suite.** If tests pass, that's a good sign. If they don't, understand why before changing them.

3. **Check for introduced dependencies.** Did the AI add a new library, a new global, a new environment variable? Is that intentional?

4. **Verify the interfaces.** Every public function that existed before should still exist with the same signature unless you explicitly asked to change it.

#### For a bug fix

1. **Reproduce the bug first.** Before you look at the fix, confirm you can reproduce the original bug. If you can't, you don't know if the fix worked.

2. **Apply the fix, reproduce the bug again.** If the bug is gone, great. If not, the fix didn't work regardless of what the code looks like.

3. **Check for regression.** The most common AI bug fix mistake is fixing the symptom while introducing a new problem. Run a broader test set than just the failing test.

4. **Understand the root cause.** Ask the AI to explain why the fix works. If it can't give a coherent explanation, the fix might be coincidentally working.

### What to do when verification fails

If you find a problem:
- Be specific in the next prompt about what went wrong and what the correct behavior should be
- Include the actual vs expected output
- If it's a logic error, walk the AI through your reasoning ("I'd expect X because Y, but the code does Z")

If the same problem recurs after two fix attempts, the AI doesn't understand something fundamental about the context. Stop iterating and either:
- Provide more context (show more of the surrounding code, explain the domain)
- Break the task into smaller pieces
- Fix it yourself and use the AI for the next task

---

## When to Stop and Restart

This is the hardest judgment call in AI-assisted development, because stopping feels like giving up. It's not. Starting fresh with better framing is almost always faster than continuing with a broken context.

### Signs you should restart

**You're fixing the AI's fixes.** You've done three or more rounds of "fix this specific issue" and each round introduces a new issue. This means the AI's mental model of the task is wrong at a level that iterating won't fix.

**The code is growing but not improving.** Each iteration adds more code rather than changing the existing code. This usually means the AI is patching around something it doesn't understand rather than fixing it.

**You've lost track of what the AI changed.** If you can't easily describe what's different from when you started, your review capability is gone. You can't verify something you can't track.

**The AI is contradicting itself.** It's doing something in one place that it explicitly said it was avoiding in another. The context has gotten corrupted.

**You're more confused than when you started.** If you understood the task better before you started prompting, the AI has made things worse, not better.

### How to restart well

Don't just open a new chat and paste the same prompt. Figure out what was wrong with the first approach:
- Was the task too big? Decompose it further.
- Was the context missing something? Add it explicitly.
- Was the prompt ambiguous? Tighten the output spec.
- Did the AI make a wrong assumption early on? State the correct assumption upfront.

A restart is a learning opportunity. Use it.

---

## Real Example: Adding Authentication to a Web App

Here's a complete walkthrough of the plan-implement-verify loop for a real task. This is condensed — a real session would have more back-and-forth — but the structure is accurate.

### The brief

```markdown
## Session Brief — 2024-01-15

### What I'm building
JWT authentication for an existing Express/Postgres note-taking app.
Register, login, and protected routes. No OAuth, no refresh tokens yet.

### What "done" looks like
- POST /auth/register creates user, returns JWT
- POST /auth/login validates credentials, returns JWT
- GET /notes requires valid JWT (currently unprotected)
- POST /notes requires valid JWT
- JWT contains userId, valid for 7 days
- Passwords hashed with bcrypt
- All new routes have integration tests

### What I'm NOT doing
- OAuth / social login
- Refresh tokens
- Email verification
- Password reset
- Role-based access control

### Key constraints
- Express 4.18, Postgres via node-postgres (pg), no ORM
- Existing error format: { error: string }
- bcrypt and jsonwebtoken already installed
- JWT_SECRET comes from process.env
- Existing routes in src/routes/ — see notes.js for patterns
- Tests use Jest + supertest

### Unknowns resolved
- Token storage: stateless JWTs only, no server-side sessions
- Password minimum length: 8 characters
- Email uniqueness: enforce at DB level with unique index
```

### Decomposition

```
Task 1: Migration — add users table
Task 2: User model — create/findByEmail functions
Task 3: POST /auth/register route
Task 4: POST /auth/login route
Task 5: Auth middleware
Task 6: Protect /notes routes
Task 7: Integration tests for all new routes
```

### Task 1 prompt: Migration

```
Create a database migration file at src/db/migrations/003_add_users.sql

Users table:
- id: SERIAL PRIMARY KEY
- email: VARCHAR(255) NOT NULL UNIQUE
- password_hash: VARCHAR(255) NOT NULL
- created_at: TIMESTAMP WITH TIME ZONE DEFAULT NOW()
- updated_at: TIMESTAMP WITH TIME ZONE DEFAULT NOW()

Also add a trigger to auto-update updated_at on row update.
Use the same pattern as the existing migrations (see 001_init.sql attached).
Just the SQL, no JavaScript.
```

**AI output:** A clean migration with the table, unique index, and updated_at trigger.

**Verification:** Read it. Confirmed: unique constraint on email, correct column types, trigger pattern matches existing migrations. Ran it against local dev DB — no errors.

### Task 2 prompt: User model

```
Create src/models/user.js — a user model module.

Uses the existing `db` instance from src/db/index.js (exported as default).

Functions needed:
- createUser(email, passwordHash) → returns created user row { id, email, created_at }
- findUserByEmail(email) → returns user row { id, email, password_hash } or null

Use parameterized queries. No ORM. Match the pattern in src/models/note.js (attached).
Don't hash the password here — accept the hash as input.
No error handling in the model — let errors bubble up to the route handler.
```

**AI output:** Clean model file, parameterized queries, matches existing patterns.

**Verification:** Read it. One issue: the `createUser` function returned the full row including `password_hash`. Updated prompt: "Modify createUser to only return `{ id, email, created_at }` — no password_hash in the return value." Fixed on next iteration.

### Task 3 prompt: Register route

```
Create POST /auth/register in src/routes/auth.js

Request body: { email: string, password: string }

Logic:
1. Validate email is present and valid format (basic regex is fine)
2. Validate password is at least 8 characters
3. Hash password with bcrypt (saltRounds: 10)
4. Call createUser(email, passwordHash) from src/models/user.js
5. If email already exists (pg unique violation, code '23505'), return 409:
   { error: "Email already registered" }
6. Sign JWT with { userId: user.id, email: user.email }, JWT_SECRET, expires in 7d
7. Return 201: { token: string, user: { id, email } }

On validation failure: 400 { error: "<specific message>" }
On unexpected error: let it bubble up (global error handler exists)

Look at src/routes/notes.js for the existing pattern. Match it exactly.
```

**AI output:** Route handler, mostly correct.

**Verification issues found:**
- Used `res.json()` instead of `res.status(201).json()` for the success response
- Email validation regex was too strict (rejected valid addresses)

**Second iteration prompt:**
```
Two fixes needed:
1. Success response should be res.status(201).json(...) not res.json(...)
2. Replace the email regex with a simpler check: just verify it contains @ and a dot
   after the @. We'll do proper validation at the DB level with the unique constraint.
```

Fixed immediately.

### Task 4 prompt: Login route

```
Add POST /auth/login to src/routes/auth.js (the file we just created)

Request body: { email: string, password: string }

Logic:
1. Validate both fields present (400 if missing)
2. findUserByEmail(email) — if user not found, return 401 { error: "Invalid credentials" }
3. bcrypt.compare(password, user.password_hash) — if false, return 401 { error: "Invalid credentials" }
   IMPORTANT: Same error message for wrong email and wrong password. Don't leak which one failed.
4. Sign JWT same as register: { userId, email }, 7d expiry
5. Return 200: { token: string, user: { id, email } }
```

**AI output:** Correct first try. Read it, traced the failure path, confirmed the same error message for both failure cases.

### Task 5 prompt: Auth middleware

```
Create src/middleware/auth.js — authentication middleware

- Extract Bearer token from Authorization header
- If header missing or not Bearer format: 401 { error: "Authentication required" }
- Verify with jwt.verify(token, process.env.JWT_SECRET)
- If invalid/expired: 401 { error: "Invalid or expired token" }
- If valid: attach decoded payload to req.user = { userId, email } and call next()

Keep it simple — just verification. No token refresh, no database lookup.
```

**AI output:** Correct. Verified by reading it — handles all three cases (missing, malformed, invalid).

### Task 6 prompt: Protect routes

```
Modify src/routes/notes.js to require authentication on all routes.

Import the auth middleware from src/middleware/auth.js
Apply it to all routes in this file using router.use(auth)

Don't change any of the route logic — just add the middleware. Show me the diff.
```

**AI output:** Three-line change. `router.use(auth)` added after the router definition. Verified nothing else changed.

### Task 7 prompt: Tests

```
Create src/__tests__/auth.test.js — integration tests for the auth routes

Use Jest and supertest (same as src/__tests__/notes.test.js which I'll attach).
Use a test database (the test setup in src/__tests__/setup.js handles this).

Cover:
- POST /auth/register: success case, duplicate email, missing fields, short password
- POST /auth/login: success case, wrong password, nonexistent email, missing fields
- GET /notes without token: should now return 401
- GET /notes with valid token: should return 200 (create a test user first)

Don't mock the database — these are integration tests. The setup file handles teardown.
```

**AI output:** Comprehensive test file.

**Verification:** Ran `jest src/__tests__/auth.test.js`. 14 tests, 2 failing.
- One test was using the wrong assertion for the 409 case
- One test wasn't cleaning up the user it created, causing a uniqueness conflict with another test

**Fix prompt:**
```
Two issues in the test file:
1. The duplicate email test is asserting expect(res.body.error).toBe("Email already exists")
   but the actual message is "Email already registered"
2. The login tests are failing because the register test created a user that conflicts.
   Add a beforeEach that clears the users table (there's a helper in setup.js: clearTable('users'))
```

Fixed. Ran again: 14 passing.

### Post-session review

Total time: about 90 minutes. The whole auth system, with tests, in 7 focused prompts. The key wasn't finding the right magic prompt — it was the decomposition. Each task was small enough to verify in under 10 minutes, and finding the 2–3 issues in each step was straightforward because there was a limited surface area to check.

The alternative — "add JWT authentication to my Express app" — would have produced 400 lines of code that sort of worked but had subtle issues buried everywhere, would have taken longer to review, and would have been a nightmare to debug.

---

## Summary

The loop:

1. **Plan** — fill out the brief before prompting. Know what done looks like.
2. **Decompose** — Goldilocks-sized tasks. One route, one model, one migration.
3. **Prompt** — context, task, constraints, output spec.
4. **Review** — five-point checklist before accepting.
5. **Verify** — run it, trace the paths, check the edges.
6. **Iterate or restart** — specific fixes for specific problems. Know when to stop.

This isn't slower than just prompting. It's faster, because you're not spending two hours debugging something that should have taken twenty minutes to get right the first time.