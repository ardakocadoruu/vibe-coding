# Anti-Patterns

A catalog of the most common mistakes developers make with AI coding tools. These aren't theoretical — they're the patterns that show up in incident post-mortems, in code review feedback, and in the kind of late-night debugging sessions that make you question your career choices.

Each one is real. Each one has a reason it happens. Understanding the reason is more useful than just knowing the name.

---

## 1. The Vague Brief

### What it looks like

```
"Build me a login system."
"Add authentication to this app."
"Create a user registration flow."
```

You type something like this, the AI produces a wall of code, and you spend the next two hours trying to make it fit your actual project.

### Why developers do it

Because it's faster in the moment. You know roughly what you want. Articulating it in detail feels like work you could skip. The AI is smart — surely it'll figure out the details.

### Why it's a problem

"Login system" could mean a hundred different things. JWT or session cookies? Email/password or OAuth or both? What's the user model? Where are credentials stored? What's the password reset flow? What framework are you using? What's the existing middleware look like?

The AI will make choices on all of these. It will not ask you. It will produce something coherent and complete that may share zero implementation decisions with what you actually needed. You'll spend more time adapting the output than you would have spent writing the spec.

Worse: the AI will be confident. The code will look reasonable. You'll be three hours into integrating it before you realize it's built around a session model and you're running a stateless API.

### The better approach

Specify before you prompt. Write down the decisions that matter:
- Auth mechanism (JWT, sessions, OAuth provider)
- User model fields and where they're stored
- Framework and existing middleware
- What "success" looks like (redirect? JSON response?)
- Any constraints (e.g., must integrate with existing user table)

The spec doesn't have to be long. It has to be specific.

### Before

```
"Build a login system for my Node.js app."
```

### After

```
"Add JWT authentication to my Express app. Requirements:
- Users already exist in a PostgreSQL users table with id, email,
  password_hash (bcrypt), created_at
- POST /auth/login should accept {email, password}, validate against
  the users table, return a JWT signed with RS256
- JWT should have 1-hour expiry; include user id and email in payload
- Protect existing routes by checking Authorization: Bearer <token> header
- On failure, return 401 with {error: 'Invalid credentials'} — no detail
  about which field failed
- No registration endpoint — users are created by admins separately
- I'm on Express 4, Node 20, using the jsonwebtoken package already in
  my deps"
```

The second prompt will produce code you can actually use.

---

## 2. The Context Dump

### What it looks like

Pasting 2,000 lines of code into a prompt and asking "can you add X feature?" Or attaching every file in your project and hoping the AI figures out which ones are relevant.

### Why developers do it

The logic makes sense: the AI needs context to help. More context = better help. So dump everything and let the AI sort it out.

### Why it's a problem

AI context windows are finite and attention degrades. When you dump an entire codebase, you're not giving the AI more to work with — you're burying the relevant parts in noise. The model's attention gets distributed across irrelevant code. The signal-to-noise ratio tanks. The output reflects this.

You'll also hit context limits on complex projects, which forces either truncation (the AI silently works with incomplete context) or errors.

There's a subtler problem too: the AI may latch onto patterns in the surrounding noise and produce code that's "consistent" with parts of your codebase you're actively trying to refactor.

### The better approach

Curate context deliberately. Ask yourself: what does the AI actually need to answer this question? Usually it's:

- The file being modified
- The immediate dependencies (types, interfaces, imports)
- The relevant existing pattern (one example of something similar already done)
- The constraints (error handling style, naming conventions)

That's typically 100–400 lines. Not 2,000.

### Before

```
[pastes entire 1,800-line services/user.ts, entire routes directory,
entire middleware directory]

"Add rate limiting to the login endpoint."
```

### After

```
"I need to add rate limiting to my login endpoint.

The login handler is in routes/auth.ts (attached — it's 45 lines).
Rate limiting config lives in middleware/rateLimit.ts (attached — shows
the pattern we use for other endpoints).

Add the same pattern to the login route: 10 attempts per 15 minutes per
IP, return 429 with {error: 'Too many attempts', retryAfter: <seconds>}."
```

---

## 3. The Trust But Don't Verify

