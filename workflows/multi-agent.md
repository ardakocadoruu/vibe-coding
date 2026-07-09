# Multi-Agent Workflows

Using multiple AI agents is either the thing that lets you do in a day what used to take a week, or it's a way to make a mess twice as fast. The difference is knowing when to use it and how to structure the work so agents don't undermine each other.

This guide is about both.

---

## When Multi-Agent Makes Sense

Multi-agent workflows add overhead. You have to coordinate, you have to review more outputs, you have to manage context across multiple sessions. Don't reach for it unless the benefits outweigh that cost.

### Good reasons to use multiple agents

**Genuinely independent workstreams.** If you're building a feature that touches the frontend and the backend independently, two agents can work in parallel without stepping on each other. The API changes and the UI changes don't share files until integration.

**Specialist roles.** Some tasks benefit from role separation — an agent focused on writing tests doesn't need to know about the implementation details, and keeping it focused produces better tests. A code review agent that sees only the diff produces more honest feedback than one that watched you build it.

**Scale.** If you have 50 files to migrate, 10 agents doing 5 each finishes faster than 1 agent doing all 50. As long as the migrations are independent, parallelism is straightforward.

**Long sequential pipelines.** Research → draft → review → revise is a common pattern where each stage genuinely benefits from fresh context. The reviewer shouldn't be the same agent that wrote the code.

### Bad reasons to use multiple agents

**Because one agent feels slow.** One focused agent is almost always faster than two poorly coordinated ones. The coordination overhead — reconciling outputs, resolving conflicts, tracking what's done — is real.

**For a single coherent task.** If the work requires a consistent understanding throughout (a complex refactor, a system design, anything with deep interdependencies), splitting it across agents introduces incoherence. One agent that understands the whole picture produces better output than two that each understand half.

**As a way to avoid planning.** "I'll just throw multiple agents at it" is not a substitute for decomposing the work. Multi-agent only works when you've done the decomposition first. If the task isn't decomposed, multiple agents will make conflicting decisions and produce a mess.

---

## Parallel Agents: Splitting Independent Tasks

Parallel agents work on independent tasks simultaneously. The outputs don't interact until you bring them together at the end.

### The key requirement: genuine independence

Two tasks are genuinely independent if:
- They don't write to the same files
- They don't depend on each other's output
- They won't make conflicting decisions about shared interfaces

If those conditions hold, parallelism is safe. If they don't, you'll spend more time resolving conflicts than you saved on parallelism.

### How to run parallel agents

In Claude Code, open multiple terminal sessions. In Cursor, open multiple windows or chat panels. Give each agent its own scoped task and the files it needs.

The setup:

```
Session A:
  Context: CLAUDE.md + relevant backend files
  Task: Build the POST /api/search endpoint

Session B:
  Context: CLAUDE.md + relevant frontend files
  Task: Build the search UI component (assume the API exists at POST /api/search,
        returns { results: [{ id, title, excerpt }] })
```

Session B doesn't wait for Session A. It works against a defined interface. When both are done, you integrate.

### Parallel agents in practice: a realistic example

You're adding a billing feature. After decomposition:

```
Group A — Backend (can run in parallel):
  Agent 1: Stripe webhook handler — receives payment events, updates subscription status
  Agent 2: Subscription model and DB migrations
  Agent 3: Billing API routes — GET /billing/status, POST /billing/subscribe, DELETE /billing/cancel

Group B — Frontend (blocked on API contract, but can parallelize within):
  Agent 4: Billing settings page — subscription status, upgrade/downgrade
  Agent 5: Payment form component using Stripe Elements
  Agent 6: Billing history table

Group C — Sequential (runs after A and B):
  Agent 7: Integration tests for the billing flow end-to-end
```

