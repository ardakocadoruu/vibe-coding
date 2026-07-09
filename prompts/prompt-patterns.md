# Prompt Patterns Catalog

Named, reusable prompt structures for AI-assisted development. Each pattern covers:

- **Name** and one-line description
- **When to use it**
- **The pattern template** (with `[PLACEHOLDERS]`)
- **A real example**
- **Common mistakes** with this pattern
- **Variations**

---

## Table of Contents

1. [The Specification First Pattern](#1-the-specification-first-pattern)
2. [The Test Before Implementation Pattern](#2-the-test-before-implementation-pattern)
3. [The Explain Then Fix Pattern](#3-the-explain-then-fix-pattern)
4. [The Stepwise Decomposition Pattern](#4-the-stepwise-decomposition-pattern)
5. [The Persona Pattern](#5-the-persona-pattern)
6. [The Constraint Injection Pattern](#6-the-constraint-injection-pattern)
7. [The Rubber Duck Pattern](#7-the-rubber-duck-pattern)
8. [The Code Review Pattern](#8-the-code-review-pattern)
9. [The Migration Pattern](#9-the-migration-pattern)
10. [The Minimal Reproduction Pattern](#10-the-minimal-reproduction-pattern)
11. [The Context Seeding Pattern](#11-the-context-seeding-pattern)
12. [The Anti-Hallucination Pattern](#12-the-anti-hallucination-pattern)

---

## 1. The Specification First Pattern

**Write the spec before the code.**

### When to use it

Any time you're about to ask for a non-trivial piece of implementation — a new feature, an API endpoint, a data model, a service. Basically: if you'd write a ticket for it, write a spec first.

The Specification First pattern is especially valuable when:
- You're not 100% sure what you want yet
- The feature touches multiple parts of the system
- You'll be the one reviewing and maintaining the output
- The AI has gone in the wrong direction on similar tasks before

### The Pattern Template

```
I need to [FEATURE_OR_TASK].

Before writing any code, write a specification for this. The spec should cover:
- What it does (behavior from the user's or caller's perspective)
- What it does NOT do (explicit scope limits)
- Inputs and outputs (types, shapes, edge cases)
- Error conditions and how they're handled
- Dependencies on other parts of the system
- Anything you're assuming that I should verify

Use plain language. No code yet. I'll confirm the spec before we implement.

Context:
[RELEVANT_CONTEXT — tech stack, existing patterns, constraints]
```

### Real Example

```
I need to add rate limiting to our Express API.

Before writing any code, write a specification for this. The spec should cover:
- What it does (behavior from the user's or caller's perspective)
- What it does NOT do (explicit scope limits)
- Inputs and outputs (types, shapes, edge cases)
- Error conditions and how they're handled
- Dependencies on other parts of the system
- Anything you're assuming that I should verify

Use plain language. No code yet. I'll confirm the spec before we implement.

Context:
- Express 4.x, TypeScript
- We use Redis already (ioredis client)
- Auth middleware runs before route handlers
- We need per-user limits, not per-IP
- We're not using any rate limiting library yet
```

After the AI writes the spec, read it carefully. If something is wrong, fix it now — not after 200 lines of code are generated. Then follow up with: "Looks good. Now implement it following this spec exactly."

### Common Mistakes

**Not reading the spec.** The whole point is to catch misunderstandings early. If you skim it and say "looks good" without reading it, you've wasted the exercise.

**Spec that's too vague.** "Add rate limiting" produces a vague spec. "Add per-user rate limiting using our existing Redis client, with configurable limits per route, returning 429 with a Retry-After header" produces a useful spec. Put in what you know upfront.

**Skipping the "does NOT do" section.** This is where half the misunderstandings live. The AI will make scope assumptions. Surface them.

**Implementing before confirming.** If you ask for spec + code in one prompt, the spec becomes a formality the AI writes to justify the code it already planned. Keep them separate.

### Variations

**Spec-then-review:** After getting the spec, send it to a different session (or ask the same session) to poke holes in it before implementing.

**Spec-then-test:** Use the spec to write tests first (see Pattern 2), then implement. The spec becomes your test oracle.

**Abbreviated spec:** For smaller tasks, just ask for a bulleted summary of assumptions and scope instead of a full spec. Still valuable, much faster.

---

## 2. The Test Before Implementation Pattern

**Ask for tests first, then implementation.**

### When to use it

When you want implementation that's actually testable, not just implementation that happens to have tests stapled on afterward. The two are very different.

Use this pattern when:
- Correctness is more important than speed of generation
- The function has clear inputs and outputs (pure or nearly pure)
- You want to constrain the implementation by its interface, not vice versa
- You've been burned by AI generating implementations that are hard to test

### The Pattern Template

```
I need to implement [FUNCTION_OR_MODULE].

Step 1: Write tests for this. Use [TEST_FRAMEWORK]. Write tests for:
- The happy path
- Edge cases: [LIST_SPECIFIC_EDGE_CASES]
- Error conditions: [LIST_ERROR_CONDITIONS]

Do not implement [FUNCTION_OR_MODULE] yet. Just write the tests. Use a placeholder/stub
for the actual implementation so the test file is valid.

I'll review the tests, then ask you to implement.

Interface:
[FUNCTION_SIGNATURE_OR_API_CONTRACT]

Context:
[TECH_STACK, EXISTING_PATTERNS]
```

### Real Example

```
I need to implement a `parseConnectionString` function.

Step 1: Write tests for this. Use Jest + TypeScript. Write tests for:
- The happy path (valid postgres connection string)
- Edge cases: missing optional fields (port defaults to 5432, no password, no query params)
- Error conditions: completely invalid string, missing required fields (host, dbname), malformed format

Do not implement parseConnectionString yet. Just write the tests. Export an empty stub
function so the test file is valid.

I'll review the tests, then ask you to implement.

Interface:
function parseConnectionString(connectionString: string): {
  host: string;
  port: number;
  database: string;
  username: string;
  password?: string;
  ssl?: boolean;
}
// Throws ParseError if invalid

Context:
- TypeScript strict mode
- Jest with ts-jest
- Error class ParseError already exists in src/errors.ts
```

### Common Mistakes

**Letting the AI generate implementation anyway.** Some models will write the tests and then say "and here's the implementation" at the end. Tell it explicitly: stop after tests. If it sneaks in an implementation, delete it and start fresh — the implementation will already be biased toward making those specific tests pass in a specific way.

**Not specifying the interface.** If you don't give the AI the function signature, it'll invent one. Then you'll have tests for a function with a different interface than what you wanted.

**Vague edge cases.** "Edge cases" as a standalone instruction produces obvious cases the AI already knew. Spell out the specific behaviors you care about.

**Skipping the review.** If you don't read the tests before asking for implementation, you've lost the value of the pattern. The tests are a specification. Read them.

### Variations

**Test-first for APIs:** Instead of function signatures, give it an OpenAPI-style description. Ask for integration test stubs (supertest, pytest, etc.) before the handler code.

**Mutation testing variant:** After getting implementation, ask "What tests would catch bugs that I'm missing?" This often surfaces untested branches.

**Contract tests first:** For shared interfaces between services, write contract tests before either side is implemented.

---

## 3. The Explain Then Fix Pattern

**For debugging: make the AI explain what it thinks is wrong before fixing anything.**

### When to use it

Any time you're debugging. This is the most consistently valuable pattern in this catalog because it forces the AI to commit to a hypothesis before writing code — and a wrong hypothesis is much faster to correct than wrong code.

Use this especially when:
- You don't understand the bug yourself
- The bug is subtle (race condition, off-by-one, encoding issue)
- You've already tried one fix that didn't work
- The AI has previously "fixed" the same bug in a way that just moved it

### The Pattern Template

```
I have a bug. Before you write any fix, explain what you think is happening.

Bug description:
[WHAT_YOU_EXPECTED vs WHAT_ACTUALLY_HAPPENED]

Relevant code:
[CODE_SNIPPET]

Error output / logs:
[ERROR_MESSAGE_OR_LOG_OUTPUT]

Explain:
1. What you think the root cause is
2. Why you think that (what in the code points to it)
3. What you think the correct fix is (describe, don't code it yet)
4. What you're uncertain about

I'll tell you if your explanation sounds right, then you can write the fix.
```

### Real Example

```
I have a bug. Before you write any fix, explain what you think is happening.

Bug description:
Expected: Users who log in via OAuth get a session cookie set.
Actual: The cookie is set on the server (I can see it in the Set-Cookie header),
but the browser never stores it and subsequent requests come in unauthenticated.

Relevant code:
// Express session config
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: true,
    httpOnly: true,
    sameSite: 'strict'
  }
}));

// OAuth callback handler
router.get('/auth/callback', async (req, res) => {
  const user = await exchangeCodeForUser(req.query.code);
  req.session.userId = user.id;
  res.redirect('/dashboard');
});

Error output / logs:
No error. Set-Cookie header present in response. Cookie absent in subsequent requests.

Explain:
1. What you think the root cause is
2. Why you think that (what in the code points to it)
3. What you think the correct fix is (describe, don't code it yet)
4. What you're uncertain about

I'll tell you if your explanation sounds right, then you can write the fix.
```

The correct answer here: `sameSite: 'strict'` blocks cookies on cross-origin redirects, which OAuth always is. The AI should catch this from the code alone.

### Common Mistakes

**Asking for fix and explanation together.** "Explain and fix this bug" defeats the purpose. The AI writes the fix first (internally) and the explanation justifies it. Keep them separate.

**Not actually evaluating the explanation.** The explanation is your checkpoint. If it sounds wrong, say so and push back. The AI will revise. The back-and-forth is the value.

**Giving too much or too little code.** Too much code and the AI drowns. Too little and it can't reason. Give the minimal relevant slice: the error, where it originates, and the setup/config that affects it.

**Accepting "I'm not sure" as an explanation.** Push for specificity. "I'm not sure, but it could be X or Y" is not a committed hypothesis. Ask it to rank its hypotheses and explain each.

### Variations

**The Premortem variant:** Before writing any feature, ask "What are the three most likely ways this implementation could fail or produce wrong results?" Forces anticipation of failure modes.

**The Diff variant:** When a bug appears after a change, give it the git diff and ask which change introduced the bug and why, before fixing.

**The Logs First variant:** Give only logs (no code) and ask what kind of code structure could produce these logs. Then show the code. Useful when you suspect your mental model is wrong.

---

## 4. The Stepwise Decomposition Pattern

**Break complex tasks down iteratively, one step at a time.**

### When to use it

When the task is too large to do well in one shot. This is most tasks that are actually interesting.

Signs you need this pattern:
- The feature touches 4+ files
- You can't describe what "done" looks like in one sentence
- You've tried one-shot and gotten something technically correct but architecturally off
- The task involves decisions that depend on earlier decisions

### The Pattern Template

```
I need to [COMPLEX_TASK].

Don't implement anything yet. Instead:
1. Break this down into sequential steps
2. For each step, identify: what you'll build, what decisions need to be made,
   what I should review before you continue
3. Ask me any clarifying questions before you start

I want to go step by step, reviewing at each checkpoint. Start with step 1 only
after I've confirmed the plan.

Context:
[TECH_STACK_AND_CONSTRAINTS]

End goal:
[WHAT_DONE_LOOKS_LIKE]
```

### Real Example

```
I need to add a Stripe subscription billing system to our Next.js app.

Don't implement anything yet. Instead:
1. Break this down into sequential steps
2. For each step, identify: what you'll build, what decisions need to be made,
   what I should review before you continue
3. Ask me any clarifying questions before you start

I want to go step by step, reviewing at each checkpoint. Start with step 1 only
after I've confirmed the plan.

Context:
- Next.js 14 with App Router, TypeScript
- PostgreSQL via Prisma
- Auth via NextAuth
- No existing billing code
- Need to support monthly and annual plans

End goal:
Users can subscribe to a plan, are billed monthly/annually via Stripe, can
upgrade/downgrade, and we handle webhook events to keep subscription status in sync.
```

### Common Mistakes

**Letting it generate the whole plan and all code at once.** "Break it down then implement each step" just produces a long response. The value of this pattern is the pause between steps.

**Not answering clarifying questions thoroughly.** When the AI asks clarifying questions, answer them. Those questions reveal what the AI doesn't know — which is exactly what it will get wrong if you don't answer.

**Skipping checkpoints.** "Looks good, keep going" without reading the step output defeats the purpose. Each checkpoint is a cheap correction opportunity.

**Too many steps.** If the decomposition has 15 steps, something's wrong. Either the task is too large or the granularity is too fine. Aim for 4-7 meaningful steps.

### Variations

**The Skeleton First variant:** Ask for the skeleton (interfaces, function stubs, file structure) before any implementation. Review, then fill in.

**The Outside-In variant:** Start with the outermost interface (the API endpoint, the CLI command, the React component) and work inward. Each step goes one layer deeper.

**The Milestone variant:** Instead of steps, define milestones. "Milestone 1: data model. Milestone 2: service layer. Milestone 3: API. Milestone 4: UI." Each milestone is independently reviewable.

---

## 5. The Persona Pattern

**Set a specific expert role before asking for work.**

### When to use it

When the task has a strong perspective that should inform every decision — code review, architecture, security, accessibility, performance. Personas focus the AI's opinion center of gravity.

Effective for:
- Code review with a specific lens
- Architecture feedback
- Getting opinions, not just facts
- Security or accessibility audits

### The Pattern Template

```
You are [SPECIFIC_EXPERT_ROLE].

[ONE_OR_TWO_SENTENCES_EXPANDING_THE_ROLE — what they care about, what they won't
compromise on, how they communicate]

[TASK_DESCRIPTION]

[MATERIAL_TO_WORK_ON]
```

### Real Example

```
You are a senior backend engineer at a fintech company who has been burned by data
consistency bugs more than once.

You care deeply about transactional integrity, idempotency, and graceful failure.
You are deeply skeptical of any code that does multiple writes without a clear rollback
strategy. You give direct feedback — you don't soften criticism, but you explain your
reasoning.

Review this payment processing function for correctness and reliability. Identify every
place where a partial failure could leave data in an inconsistent state.

async function processPayment(orderId: string, amount: number) {
  const charge = await stripe.charges.create({ amount, currency: 'usd' });
  await db.orders.update({ id: orderId, status: 'paid', chargeId: charge.id });
  await db.inventory.decrement({ orderId });
  await emailService.send({ template: 'receipt', orderId });
}
```

### Common Mistakes

**Generic personas.** "You are an expert developer" doesn't change anything. The AI already thinks it's an expert developer. Specificity is everything: role, company type, values, communication style.

**Persona without task focus.** A "performance-focused engineer" reviewing security code will drift toward performance observations. Match the persona to what you actually need.

**Forgetting the persona mid-conversation.** In long sessions, the persona fades. Remind it: "Staying in your role as the security-focused engineer, what do you think of this?"

**Using persona for factual questions.** Personas are for opinions, perspectives, and trade-offs. They don't help with "what's the syntax for X" and can actually introduce bias there.

### Variations

**The Devil's Advocate variant:** "You are an engineer who thinks the approach I'm about to describe is a mistake. Push back on everything. I'll defend it." Good for stress-testing your own ideas.

**The Skeptical Reviewer variant:** "You are a code reviewer who automatically flags any abstraction that isn't clearly necessary, any magic numbers, and any function longer than 30 lines."

**The Future Maintainer variant:** "You are an engineer who will inherit this codebase six months from now. You know nothing about the original developer's intentions. Review this for clarity."

---

## 6. The Constraint Injection Pattern

**Hardcode specific requirements upfront to prevent AI drift.**

### When to use it

When you know the AI will make certain choices you don't want — adding a library you're not using, abstracting too early, using a pattern that doesn't fit your codebase — inject explicit constraints before it starts.

Use this pattern when:
- You have strong opinions about how something should be done
- The task has a "naive" solution that's wrong for your context
- You've seen the AI make the same wrong choice more than once

### The Pattern Template

```
[TASK_DESCRIPTION]

Hard constraints — do not deviate from these:
- [CONSTRAINT_1]
- [CONSTRAINT_2]
- [CONSTRAINT_3]

Do not:
- [ANTI_PATTERN_1]
- [ANTI_PATTERN_2]

Use:
- [REQUIRED_APPROACH_OR_LIBRARY_1]
- [REQUIRED_APPROACH_OR_LIBRARY_2]

[CONTEXT]
```

### Real Example

```
Implement a simple in-memory job queue for our background task runner.

Hard constraints — do not deviate from these:
- No new dependencies. Only Node.js built-ins.
- The queue must be a class with a clearly defined interface, not a collection of functions.
- Error handling must be explicit — no swallowing errors silently.
- Jobs must be retryable — the interface must support configuring max retries per job.

Do not:
- Add Bull, BullMQ, or any Redis-based queue — we're not adding Redis to this service.
- Use EventEmitter as the primary mechanism — we tried this and it made testing hard.
- Add TypeScript generics more complex than Job<T>.

Use:
- TypeScript with strict mode
- A simple array as the backing store
- Async/await throughout — no callbacks

Context:
This is for a lightweight internal service. It will run under 100 concurrent jobs.
It doesn't need to survive process restarts.
```

### Common Mistakes

**Vague constraints.** "Keep it simple" is not a constraint. "No new npm dependencies" is a constraint. Be specific enough that you can evaluate compliance.

**Too many constraints.** If you have 15 hard constraints, you're writing the implementation in natural language. Pick the 3-5 that actually matter.

**Constraints that conflict.** Check that your constraints are compatible before submitting. Conflicting constraints produce unpredictable results.

**Forgetting to check compliance.** After getting the output, check each constraint explicitly. AIs often satisfy the spirit while violating the letter.

### Variations

**The Allow List variant:** Instead of a "do not" list, give an explicit "you may only use" list. Useful in constrained environments (security-sensitive, embedded, legacy codebases).

**The Style Lock variant:** Paste a representative code sample from your codebase and say "match this style exactly." Then add task-specific constraints on top.

**The Incremental constraint variant:** Get initial output, then inject constraints in a follow-up: "Good. Now refactor this to also satisfy: [NEW_CONSTRAINTS]." Useful when you don't know all your constraints upfront.

---

## 7. The Rubber Duck Pattern

**Use the AI as a thinking partner, not an executor.**

### When to use it

When you're stuck, confused, or not sure what you want. Instead of asking the AI to do something, ask it to think through something with you.

This is the most underused pattern. Most people only use AI in execution mode ("write this code"). Thinking-partner mode is where AI earns its keep on hard problems.

Use this pattern when:
- You don't know which approach to take
- You're making a decision with long-term architectural implications
- You're not sure whether a problem is worth solving
- You need to surface your own assumptions

### The Pattern Template

```
I'm trying to think through [PROBLEM_OR_DECISION].

Here's what I know:
[CURRENT_UNDERSTANDING]

Here's what I'm uncertain about:
[OPEN_QUESTIONS_OR_TENSIONS]

Here's what I'm leaning toward:
[CURRENT_INCLINATION]

Don't give me a recommendation yet. Help me think through this by:
1. Asking me clarifying questions that would change the answer
2. Identifying assumptions I'm making that might not hold
3. Pointing out trade-offs I might not be seeing

We'll figure out the recommendation together.
```

### Real Example

```
I'm trying to think through whether to add a caching layer to our API.

Here's what I know:
- API response times are averaging 800ms on the slow endpoints
- The slow endpoints are mostly database reads, not writes
- We have about 200k requests/day
- The data changes a few times per hour at most

Here's what I'm uncertain about:
- Whether the bottleneck is actually the database or the query logic
- How much freshness we need — would 5-minute stale data be acceptable?
- Whether we need distributed caching (Redis) or if in-process would work

Here's what I'm leaning toward:
Adding Redis with a 5-minute TTL on the slow endpoints.

Don't give me a recommendation yet. Help me think through this by:
1. Asking me clarifying questions that would change the answer
2. Identifying assumptions I'm making that might not hold
3. Pointing out trade-offs I might not be seeing

We'll figure out the recommendation together.
```

### Common Mistakes

**Asking for a recommendation immediately.** "What should I do?" shuts down exploration. You often find during the thinking-through that you'd been solving the wrong problem.

**Not engaging with the questions.** The AI will ask clarifying questions. Answer them thoroughly. Lazy answers mean lazy thinking.

**Treating the AI's direction as authoritative.** The AI's job in this pattern is to surface your own thinking, not to tell you what to think. Push back. The back-and-forth is the point.

**Skipping the "leaning toward" section.** Always tell the AI what you're currently thinking. This lets it challenge the reasoning you've already done, which is far more valuable than a generic exploration.

### Variations

**The Premortem variant:** "Assume I've already decided to do X. Walk me through why X might fail. Steelman the case against it."

**The Trade-off Matrix variant:** "I'm choosing between A and B. Help me build a matrix of the relevant dimensions to evaluate them." AI builds the framework; you fill in the weights.

**The Second Opinion variant:** Describe a decision you've already made and ask "What would a reasonable engineer disagree with about this approach?" Gets dissent on demand.

---

## 8. The Code Review Pattern

**Structured AI code review with specific criteria.**

### When to use it

When you want AI to review code — your own, AI-generated, or a colleague's — with more signal than generic feedback.

The key insight: AI code review without specific criteria produces generic commentary. With specific criteria, it produces actionable findings.

### The Pattern Template

```
Review the following [LANGUAGE] code.

Focus on these specific areas (in priority order):
1. [HIGHEST_PRIORITY_CONCERN] — [BRIEF_DESCRIPTION_OF_WHAT_TO_LOOK_FOR]
2. [SECOND_PRIORITY]
3. [THIRD_PRIORITY]

For each finding:
- Quote the relevant code
- Explain the problem
- Rate severity: critical / high / medium / low
- Suggest a fix (brief — I'll ask for details if needed)

Don't comment on style unless it affects readability significantly.
Don't praise things that are fine — only flag issues.

[CODE_TO_REVIEW]
```

### Real Example

```
Review the following TypeScript code.

Focus on these specific areas (in priority order):
1. Security — SQL injection, path traversal, unvalidated input that reaches I/O operations
2. Error handling — unhandled promise rejections, errors swallowed in catch blocks,
   missing boundary conditions
3. Resource leaks — database connections, file handles, streams that might not close on error

For each finding:
- Quote the relevant code
- Explain the problem
- Rate severity: critical / high / medium / low
- Suggest a fix (brief — I'll ask for details if needed)

Don't comment on style unless it affects readability significantly.
Don't praise things that are fine — only flag issues.

[CODE FOLLOWS]
```

### Common Mistakes

**"Review this code"** — without criteria you get a 50/50 mix of real issues and style opinions. The AI doesn't know what you care about.

**Too many criteria.** Three focused criteria produce better findings than eight vague ones.

**Not specifying severity format.** Without severity guidance, all findings come in at the same weight. You want to know what to fix today vs. what's nice-to-have.

**Asking for praise.** "What's good and what's bad?" produces 40% praise padding. Ask only for issues.

### Variations

**The Security-Only review:** Just security. Every finding must describe how a real attacker could exploit it.

**The Complexity review:** "Flag any code that a new engineer would take more than 5 minutes to understand. Quote it. Explain the confusion. Suggest a simpler version."

**The PR Reviewer variant:** "Pretend you're a senior engineer reviewing this PR. Would you approve it as-is, request changes, or reject it? Give your exact review comments as if submitting them on GitHub."

---

## 9. The Migration Pattern

**For refactors and migrations: show old, describe new, verify.**

### When to use it

When you're changing how something works — migrating a library, refactoring a module, changing a data model. The migration pattern forces the AI to understand both before and after state, not just the after.

Use this when:
- You're migrating from one library to another
- You're changing a data model or API contract
- Correctness means "new behavior matches old behavior on these inputs"

### The Pattern Template

```
I'm migrating [OLD_THING] to [NEW_THING].

Current state (the thing to replace):
[OLD_CODE_OR_DESCRIPTION]

Target state (what we want):
[NEW_API_OR_APPROACH]

Migration requirements:
- Behavior must be equivalent for: [CASES_THAT_MUST_WORK_IDENTICALLY]
- These things can change: [ACCEPTABLE_DIFFERENCES]
- These things must not change: [HARD_CONSTRAINTS]

Before writing any migration code:
1. Identify any behavior differences between old and new that I should know about
2. Identify any edge cases where the migration might not be straightforward
3. Tell me what you need from me to complete the migration

Then we'll implement.
```

### Real Example

```
I'm migrating our date handling from moment.js to date-fns.

Current state:
We use moment throughout — parsing, formatting, duration math, timezone handling.
About 40 call sites. I'll share them one module at a time.

Target state:
date-fns v3, ESM-only. Each function imported separately.

Migration requirements:
- Behavior must be equivalent for: all date formatting (users see these), duration
  calculations, timezone handling (we use moment-timezone)
- These things can change: import style (from moment() to individual imports is fine)
- These things must not change: the output format of formatted dates

Before writing any migration code:
1. Identify behavior differences between moment and date-fns I should know about
2. Identify edge cases where the migration might not be straightforward
3. Tell me what you need to complete the migration

Then we'll implement.
```

### Common Mistakes

**Migrating everything at once.** Break it into modules. Migration bugs are hard to debug across large changesets.

**Skipping the "behavior must be equivalent for" list.** The AI needs to know what "correct" means. Without it, it'll translate the code faithfully but miss behavioral differences between libraries.

**Not asking about differences upfront.** Libraries that do "the same thing" often have subtle differences (timezone handling, locale, overflow behavior). Surface these before migrating.

**Not preserving tests.** Run existing tests against the migrated code. If you don't have tests, write characterization tests for critical paths before migrating.

### Variations

**The Data migration variant:** Show old schema, new schema, and transformation requirements. Ask for migration script plus a rollback script.

**The API migration variant:** Show old interface, new interface, and ask for a compatibility adapter that lets both callers work during a transition period.

**The Incremental migration variant:** Migrate one function/class at a time, keeping both old and new versions until you've verified the new one works.

---

## 10. The Minimal Reproduction Pattern

**For bugs: get AI to create a minimal reproducer.**

### When to use it

When you have a bug but can't easily share your full codebase, or when the bug is buried in a large system. A minimal reproduction isolates the problem.

Also useful as a thinking tool: asking the AI to create a minimal reproduction often helps it (and you) understand what the bug actually is.

### The Pattern Template

```
I have a bug in [LANGUAGE/FRAMEWORK]. I want to create a minimal reproduction.

Bug description:
[WHAT_YOU_EXPECTED vs WHAT_HAPPENED]

Full context (what's happening in my real code):
[DESCRIPTION_OF_RELEVANT_CODE_AND_SETUP]

Create the smallest possible self-contained [script/file/repo] that demonstrates this bug.

Requirements for the reproduction:
- It must be runnable with [HOW_TO_RUN — e.g., "just node index.js"]
- It must produce the bug reliably (not flaky)
- It must include only what's necessary — nothing else
- Include a comment explaining expected vs actual behavior

If you need clarification about what behavior to reproduce, ask before writing code.
```

### Real Example

```
I have a bug in Node.js with async/await and error handling.

Bug description:
Expected: When an async function throws inside a forEach, the error propagates.
Actual: The error is silently swallowed and the outer try/catch never catches it.

Full context:
I'm calling an async function inside an array.forEach loop. The inner function throws.
The outer function has a try/catch. The error never reaches the catch block.

Create the smallest possible self-contained script that demonstrates this bug.

Requirements:
- Must be runnable with just "node index.js"
- Must produce the bug reliably
- Must include only what's necessary
- Include a comment explaining expected vs actual behavior

If you need clarification, ask before writing code.
```

### Common Mistakes

**Letting it produce a complex reproduction.** If the minimal reproduction has 100 lines, it's not minimal. Push back: "Simplify this. Remove everything not directly relevant to the bug."

**Skipping the reproduction, going straight to fix.** The reproduction is the proof. If you fix a bug without one, you might be fixing the wrong thing. The reproduction also becomes a regression test.

**Not checking that the reproduction actually reproduces.** Run it. Many AI-generated reproductions demonstrate the wrong thing or don't reproduce reliably.

**Not generalizing.** Once you have a minimal reproduction, you understand the bug much better. Ask: "Given this reproduction, what's the correct fix and why?"

### Variations

**The "reproduce then explain" variant:** Get the reproduction first, then ask "Now that you've created this, explain exactly what's happening and why."

**The Regression test variant:** After the bug is fixed, ask "Convert this minimal reproduction into a test case that will catch a regression."

**The Documentation variant:** Ask "Based on this reproduction, write a one-paragraph explanation I could paste into a GitHub issue."

---

## 11. The Context Seeding Pattern

**Front-load context to avoid repetition across a session.**

### When to use it

At the start of any session that will involve multiple exchanges on the same codebase or topic. Context seeding is the difference between having to re-explain yourself every message and having a session where the AI "gets it."

Use this when:
- You're about to work on a specific module or feature for 30+ minutes
- You have strong conventions the AI needs to know
- You've burned time correcting the same mistakes repeatedly
- You don't have a CLAUDE.md yet (if you do, use that instead)

### The Pattern Template

```
Before we start, here's the context for this session:

Project: [ONE_SENTENCE_DESCRIPTION]

Tech stack: [KEY_TECHNOLOGIES]

The specific area we're working on: [MODULE_OR_FEATURE]

Code conventions I need you to follow:
- [CONVENTION_1]
- [CONVENTION_2]
- [CONVENTION_3]

Things that will go wrong if you don't know them:
- [GOTCHA_1]
- [GOTCHA_2]

What I'll ask you to do in this session: [HIGH_LEVEL_TASK]

Any questions before we start?
```

### Real Example

```
Before we start, here's the context for this session:

Project: A multi-tenant SaaS app — each user belongs to an organization, and all
database queries must be scoped to the current organization.

Tech stack: Node.js, Express, TypeScript, Prisma with PostgreSQL, Zod for validation,
Jest for tests.

The specific area we're working on: The billing module — the webhook handler for
Stripe events.

Code conventions I need you to follow:
- All async route handlers use our `asyncHandler` wrapper — never use try/catch in routes
- Validation happens at the route level using `validateRequest(schema)` middleware
- All Prisma queries involving user data must include `where: { organizationId: ctx.org.id }`
- Error responses use our `ApiError` class — never send raw error messages to clients

Things that will go wrong if you don't know them:
- Stripe webhook events come in without auth context — organizationId must be looked up
  from subscription metadata, not from a request header
- We process webhooks idempotently — always check if an event has already been processed

What I'll ask you to do: Implement handlers for three Stripe events:
customer.subscription.created, customer.subscription.updated, customer.subscription.deleted.

Any questions before we start?
```

### Common Mistakes

**Seeding then ignoring drift.** Context fades over long sessions. If the AI starts violating conventions after 10+ exchanges, reseed: "Reminder: we follow these conventions: [list]."

**Over-seeding.** Don't paste your entire codebase. Seed the module you're working in, the conventions that matter for this task, and the gotchas.

**Seeding facts, not intent.** Don't just describe what the code does — describe what you're trying to achieve. "We're making this change so that X doesn't happen" is more useful than "X is currently broken."

**Not asking for questions.** The "any questions?" at the end surfaces gaps in your seeding. If the AI asks a good question, your seed was missing something important.

### Variations

**The CLAUDE.md substitute:** If you're in a context without CLAUDE.md support, context seeding is the manual equivalent. Invest 5 minutes at the start of each session.

**The Progressive seeding variant:** Seed only what you need at the start, add more context as the session moves into different areas.

**The Example-based seeding variant:** Instead of describing conventions, paste a representative example of correct code. "Write code in this style" with an example is often more effective than a list of rules.

---

## 12. The Anti-Hallucination Pattern

**Prompts that make hallucination less likely.**

### When to use it

Any time accuracy matters more than fluency — working with external APIs, library-specific syntax, version-specific behavior, security-critical logic. The AI's confident-sounding wrong answers are worse than uncertainty.

### The Pattern Template

```
[TASK_DESCRIPTION]

Important: For anything you're not certain about, say so explicitly. Do not guess at:
- [SPECIFIC_DOMAIN_1 — e.g., API endpoint names, parameter names]
- [SPECIFIC_DOMAIN_2 — e.g., version-specific behavior]
- [SPECIFIC_DOMAIN_3 — e.g., security-sensitive logic]

If you're uncertain, tell me what you'd need to verify and I'll look it up.

Where you do know something with confidence, say so briefly
(e.g., "This is standard in Express 4.x").

[REFERENCE_MATERIAL — paste relevant docs, types, or API schemas you have]
```

### Real Example

```
Write a GitHub Actions workflow that:
1. Runs tests on push to main
2. Deploys to Fly.io on success
3. Notifies our Slack channel on failure

Important: For anything you're not certain about, say so explicitly. Do not guess at:
- The exact syntax of Fly.io's GitHub Action inputs (versions, input names)
- The exact Slack notification action and its parameters
- Any secrets or environment variable names that depend on our setup

If you're uncertain, tell me what you'd need to verify. I'd rather have a workflow
with TODOs than a workflow with plausible-sounding wrong syntax.

Where you do know something with confidence, say so briefly.
```

### Common Mistakes

**Not providing reference material.** If you paste the relevant API docs, types, or schemas, the AI has something to be accurate against. Without them, it's working from training data that may be outdated.

**Accepting "I'm confident" at face value.** The AI is always confident. For critical code, verify API names and parameters against documentation regardless.

**Using this as a crutch.** Anti-hallucination techniques reduce probability, they don't eliminate hallucination. For security-critical or compliance code, verify against official documentation.

**Not giving version context.** "How does X work?" is much more prone to hallucination than "How does X work in [library] v[version]?"

### Key Anti-Hallucination Techniques

1. **Paste the relevant docs/types** instead of asking the AI to recall them
2. **Ask for confidence levels** — "flag anything you're less than 90% sure about"
3. **Request source citations** — "if you reference a specific API, tell me where I can verify it"
4. **Use the "I'd rather have a TODO"** technique — "if you don't know, put `// TODO: verify X`"
5. **Verify names independently** — for any library method, type name, or API parameter, check the docs before shipping
6. **Give examples of correct output** — if you know what the right output looks like for one input, include it; the AI calibrates against it

### Variations

**The Documentation-anchored variant:** Paste the full relevant section of library docs and say "using only this documentation, implement X."

**The "TODO markers" variant:** "Anywhere you're not certain, write `// TODO: verify [X]` instead of guessing." Then audit every TODO before shipping.

**The Verification checklist variant:** After the prompt, add "List the top 3 things I should verify before running this." Useful for catching the AI's own blind spots.