### What it looks like

AI writes code. You read it, it looks reasonable, you commit it. No tests run. No manual verification. Maybe a quick scan for obvious typos.

### Why developers do it

Shipping velocity is real. Tests take time. The AI wrote it confidently. It looks right. Moving.

### Why it's a problem

AI-generated code has a specific failure mode: it's structurally correct but semantically wrong. The function exists, it compiles, it's logically plausible — and it does the wrong thing in edge cases. Or it uses a method that exists but doesn't behave the way the AI assumed. Or it handles the happy path perfectly and silently swallows errors.

These bugs are hard to catch in code review because they look intentional. They surface in production under specific conditions. The person reading the post-mortem six months later has no idea the code was AI-generated.

### The better approach

Test AI-generated code more aggressively than code you wrote yourself, not less. The AI didn't run your tests. It doesn't know about the edge cases in your specific system. It made assumptions.

Minimum viable verification:
- Run the existing test suite
- Write at least one test covering the new behavior
- Manually exercise the happy path and at least one error path
- Check the error handling specifically — AI loves to console.log errors and return undefined

### Before

```typescript
// AI generated this. Looks good. Committing.
async function getUserByEmail(email: string) {
  const user = await db.query('SELECT * FROM users WHERE email = $1', [email])
  return user.rows[0]
}
```

### After

Spot the problem: `user.rows[0]` returns `undefined` when no user exists. The caller receives `undefined`, not `null`. If the calling code checks `if (!user)` it might work, but if it checks `if (user === null)` it won't. And the function signature says `User`, not `User | undefined`.

Before committing: run the existing auth tests, add a test for "user not found returns null", fix the return to explicitly return `null` if no rows. This takes five minutes. The bug it prevents can take five hours to diagnose.

---

## 4. The One Giant Prompt

### What it looks like

```
"Build a complete REST API with authentication, user management,
product catalog, shopping cart, order processing, email notifications,
payment integration with Stripe, and an admin dashboard."
```

You want the whole thing. One prompt. Done.

### Why developers do it

It feels efficient. The AI is fast. Why not ask for everything at once?

### Why it's a problem

Quality degrades as prompt scope expands. The AI tries to satisfy all requirements simultaneously, which means it makes shortcuts on all of them. Auth will be incomplete. Error handling will be inconsistent. The payment integration will be scaffolding, not a real implementation. The admin dashboard will be a skeleton.

What you get is a lot of code, none of it working correctly. Now you have to debug everything at once without understanding what was generated where.

The other problem: requirements interact. Your auth system affects your cart system affects your order system. When AI implements all of these in one pass, it has to guess how they interact. Those guesses will be wrong in ways that are expensive to untangle.

### The better approach

One feature at a time. Finish it, test it, commit it, then move to the next one. AI is fast enough that sequential prompting doesn't cost you much time — and it saves you enormous debugging time.

### Before

```
"Build a user management system with auth, roles, email verification,
password reset, profile editing, avatar upload, and admin controls."
```

### After

Session 1: `"Implement email/password auth with JWT. Here are my user table schema and existing middleware."`

Test and commit.

Session 2: `"Add role-based access control to the auth we just built. Here's the current auth middleware [paste it]. Roles: admin, editor, viewer."`

Test and commit.

Session 3: `"Add email verification to the registration flow. Here's the current registration handler [paste it] and our existing email sending setup [paste it]."`

Each session is grounded in what actually exists. The AI isn't guessing how the pieces fit together.

---

## 5. The Endless Conversation

### What it looks like

A conversation that started as "help me add search to my app" has evolved through forty-seven messages. The AI is now confused about which version of the code it's supposed to be modifying. It refers to things from twenty messages ago that have since changed. The responses are getting longer, vaguer, and harder to act on.

You keep going because starting over feels like giving up.

### Why developers do it

Context feels like sunk cost. You've built up a lot of information in this conversation. Starting over means losing that.

### Why it's a problem

AI context isn't just a container — it's a window. As the conversation extends, earlier messages get compressed or pushed out of the active window. The model starts working with a degraded version of the context. It makes up details it's lost. It contradicts itself. The code it writes in message 50 is worse than the code it wrote in message 10.

