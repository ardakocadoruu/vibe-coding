# Good Practices

Ten practices that consistently produce better outcomes. These aren't rules — they're techniques that work, documented with enough detail to actually use them.

The framing matters: these aren't the opposite of the anti-patterns. They're not "don't do the bad things." They're affirmative habits that experienced practitioners have developed through trial and error. You can follow these even if you're doing some of the anti-patterns. Start here if you want to improve.

---

## 1. The Daily Context Refresh

Every session, before you write a single prompt, spend five minutes updating your context file.

Not because the AI needs it (though it does). Because you need it. Writing down the current state of a project forces you to notice things: decisions that were made and need to be recorded, constraints that have changed, patterns you've established that the AI should follow.

### What it looks like

```markdown
# CLAUDE.md — last updated [date]

## What this project is
A REST API for a task management app. Node 20, Express 4.18,
PostgreSQL 15, TypeScript strict mode.

## Current state
Auth is complete (JWT, RS256, 1h expiry). User model is complete.
Task model is in progress — basic CRUD done, assignments not yet implemented.

## What we're building next
Task assignments: a task can be assigned to multiple users.
Junction table: task_assignments (task_id, user_id, assigned_at, assigned_by)

## Decisions made this week
- Soft delete for tasks (deleted_at timestamp), not hard delete
- Assignments use user IDs not emails (emails can change)
- No notifications yet — that's v2

## Conventions
- Result<T, E> pattern for error handling, not throw
- Logger from src/utils/logger.ts, not console
- 2-space indentation, single quotes, no semicolons
- All DB queries go in src/db/ directory
```

This file grows over time. Keep it under 200 lines — if it's longer, it has noise that's hurting the signal.

### Why it works

The AI gets accurate context about what exists. You get clarity about where you're going before you start typing prompts. Decisions that were made in previous sessions don't get relitigated because they're written down. The fifteen minutes you spend on this over a week saves an hour of confused AI output.

### When to refresh

Before every session. Every time a significant decision is made. When the stack changes. When a feature is completed (mark it done, describe what was built).

---

## 2. The Specification-First Approach

Before asking for any implementation, write a spec. Not a full requirements document. A one-page description of what you're building, what it needs to do, and what it doesn't need to do.

The spec doesn't have to be perfect. It has to be specific.

### The structure that works

```markdown
## Feature: [name]

### What it does
[2-3 sentences. Describe the behavior from the user/caller's perspective.]

### Inputs
[What goes in. Where does each input come from? Is it trusted?]

### Outputs
[What comes out. What format? What on success, what on failure?]

### Constraints
[What must be true: performance, security, compatibility, backwards compat]

### What's out of scope
[Explicitly list things that might seem related but aren't part of this]

### Integration points
[What existing code does this touch? What does it depend on?]
```

### The test

Read your spec. If you could implement this without AI help from just this description, the spec is good enough. If there are still open questions — answer them in the spec before prompting.

### Why it works

Specification forces decisions. Prompting without specification defers decisions to the AI, which makes choices based on training data averages rather than your specific situation. The spec makes those decisions explicitly, before code exists.

It also gives you a review artifact. When AI produces code, you check it against the spec: does it handle this input? Does it produce the right output on failure? Is this constraint satisfied? Without a spec, "review" means reading code and hoping your intuition catches problems. With a spec, it means checking a list.

---

## 3. The Incremental Feature Approach

One vertical slice at a time. Build it end-to-end. Test it. Commit it. Then build the next slice.

"Vertical slice" means: pick the narrowest useful piece of a feature and implement it completely — from the API endpoint to the database query to the response format. No stubs, no TODO comments, no "we'll handle errors later."

### What this looks like in practice

**Feature:** Task assignment system

**Don't do this:**
- Session 1: All the database schema changes
- Session 2: All the service layer functions
- Session 3: All the API routes
- Session 4: Integration

**Do this:**
- Session 1: Assign a task to one user — schema, service function, endpoint, tests
- Session 2: Get all assignments for a task — the query, endpoint, tests
- Session 3: Remove an assignment — soft delete logic, endpoint, tests
- Session 4: Bulk assignment — extend the pattern from session 1