Agents 1, 2, and 3 run in parallel. Agents 4, 5, and 6 also run in parallel (you give them the API contract upfront so they don't need the implementation). Agent 7 waits for both groups.

That's three days of sequential work compressed into a few hours of coordination work. But it only works because the decomposition was done first and the interfaces were defined before the parallelism.

### Defining interfaces before parallelizing

This is the most important step and the most skipped one. If Agent 1 and Agent 4 both need to agree on what `subscriptionStatus` looks like, you need to decide that before either starts, not after.

Write an interface spec before spinning up parallel agents:

```markdown
## Billing API Contract

### GET /api/billing/status
Response:
{
  "subscription": {
    "status": "active" | "trialing" | "past_due" | "canceled" | "none",
    "plan": "free" | "pro" | "enterprise",
    "currentPeriodEnd": "ISO 8601 timestamp or null",
    "cancelAtPeriodEnd": boolean
  }
}

### POST /api/billing/subscribe
Request: { "priceId": string, "paymentMethodId": string }
Response 200: { "subscription": { ...same shape as above } }
Response 400: { "error": string, "code": string }
Response 402: { "error": "Payment failed", "code": "PAYMENT_FAILED" }
```

Both the backend agent and the frontend agent get this spec. They might implement it differently, but they're building to the same contract. Integration doesn't require negotiation.

---

## Sequential Agents: Pipeline Patterns

Sequential agents pass output from one to the next. Each agent builds on what the previous one produced.

### When sequential is the right choice

- The output of step N is the input to step N+1
- Each step genuinely benefits from fresh context (the next agent shouldn't be biased by the previous agent's reasoning)
- The stages are different enough in nature that they benefit from different roles

### Common sequential patterns

#### Planner → Executor

Agent 1 plans. Agent 2 executes the plan.

Why? The planning agent can think freely about approach without being committed to any implementation. The executor gets a clear spec rather than an open-ended task.

```
Agent 1 (Planner):
"Analyze this codebase and produce a migration plan for moving from class components
to functional components with hooks. For each component, note: current pattern,
target pattern, risks, order of migration (some may depend on others). Output as
structured markdown."

→ [Review the plan. Adjust if needed.]

Agent 2 (Executor), given the plan:
"Execute step 3 from the migration plan: convert the UserProfile class component
to a functional component with hooks. Here's the plan's description of this step:
[paste relevant section]. Here's the current file: [attach UserProfile.jsx]"
```

The executor isn't making architectural decisions — those were made in the plan. It's executing a spec.

#### Implementer → Critic → Implementer

Write it, review it, fix it. The critic sees the output fresh, without the context of building it, and catches things the implementer rationalized away.

```
Agent 1 (Implementer):
[Writes the feature]

Agent 2 (Critic):
"Review this code for: correctness (does it do what it's supposed to?), edge cases
(what inputs aren't handled?), conventions (does it match the existing codebase?),
security (any obvious vulnerabilities?). Be specific and honest — I'd rather know
about real problems than get reassured. Here's the code: [attach output from Agent 1]
Here's the codebase context: [CLAUDE.md]"

Agent 3 (Implementer, given the critique):
"Apply these specific fixes from the code review: [list from Agent 2's output].
Here's the current code: [attach]. Make only the changes listed — don't refactor
anything else."
```

This pattern catches a specific failure mode: the implementer who has convinced itself that a shortcut is fine. The critic has no stake in defending that shortcut.

#### Researcher → Writer

For documentation, technical writing, or anything that benefits from separating "gathering information" from "organizing and presenting it."

```
Agent 1 (Researcher):
"Explore this codebase and answer these questions about the authentication system:
1. How are JWTs issued and what's in the payload?
2. Where is token validation happening?
3. How does the middleware attach user context to requests?
4. What happens when a token expires?
5. Are there any edge cases in the current implementation I should know about?
Be thorough — I'm going to use this to write documentation."

→ [Review the research output. Fill in anything missing.]

Agent 2 (Writer), given the research:
"Write developer documentation for the authentication system based on this research:
[paste Agent 1's output]. Audience: developers integrating with this API for the first
time. Cover: how to authenticate, what the token contains, how to handle expiry.
Practical focus — include actual code examples for the common cases."
```

---

## The AGENTS.md File

`AGENTS.md` is the multi-agent equivalent of `CLAUDE.md`. Where `CLAUDE.md` gives a single agent context about the project, `AGENTS.md` tells agents how to work within a multi-agent system.

It lives at the repo root (or in subdirectories for scoped contexts) and is automatically read by Claude Code when running as a subagent.

### What goes in AGENTS.md

**Scope boundaries.** Which agent is responsible for which parts of the codebase. This prevents agents from wandering into territory that isn't theirs.

**Interface specs.** The contracts between agents — API shapes, shared data formats, file handoff conventions.

**What to produce.** The output format that the next agent in the pipeline expects. Don't leave this implicit.

**What not to do.** Explicit prohibitions for things an agent might reasonably try that would conflict with another agent's work.

### Weak AGENTS.md (common pattern)

```markdown
# Multi-Agent Setup

This project uses multiple agents to work in parallel.

## Agents
- Backend agent: works on the API
- Frontend agent: works on the UI
- Test agent: writes tests
```

This helps almost no one. The agents still have to guess at scope, interfaces, and conventions.

### Strong AGENTS.md

```markdown
# Multi-Agent Configuration

## Agent Scopes

### backend-agent
- Owns: /src/api/, /src/models/, /src/db/, /src/middleware/
- Does not touch: /src/frontend/, /src/components/, /public/
- Makes no changes to package.json without noting it in HANDOFF.md

### frontend-agent
- Owns: /src/frontend/, /src/components/, /public/
- Does not touch: /src/api/, /src/models/, /src/db/
- Consumes API via the contract defined in API_CONTRACT.md — does not negotiate the contract

### test-agent
- Owns: /src/__tests__/ only
- Reads but does not modify: /src/api/, /src/models/, /src/components/
- Tests the public interfaces (HTTP endpoints, exported functions) — not internals
- Does not add test utilities or helpers without noting in HANDOFF.md

## Shared conventions (all agents must follow)
- Error format: { error: string, code?: string } — never { message: ... }
- All new files get a one-line comment at the top explaining what the file is for
- No new npm dependencies without adding to HANDOFF.md with justification

## Handoff file
When you complete your task, write a summary to HANDOFF.md:
- What you built
- Files modified
- Any new dependencies added
- Any decisions you made that the next agent should know about
- Anything incomplete or that needs follow-up

## API contract
See API_CONTRACT.md for the agreed interfaces between frontend and backend.
Both agents are bound by this contract. If you need to change the contract,
note it in HANDOFF.md — don't change it unilaterally.
```

The scope boundaries are explicit. The handoff mechanism is defined. Conventions are clear. An agent reading this knows exactly what it's responsible for and what it should stay out of.

---

## Orchestration Patterns

### Hub and spoke

One orchestrator agent coordinates multiple worker agents. The orchestrator does no implementation itself — it plans, delegates, collects outputs, and synthesizes.

```
Orchestrator prompt:
"You're coordinating a multi-agent implementation of [feature].
Your job: produce a step-by-step plan, identify which steps can run in parallel,
specify the exact task prompt for each worker agent, and define what output
you need from each before you can proceed."
```

The orchestrator produces a work breakdown. You spawn the workers with the exact prompts it produced. Workers report back. Orchestrator synthesizes.

This works well for complex features. It doesn't work well for anything that requires tight iteration — the orchestration overhead is too high.

### Review loop

Implementer writes, reviewer reviews, implementer fixes based on review. Simple, effective, and catches a lot.

The key: the reviewer must have explicit criteria. "Review this code" produces generic feedback. "Review this code for: 1) correct error handling, 2) SQL injection risk in user-supplied inputs, 3) consistency with the existing response format" produces actionable feedback.

### Parallel research, sequential synthesis

Multiple agents research different aspects of a problem. One agent synthesizes the research into a coherent output.

```
Agent A: "Research how our competitors handle X. Look at [list of sites]. What patterns do you see?"
Agent B: "Research what the technical literature says about best practices for X."
Agent C: "Research what our current codebase does for X and what the pain points are."

→ Synthesis agent: "Given this research from three sources [A, B, C outputs],
   what approach should we take for X? Be specific and opinionated."
```

---

## Failure Modes

### Agents contradicting each other

Two agents make incompatible decisions about a shared concern — different error formats, different database schemas, different naming conventions. You find out at integration time.

**Prevention:** Define the interface spec before parallelizing. Make it explicit in AGENTS.md. The handoff file should note any deviation.

**Detection:** Before integrating, read both outputs looking specifically for interface compatibility. Don't assume it worked.

**Recovery:** One of the implementations needs to change. Don't try to merge — pick one approach, apply it consistently.

### Context drift across sequential agents

Each agent in a sequence introduces small shifts in interpretation. By the time you're on Agent 4, the work has drifted meaningfully from the original intent.

**Prevention:** Include the original brief in every agent's context, not just Agent 1's. Don't rely on the handoff chain to transmit intent accurately.

**Detection:** After each agent in a sequence, check: does this output still match the original intent? Don't wait until the end.

**Recovery:** Correct the drift early. Each step you let drift compound is harder to unwind.

### Infinite review loops

Implementer → reviewer → implementer → reviewer, cycling without convergence. Each review finds new issues. Each fix introduces new problems. Nothing ships.

**Prevention:** The reviewer should have a fixed, explicit checklist. Once those items pass, the review is done. Don't let the reviewer expand scope.

**Recovery:** Timebox the loop. After 2 rounds, the implementer applies only the highest-priority feedback and ships. Perfect is the enemy of done.

### One agent breaking another's work

Agent A modifies a shared file. Agent B had already modified that file. One of them loses their changes.

**Prevention:** Scope agents to non-overlapping files. If a file must be shared, designate one agent as the owner and have the other produce a diff/patch that the owner applies.

**Recovery:** Git. Always have the pre-agent state committed. Multi-agent work without version control is reckless.

---

## Real Example: Multi-Agent Code Review + Implementation

Here's a workflow I've used for adding significant features to an existing codebase.

### The scenario

Adding a rate limiting middleware to an Express API. Not trivial — needs to handle different limits for different routes, persist state across server restarts, and integrate with existing error handling.

### Phase 1: Parallel research (2 agents)

**Agent A — Codebase research:**
```
Read the following files and answer:
1. How is the existing middleware structured? (see src/middleware/)
2. What does the existing error format look like? (see src/routes/ for examples)
3. What Redis client is available? (check package.json and src/db/)
4. Are there any existing rate limiting attempts or TODOs?

Output: a structured summary I can give to an implementation agent.
```

**Agent B — Solutions research:**
```
What are the standard approaches for rate limiting in Express with Redis?
Compare: express-rate-limit with Redis store vs. custom middleware.
What are the tradeoffs for a small API with ~100k requests/day?
What are the gotchas people hit with rate limiting and Express?

Output: a recommendation with rationale.
```

Run both in parallel. Review both outputs. Combine into a brief.

### Phase 2: Planning (1 agent)

```
I want to add rate limiting to an Express API. Here's the codebase context
from a research agent: [Agent A output]

Here's the solutions research: [Agent B output]

Produce an implementation plan:
1. Which library/approach to use and why
2. What configuration is needed (limits per route type)
3. What files to create/modify
4. Implementation order (what depends on what)
5. What tests to write

Don't implement anything. Just the plan.
```

Review the plan. Adjust it. This is the moment to catch bad decisions before they're baked into code.

### Phase 3: Implementation (1 agent, using the plan)

```
Implement the rate limiting middleware according to this plan: [paste plan]

Codebase context: [CLAUDE.md, relevant existing files]

Start with Task 1 from the plan. Show me the output, then we'll proceed to Task 2.
```

Working task by task, same as the plan-implement-verify loop.

### Phase 4: Code review (fresh agent)

After implementation is done:

```
Review this rate limiting implementation for:
1. Correctness — does it actually limit requests properly?
2. Redis failure handling — what happens if Redis is down?
3. Edge cases — IP spoofing via X-Forwarded-For, burst vs. sustained rate, clock skew
4. Conventions — does it match the existing error format and middleware patterns?
5. Tests — are the tests testing the right things?

Be critical. I'd rather fix real problems now than debug them in production.

Implementation files: [attach all modified files]
Existing codebase context: [CLAUDE.md]
```

This agent hasn't seen the implementation process. It has no attachment to the code. It will find things the implementation agent rationalized away.

### Phase 5: Apply fixes

Take the review output, apply the high-priority fixes in a new prompt, verify.

---

Total time for a feature that might take a day solo: 3–4 hours with this workflow, with higher quality output and a real code review in the loop. The overhead of coordination is real but worth it at this scale.

The pattern isn't magic — it's just disciplined decomposition applied to a multi-agent system. The same rules apply: define interfaces before parallelizing, verify at each step, don't let drift compound.