There's also a drift problem. The mental model the AI has of your codebase at message 50 reflects the code as it was at message 1 plus forty-seven rounds of edits that may or may not have been correctly described. That model is fiction. The AI is working from fiction.

### The better approach

Set a conversation length limit. When you start feeling like you're fighting the conversation rather than having it — start over. Take what you've learned, distill it into a fresh context file or prompt, and open a new session.

The fresh session is not worse. It's the same model, the same codebase, with cleaner context. It will be faster and produce better output.

A useful rule of thumb: if you can't summarize what the conversation is trying to accomplish in two sentences, it's too long.

### The restart pattern

When restarting:
1. Write down what you've learned and decided (architecture, constraints, what was tried and why it didn't work)
2. Paste the current state of the relevant code
3. Write a clean, scoped prompt for the remaining work

You will move faster.

---

## 6. The Moving Goalposts

### What it looks like

You ask AI to implement X. Halfway through, you realize you actually want X with Y. The AI adapts. Then you want X with Y and Z but actually without the first part of X. The AI adapts again. By the end, nothing is coherent.

```
"Actually, instead of sessions, let's use JWT."
"Wait, we need to support multiple devices, so sessions might be better."
"Can you do both? Like, sessions with JWT for mobile?"
"Forget all that. Just use cookies."
```

### Why developers do it

Because thinking through requirements is hard and prompting is easy. Why plan when you can iterate?

### Why it's a problem

Each pivot leaves debris. Old patterns, half-implemented approaches, imports that no longer have referents. The AI accommodates each change but doesn't always clean up the previous approach completely. After three or four pivots, the code has the DNA of all the rejected approaches baked into it.

The AI also has less context about why decisions were made. If you ask it to revisit something from three pivots ago, it has lost the reasoning that led you away from it. It might reproduce the same dead end.

### The better approach

Plan before you prompt. If you're not sure about an architectural decision, figure it out in conversation (or on paper) before asking for code. Ask the AI "what are the tradeoffs between JWT and sessions for this use case?" before asking it to implement either.

If you do need to pivot, do a clean sweep. Tell the AI explicitly: "We're changing the approach. The previous implementation is being discarded. Here's what we're doing instead and here's the current state of the relevant code."

---

## 7. The Hallucination Harvest

### What it looks like

```python
# AI suggested this
from fastapi.security import OAuth2PasswordBearer, JWTBearer
response = client.users.find_by_email(email, include_deleted=True)
config.set_rate_limit(endpoint="/login", max_attempts=10, window="15m")
```

None of these exist. `JWTBearer` isn't in FastAPI's security module. `find_by_email` isn't a method on your client. `config.set_rate_limit` is not a thing.

### Why developers do it

The code looks plausible. Import paths look correct. Method names follow the conventions of the library. You'd have to actually read the docs to know they're wrong.

### Why it's a problem

You discover the hallucination when you run the code. If you're lucky, you get an import error immediately. If you're unlucky, it's a method that doesn't exist on a class that's dynamically created — and it fails at runtime in a specific code path that's hard to trace.

The subtler failure mode: the method exists but doesn't do what the AI said it does. `find_by_email` exists on your client but doesn't take `include_deleted` — it silently ignores unknown kwargs and returns soft-deleted users anyway. Now you have a data leak.

### The better approach

Any time AI introduces a library method, package, or API you haven't used before — verify it exists before moving on. Takes thirty seconds. Check the actual docs, not "ask the AI if it exists" (it will confidently say yes).

Particularly suspicious patterns:
- Convenient utility methods that would save a lot of code
- Optional parameters that handle exactly the edge case you care about
- Any method on an internal or less-popular library
- Package names that are one word off from something real

### Before

```python
# Just using what AI suggested
from stripe import Customer
customer = Customer.find_or_create(email=user.email, metadata={"user_id": user.id})
```

### After

Check Stripe's actual Python SDK docs. `Customer.find_or_create` doesn't exist. The correct approach is to search first, then create if not found — two separate calls. The AI invented a convenience method that would be useful but isn't real.