Each session produces something working. You can test it, use it, and the next session is grounded in real code that exists.

### Why it works

Bugs surface at integration time. If you build everything in layers and integrate at the end, you discover all the bugs at once, after everything is written, when fixing one thing breaks three others. Vertical slicing means you integrate one thing at a time. Problems are smaller and isolated.

It also keeps momentum. A session that ends with "committed working code" feels different from a session that ends with "wrote a lot of code that will work when we finish the other layers." Momentum matters for multi-day projects.

---

## 4. The Verification Checkpoint

After every AI-generated function or meaningful code block, stop. Verify before moving on.

This is distinct from anti-pattern #3 (Trust But Don't Verify) — that anti-pattern is about the habit of never verifying. This practice is about building in a checkpoint as part of the workflow.

### The checkpoint

For every AI implementation, before you move to the next prompt:

1. **Read the code.** Not to understand every line. To check: does this do what I asked? Are there any obvious issues? Does the error handling make sense?

2. **Run the tests that exist.** Even if you're not writing new tests yet, the existing suite should still pass.

3. **Exercise the happy path manually.** Call the endpoint, run the function, check the output. Just once.

4. **Check the edge cases the spec called out.** If you specified "return 404 if user not found" — manually verify that case. Thirty seconds.

5. **Check what the code does on error.** What happens if the database call throws? What happens if the input is malformed? The AI's error handling is often the weakest part.

### The time cost

Three to five minutes per checkpoint. On a two-hour session with ten implementation steps, that's maybe thirty minutes of verification. The bugs you catch are each worth more than thirty minutes to debug after the fact.

### What to look for specifically

- Functions that return `undefined` in paths where they should return `null` or throw
- Error handling that logs but doesn't propagate (callers think it succeeded)
- Type assertions (`as SomeType`) that paper over type mismatches
- Missing `await` on async calls (code runs, async errors disappear)
- Input validation that exists for the happy path but not the error paths

---

## 5. Keeping Humans in the Loop on Architecture Decisions

Use AI for planning conversations. Don't let AI make architectural decisions.

This is nuanced. AI is excellent at surfacing tradeoffs, describing approaches, listing constraints you hadn't thought of. Use it for all of that. The decision — "we're going this way" — should be yours.

### What AI-assisted architecture looks like

```
You: "I need to add real-time notifications to this app. The app is
     a task manager, users need to see when tasks are assigned to them.
     What are my options? I'm on Node 20 with an existing REST API,
     PostgreSQL database, maybe 1,000 concurrent users at peak."

AI:  [explains WebSockets, SSE, polling, long-polling with tradeoffs]

You: "What are the failure modes of WebSockets at 1,000 concurrent
     users with a single Node process?"

AI:  [explains connection limits, memory per connection, horizontal
     scaling complications]

You: "If I need to scale horizontally later, what's the cleanest path?"

AI:  [explains Redis pub/sub adapter for Socket.io, sticky sessions, etc.]
```

After this conversation, you make the call: WebSockets now with Redis adapter ready to add when needed. You understood the tradeoffs. The AI gave you information.

### Why this matters

Architecture decisions have long time horizons. You'll live with this decision for years. If you let AI make it implicitly, by just implementing whatever approach it defaults to, you may not understand why it was made. You won't know when it's causing problems. You won't know what the migration looks like when you need to change it.

Own the architecture. Use AI to inform the decision.

---

## 6. The Minimal Viable Context File

Write a CLAUDE.md (or equivalent) for every project. Keep it under 200 lines. Update it regularly.

The "minimal viable" part matters. Longer is not better. Context files that try to document everything become noise. The AI tries to satisfy all instructions simultaneously, which means important constraints get diluted.

### What to include

**Must-have:**
- What the project is (2-3 sentences)
- Technology stack with versions
- Directory structure for the relevant areas
- Error handling and logging patterns
- Naming conventions

**Should-have:**
- Current state (what's done, what's in progress)
- Upcoming work
- Decisions that were made and why
- Common patterns with examples

**Leave out:**
- Things the AI could figure out by reading the code
- Aspirational standards you don't actually follow consistently
- Detailed documentation of every module (link to docs instead)
- Historical decisions that are no longer relevant

### An example that works

```markdown
# Project: TaskFlow API

## Stack
Node 20 / Express 4.18 / TypeScript 5 strict / PostgreSQL 15 / Jest 29

## What it is
Task management REST API. Single-tenant for now.
Auth: JWT RS256, 1h expiry, refresh tokens stored in DB.

## Directory structure
src/
  routes/       — Express routers, thin, call services
  services/     — Business logic, return Result<T, AppError>
  db/           — Database queries, return raw data
  middleware/   — Auth, validation, error handling
  types/        — Shared TypeScript types

## Error handling
Services return Result<T, AppError> (see src/types/result.ts).
Routes unwrap Results and send HTTP responses.
Never throw from services. Never catch in routes.

## Conventions
- 2 spaces, single quotes, no semicolons
- Explicit return types on all exported functions
- Zod for all input validation (schemas in src/schemas/)
- DB queries use parameterized statements only, no string concat
```

That's 35 lines and it's more useful than 200 lines would be.

---

## 7. The "Slow Down to Speed Up" Mindset

The fastest path through a complex AI session is often to stop and write more before you prompt.

This is counterintuitive. You're in flow, the AI is producing code, you want to keep going. The instinct is to push through ambiguity. "We'll figure it out as we go." But ambiguity that goes into a prompt comes out as assumptions in the code — assumptions you'll discover are wrong when you try to integrate.

### The moments to slow down

**When you're about to prompt for something and you're not entirely sure what you want.** Stop. Write the spec first. Five minutes of spec writing is worth thirty minutes of iteration.

**When AI's last response didn't feel right.** Don't just prompt for the fix. Understand why it went wrong. Was the prompt ambiguous? Was the context missing something? Fix the prompt, not just the output.

**When you're on the fourth iteration of the same thing.** If you've prompted three times for the same function and it's still not right, the prompt is the problem. Stop, rewrite the prompt from scratch with more specificity. The fifth iteration won't be different from the fourth.

**When a session has been going for more than two hours.** Take a break. Read what was produced. Make sure the overall direction is still right before continuing.

### The math

An hour of careful prompting with specification, verification, and iteration produces more working code than two hours of fast prompting and debugging. This is consistently true once projects get beyond toy complexity.

---

## 8. Review Before Commit, Always

Every diff gets read before it gets committed. No exceptions.

This sounds obvious. It's routinely violated. Especially when the AI's implementation "basically did what I asked" and you're in a hurry. Especially when you've been in a long session and you're tired. Especially when a test run passed.

### What a real review looks like

Not a skim. Not a scroll. A read.

For each file changed:
- What did this file do before? What does it do now?
- Does the change make sense in the context of the surrounding code?
- Does the error handling cover what needs to be covered?
- Is anything being silently dropped (caught errors, unchecked returns)?
- Are there any new dependencies, environment variables, or configuration?
- Did the AI modify anything you didn't ask it to modify?

That last one matters. AI sometimes makes "helpful" changes to surrounding code — fixing a bug it noticed, refactoring a function it found awkward, updating an import. These changes may be correct. They may not be. They weren't asked for, so they didn't go through your intent filter.

### The commit message as a review tool

Write the commit message before you push. Describe specifically what changed and why. If you can't describe it — if "added auth stuff" is the best you can do — you don't understand the diff well enough to commit it. Read it again.

A good commit message:
```
Add JWT refresh token rotation

- Access tokens expire in 1h, refresh tokens in 30d
- On refresh, old token is immediately invalidated (rotation)
- Refresh tokens stored in DB with user_id and expiry
- Failed refresh returns 401, not 403 (triggers client re-login)

Fixes the session expiry UX issue — users were getting logged out
without warning every hour.
```

Writing this confirmed you understood what was committed. That's the point.

---

## 9. Building AI Muscle Memory: What to Delegate vs. What to Own

Over time, you develop intuition about which tasks AI does well and which it doesn't. Codifying that intuition makes you faster.