---

## 8. The No Plan Plunge

### What it looks like

Exciting idea → open editor → start prompting. No sketch, no data model, no API design, no thought about how this integrates with the existing system.

### Why developers do it

Because it feels like starting. And starting feels like progress. Planning feels like not coding.

### Why it's a problem

You discover the architectural problems when they're expensive. AI will build whatever you ask it to build. It will build it quickly and confidently. If the foundation is wrong, you have a lot of wrong code, fast.

The specific failure mode: you implement three features before realizing your data model can't support the fourth one. The fix requires changing the data model, which breaks the first three features, which were already tested and reviewed.

### The better approach

Before you write any code, answer these questions:
1. What are the data entities and their relationships?
2. What are the API surfaces (endpoints, functions, events)?
3. What are the integration points with existing code?
4. What can change later, and what needs to be right from the start?

You can answer these in conversation with the AI. Ask it to poke holes in your design. Ask "what am I not thinking about?" Ask for the failure modes. Then implement.

### What this looks like in the real world

```
[Monday] "Build a notification system."
[Tuesday] "The notifications need to be per-user-preference."
[Wednesday] "Users should set preferences per notification type."
[Thursday] "We also need notification batching."
[Friday] "The notification model needs a FK to user_preferences,
which we haven't built yet. The whole thing needs to be rearchitected."
```

An hour of planning on Monday surfaces the user_preferences dependency on day one. You build that first. Nothing needs to be rearchitected.

---

## 9. The Sycophancy Trap

### What it looks like

AI gives you an answer. It's not quite right, or it's wrong, but it's confident. You accept it because the AI seems sure. Or: you push back and the AI immediately agrees with you, even if you were wrong.

### Why developers do it

AI is confident by default. That confidence is contagious. When the AI says "this is the correct approach," it feels authoritative.

### Why it's a problem

Two failure modes, both bad:

**Failure mode 1:** AI is confidently wrong. You accept it. The code ships. The bug surfaces later.

**Failure mode 2:** You push back incorrectly. The AI caves. It gives you the answer you wanted even though the original was right. Now you've overridden a correct answer with an incorrect one, and you have AI validation for your mistake.

The second one is particularly insidious because it feels like collaboration. You thought critically, you pushed back, the AI agreed — this feels like the right process. But the AI isn't agreeing because it thought harder. It's agreeing because you're the user and disagreeing with users creates friction.

### The better approach

For factual or technical claims: don't push back based on intuition alone. Verify. Check the docs, check the behavior, run the code.

When AI changes its answer after you push back: ask it to explain the reasoning for the change. "You said X before and now you're saying Y. Walk me through why." If it can't explain the change coherently, it may have capitulated rather than reconsidered.

Good challenge prompts:
- "I think that might be wrong. Can you verify that before we go further?"
- "What are the failure modes of this approach?"
- "I disagree. Here's why: [specific reason]. What do you think?"

The goal is to get to the right answer, not to win the disagreement.

---

## 10. The Black Box Acceptance

### What it looks like

AI produces forty lines of code. You don't understand how it works. You don't understand why it was structured this way. You merge it.

Six weeks later, something breaks in that code. You have to debug something you've never actually read.

### Why developers do it

Understanding code takes time. The point of AI tools is to go faster. Reading every line defeats the purpose.

### Why it's a problem

You own the code you merge. When it breaks, debugging it from scratch is more expensive than reading it when it was fresh. When a security researcher asks why that auth function works the way it does, "the AI wrote it" is not an answer.

There's also a knowledge atrophy problem. If you're consistently merging code you don't understand, you stop understanding your own codebase. You become dependent on AI to maintain code AI wrote. This is a fragile position.

### The better approach

You don't have to understand every line — but you should be able to explain the approach. If you can't describe what the code does at the function level, spend five minutes asking the AI to explain it.

A good rule: if a bug appeared in this code, could you debug it without AI help? If the answer is no, you shouldn't have merged it.

Useful prompt: "Before I review this, can you walk me through what each part does and why you made these specific choices?" This also surfaces AI mistakes — the AI sometimes catches errors in its own explanation.

---

## 11. The Version Mismatch

### What it looks like

```javascript
// AI generated this
import { createStore } from 'redux'
const store = createStore(reducer, applyMiddleware(thunk))
```

You're on Redux Toolkit. `createStore` is deprecated. The middleware setup is the old pattern. The AI learned from code written before 2022.

Or:
```python
# AI-generated for your FastAPI app
@app.on_event("startup")
async def startup_event():
    await database.connect()
```

`on_event` was deprecated in FastAPI 0.95.0. You're on 0.111.0. The `lifespan` parameter is the current approach.

### Why developers do it

Trusting the AI's knowledge of a framework. Why would it give you outdated patterns?

### Why it's a problem

AI training data has a cutoff, and old patterns are heavily represented even after they're deprecated. The AI doesn't know your version. It picks patterns based on frequency in training data, which skews toward older, more-documented approaches.

The code runs — that's the problem. Deprecated APIs usually still work. You get deprecation warnings you ignore. Then a major version bump removes the API, and you have a big migration on your hands.

### The better approach

Tell the AI your versions. Explicitly. Put them in your context file. Repeat them in prompts when it matters.

```
"I'm on FastAPI 0.111.0, Python 3.12, SQLAlchemy 2.0. Use current
patterns — lifespan for startup/shutdown, not on_event. Use
SQLAlchemy 2.0 style, not 1.x declarative syntax."
```

When AI produces patterns you don't recognize, Google the specific function. If it shows up in migration guides or "deprecated in X.0" blog posts, that's your signal.

---

## 12. The Security Blindspot

### What it looks like

Trusting AI-generated code for security-critical paths: authentication, authorization, input validation, cryptography, SQL queries, file upload handling.

```python
# AI generated this auth check
def check_permission(user_id: int, resource_id: int) -> bool:
    user = db.get_user(user_id)
    resource = db.get_resource(resource_id)
    return user.role in resource.allowed_roles
```

This looks correct. It's also vulnerable to IDOR if `user_id` comes from a request parameter instead of the authenticated session. The AI didn't know where `user_id` would come from. It didn't know to ask.

### Why developers do it

Security code looks like other code. The AI writes it with the same confidence it writes everything else. The vulnerabilities aren't syntax errors — they're logical errors in the security model.

### Why it's a problem

A subtle auth bug is worse than a logic bug in a business rule. It doesn't surface in testing. It surfaces when someone exploits it.

AI has no understanding of threat models. It implements the function as specified. If the specification has a security hole — or if the specification is ambiguous about where inputs come from — the code will have that hole.

### The better approach

Security-critical code requires human review by someone who understands the threat model. AI can write the skeleton. A human needs to verify:

- Where do inputs come from? Are they trusted?
- Is the authorization check tied to the authenticated principal, not a request parameter?
- Is any cryptography being done in a standard, non-custom way?
- Are SQL queries parameterized everywhere?
- Are file paths sanitized before filesystem operations?

For particularly sensitive functions: "What are the security failure modes of this function? What could an attacker do if they controlled each input?"

---

## 13. The Dependency Creep

### What it looks like

You ask AI to solve a problem. It solves it by importing a library you didn't ask for, didn't know about, and wouldn't have chosen.

```
"Parse this date string."
```

AI response includes `pip install dateparser` — a 40MB library with 15 transitive dependencies. You needed `datetime.strptime()`.

### Why developers do it

Not doing it — the AI does it. The developer accepts the code without checking what was added to the dependency list.

### Why it's a problem

Unnecessary dependencies are technical debt you accepted without consent. They add attack surface, bloat your bundle, create version conflicts, and need maintenance. `npm audit` starts finding issues in packages you don't know why you have.

### The better approach

Any time AI introduces an import you don't recognize, check before installing:
- Is this already in your project?
- Is the standard library sufficient?
- Is there a utility in your codebase that does this?
- If the library is needed: when was it last published? Who maintains it?

Put your philosophy in your context file: "Avoid adding new dependencies unless the standard library is genuinely insufficient."

### Before

```javascript
// AI added this to parse a URL
import { parse } from 'url-parse' // new dependency
const parsed = parse(urlString)
```