This is personal — it depends on your stack, your project, your preferences. But there are patterns that hold across most practitioners.

### Delegate freely

- **Boilerplate:** CRUD endpoints for an established pattern, test scaffolding, type definitions from a schema
- **Transformations:** convert this data structure to that one, serialize/deserialize, map over collections
- **Documentation:** docstrings, README sections, inline comments for complex logic you've already written
- **Regular expressions:** describe what you need to match, let AI write and test the regex
- **SQL queries:** describe the query in plain language, let AI write it, verify it
- **Configuration files:** Docker, CI/CD, webpack, tsconfig — describe the requirements

### Delegate with oversight

- **Business logic:** AI will implement it correctly for the happy path. Verify edge cases.
- **Test cases:** AI often writes tests that confirm the implementation exists, not tests that verify correct behavior. Review what each test is actually checking.
- **Refactoring:** AI refactoring can introduce subtle behavioral changes. Diff carefully.
- **Integration code:** AI doesn't know how the pieces interact. Verify the integration points.

### Own these

- Architecture decisions
- Security model: threat modeling, auth design, authorization logic
- Data model: schema decisions have long-term consequences AI doesn't account for
- Test strategy: deciding what needs tests, what coverage is sufficient
- Production incidents: AI can help with diagnosis but the judgment calls are yours

### Building the muscle memory

After every session, note one thing that worked and one thing that didn't. After a month, you'll have a personal map of where AI is reliable in your specific context. Use it.

---

## 10. The "Explain It Back to Me" Technique

Before moving on from any significant AI implementation, ask the AI to explain what it built.

```
"Before I review this, walk me through what this code does.
Explain the main flow, the error cases you handled, and the
assumptions you made that I should verify."
```

### What this technique does

**It catches AI mistakes.** When the AI explains its own code, it sometimes catches errors in the explanation. "Actually, that's not right — I return undefined there when I should return null." You get a fix before you even read the diff.

**It surfaces hidden assumptions.** The AI made choices you didn't specify. When it explains them, you learn what they were. "I assumed the user_id would be from the authenticated session, not from the request body." Good assumption — but now you can verify it's actually implemented that way.

**It gives you a mental model before you read code.** Reading code with a mental model of what it's supposed to do is faster than reading code cold. The explanation is the mental model.

**It confirms the AI understood the task.** If the explanation doesn't match what you asked for, the implementation probably doesn't either. Better to know before reviewing the code.

### Example exchange

```
You: "Explain back to me what the rate limiting middleware does."

AI:  "The middleware tracks requests per IP address using an in-memory
     Map. Each entry stores the count and the window start time. On each
     request, it checks if the count exceeds the limit within the current
     window. If so, it returns 429.

     I should mention: I used an in-memory Map, which means rate limits
     are per-process — if you're running multiple Node instances, each
     has its own counter. At scale you'd want Redis. I also didn't add
     cleanup of expired Map entries, so memory will grow. For a
     production implementation you'd want a TTL mechanism."

You: [Now you know the limitations before you read a line of code.
     You can decide if in-memory is acceptable for now.]
```

The AI gave you the architecture review and identified two production concerns, before you asked for them. You got more value from one "explain it back" prompt than you would have from reading the code yourself.

---

## Putting These Together

These ten practices aren't meant to be followed one at a time. They compose into a workflow:

**Before starting a session:**
- Refresh the context file (practice 1)
- Write the spec for what you're building (practice 2)

**During the session:**
- Work one vertical slice at a time (practice 3)
- Use AI for planning conversations, decide yourself (practice 5)
- After each implementation: explain it back (practice 10), then verify it (practice 4)
- Know what to delegate and what to own (practice 9)
- Slow down when you feel friction (practice 7)

**After the session:**
- Review the full diff before committing (practice 8)
- Update the context file with decisions made and state changes (practice 1)

Start with the context file (practice 1) and the verification checkpoint (practice 4). Those two give you the most improvement for the least habit change. Add the rest as you get comfortable.

---

*Good practices aren't what separates good vibe coders from bad ones. Recognizing when to apply them is.*