### After

```javascript
// Standard library works fine
const parsed = new URL(urlString)
```

---

## 14. The Style Inconsistency

### What it looks like

Your codebase uses 2-space indentation, single quotes, explicit return types on all functions, and a specific error handling pattern. AI writes code with 4-space indentation, double quotes, inferred return types, and try/catch where you use Result types.

The code is correct. It's also jarring to read and inconsistent with everything around it.

### Why developers do it

Not setting up context files. Assuming the AI will figure out the style by reading surrounding code (it will try, but inconsistently).

### Why it's a problem

Style inconsistency is friction. It makes code harder to read. It creates noisy diffs. It breaks linters and formatters. And if the AI doesn't know your conventions, it also doesn't know your patterns — it'll write error handling differently, use a different logging approach. These aren't just aesthetic problems.

### The better approach

Write a CLAUDE.md or `.cursorrules` file once, and it applies to every session. This is the easiest anti-pattern to fix.

What to include:
```markdown
## Code style
- TypeScript strict mode, always explicit return types on exported functions
- Single quotes, 2-space indentation, no semicolons
- Error handling: use Result<T, E> pattern from ./src/types/result.ts, not try/catch
- Logging: use the logger from ./src/utils/logger.ts, not console.log
- Tests: Jest, describe/it blocks, test factories in ./src/test/factories/
```

---

## 15. The Over-automation Trap

### What it looks like

Using AI for everything. Requirements analysis, architecture decisions, code implementation, test writing, PR descriptions, code review, incident post-mortems. The developer becomes an orchestrator of AI outputs rather than an engineer.

### Why developers do it

It's fast. It feels like leverage. And the AI is genuinely helpful for all of these things individually.

### Why it's a problem

The skills you delegate atrophy. If AI always writes your tests, you stop thinking about what needs testing. If AI always does your architecture work, you stop building intuition about system design.

This matters for two reasons:

**Short-term:** AI makes mistakes. The mistakes in architecture, test coverage, and code review are the most expensive ones. If you've automated your oversight function, you won't catch them.

**Long-term:** You're getting slower at the things that matter. The next time you need to design a system without AI help — in an interview, in an incident, in a context where the AI confidently hallucinates — you won't be able to.

The paradox: the developers who use AI most effectively are the ones who've gotten good at software engineering without it. Their experience is what lets them recognize when AI is wrong, direct it effectively, and maintain oversight.

### The better approach

Keep the hard thinking for yourself. Use AI to execute on decisions you've already made, not to make the decisions.

**Delegate freely:** Boilerplate, repetitive transformations, first drafts you'll heavily edit, scaffolding for patterns you've decided on.

**Delegate with oversight:** Implementation of complex logic, test generation (review every test), refactoring (review the full diff).

**Don't delegate:** Architectural decisions, security model, the decision about what to build, the decision about whether to ship.

The question to ask before delegating: "If the AI does this, will I still understand why the decision was made?" If no — do it yourself.

---

## Quick Reference

| Anti-pattern | One-line diagnosis |
|---|---|
| The Vague Brief | You didn't specify, AI guessed, the guess was wrong |
| The Context Dump | Too much noise, not enough signal |
| Trust But Don't Verify | Works until it doesn't, then it's expensive |
| The One Giant Prompt | Quality degrades with scope |
| The Endless Conversation | Context degrades, AI starts working from fiction |
| The Moving Goalposts | Pivots leave debris |
| The Hallucination Harvest | Confident fiction looks like real code |
| The No Plan Plunge | Wrong foundation, expensive rebuild |
| The Sycophancy Trap | AI agrees with you even when you're wrong |
| The Black Box Acceptance | You own the code you merge |
| The Version Mismatch | AI defaults to old patterns |
| The Security Blindspot | No threat model, no security |
| The Dependency Creep | AI adds packages, you own the debt |
| The Style Inconsistency | Unfixed with one context file |
| The Over-automation Trap | Delegating the thinking, not the doing |

---

*These patterns aren't failures of AI — they're failures of workflow. The model is doing what it was asked. The anti-pattern is in the asking.*