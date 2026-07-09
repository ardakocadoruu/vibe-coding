# Feature Development Walkthrough: Adding Rate Limiting

This is what a good vibe coding session actually looks like. Not idealized — there are wrong turns and restarts. But structured, deliberate, and faster for it.

**The feature:** Add rate limiting to a REST API's authentication endpoints.

**The stack:** Node 20, Express 4.18, TypeScript strict, PostgreSQL 15. The API is a task management app. Auth is already implemented — JWT with refresh tokens. About 2,000 lines of existing code.

**Time to complete:** ~3 hours, including the planning conversation, two implementation sessions, and the review.

---

## Part 1: Task Analysis — What Does "Add Rate Limiting" Actually Mean?

This is the step most developers skip. Don't.

"Add rate limiting" is ambiguous in enough ways that starting to implement before resolving the ambiguity guarantees either rework or a feature that doesn't do what you needed.

Questions that need answers before writing a single line:

**Where does the limiting happen?**
- Which endpoints? Just auth endpoints (login, refresh)? All endpoints? Only mutating endpoints?
- At the application layer or at infrastructure (nginx, a gateway)?
- This matters enormously. If rate limiting belongs at infrastructure, writing Express middleware is the wrong solution.

**What is being limited?**
- Per IP address?
- Per user (requires auth — can't apply to the login endpoint itself)?
- Per API key?
- Globally?

**What happens when the limit is hit?**
- 429 with Retry-After header?
- Soft throttling (slow responses)?
- Hard block for the remainder of the window?

**Where is the rate limit state stored?**
- In-memory (simple, per-process — breaks with horizontal scaling)
- Redis (distributed, correct at scale, requires another dependency)
- Database (works, but adds DB load on already-hot endpoints)

**What are the limits?**
- How many requests per window?
- What's the window size?
- Different limits for different endpoints?

Most of these have right answers once you understand the context. But the AI doesn't know the context. If you just ask it to "add rate limiting," it will make all these choices for you, based on what's most common in training data — not what's right for your system.

So before prompting for any code: have a planning conversation.

---

## Part 2: The Planning Conversation

This is done in chat — not in the code editor. The goal is to make decisions, not produce code.

---

**Prompt:**

```
I need to add rate limiting to an Express 4.18 / Node 20 REST API. 
The API has about 500 RPS at peak, runs as a single process right now 
but might go multi-process in 6–12 months. Currently no rate limiting exists.

I specifically care about the auth endpoints — login (POST /auth/login) 
and token refresh (POST /auth/refresh). These are the ones that get 
targeted by credential stuffing attacks.

Walk me through the key decisions I need to make before implementing. 
What are the options for each and what would you recommend for a system 
at this scale?
```

**AI response (summarized for length):**

```
The main decisions:

1. Storage backend: At 500 RPS single-process now, in-memory works. 
   express-rate-limit uses an in-memory store by default and handles 
   that load fine. When you go multi-process, you'd swap the store for 
   Redis using rate-limit-redis. The swap is designed to be seamless — 
   same middleware, different store. Recommend: start with in-memory, 
   design the code to accept a store parameter.

2. What to limit by: For auth endpoints specifically, IP address is correct. 
   User-based limits can't apply to login (user isn't authenticated yet). 
   For /auth/refresh, you could limit by user ID from the refresh token, 
   but IP is simpler and sufficient for credential stuffing protection.

3. The limits: OWASP recommends 5–10 attempts per 15 minutes for login.
   That's conservative — legitimate users rarely fail login more than 
   2-3 times. 10 per 15 minutes is a reasonable starting point.
   Token refresh can be more permissive: 60 per 15 minutes (legitimate 
   clients refresh frequently).

4. Response format: 429 with Retry-After header. The header value should 
   be seconds until the window resets. Include a JSON body: 
   {error: 'Too many requests', retryAfter: <seconds>}.

5. Trust proxy: If you're behind a load balancer or reverse proxy, you 
   need app.set('trust proxy', 1) for the IP detection to work correctly. 
   Without this, all requests appear to come from the proxy's IP — you'd 
   effectively rate limit your entire user base after 10 requests.

Recommendation: use express-rate-limit (maintained, well-tested, 
flexible store interface). Don't write your own.
```

---

**This is the planning conversation doing its job.** The AI surfaced:
- The `trust proxy` issue (would have been a production bug)
- The store swap path for when multi-process happens
- Specific, defensible numbers

Now you make decisions:

- **Storage:** In-memory now, Redis-ready (design for store injection)
- **What's limited:** IP address
- **Login limits:** 10 requests per 15 minutes
- **Refresh limits:** 60 requests per 15 minutes
- **Response:** 429 + Retry-After header + JSON body
- **Library:** express-rate-limit

One more question before writing the spec:

---

**Prompt:**

```
One concern: our login endpoint is behind a Cloudflare proxy. 
The real client IP comes in the CF-Connecting-IP header. 
Does express-rate-limit handle this? What do I need to configure?
```

**AI response:**

```
Yes, but it requires configuration. express-rate-limit uses 
req.ip by default, which Express derives from the X-Forwarded-For 
header (when trust proxy is set). Cloudflare sets X-Forwarded-For 
correctly, so trust proxy: 1 is enough for most setups.

However, CF-Connecting-IP is more reliable when you're behind Cloudflare — 
it's the original client IP without any intermediate proxies. You can 
tell express-rate-limit to use it directly:

keyGenerator: (req) => req.headers['cf-connecting-ip'] as string || req.ip

Make sure to validate that this header actually exists before trusting it — 
if the API is ever accessed without going through Cloudflare, 
CF-Connecting-IP won't be set and you'd fall back to req.ip.
```

---

Good. That's a real production concern and now it's handled in the spec, not discovered in a post-incident review.

---

## Part 3: Writing the Spec

Before writing the context file, write the spec for this specific feature. Five minutes.

```markdown
## Feature: Auth Endpoint Rate Limiting

### What it does
Limits requests to POST /auth/login and POST /auth/refresh per IP address.
Protects against credential stuffing on login, and refresh token abuse.

### Endpoints and limits
- POST /auth/login: 10 requests per 15-minute window, per IP
- POST /auth/refresh: 60 requests per 15-minute window, per IP

### IP resolution
- Primary: CF-Connecting-IP header (Cloudflare)
- Fallback: req.ip (requires trust proxy: 1 on app)
- Validate CF-Connecting-IP exists before using it

### Storage
- express-rate-limit with default in-memory store
- Store injected via constructor argument (to swap for Redis later)
- Export a createRateLimiter factory function, not a pre-configured instance

### On limit exceeded
- HTTP 429
- Response body: { error: 'Too many requests', retryAfter: <seconds> }
- Retry-After header with the same value (seconds)

### What's NOT in scope
- Rate limiting on any other endpoints
- User-based (post-auth) rate limiting
- Redis store implementation
- Blocking IPs permanently

### Integration points
- Applied as route-level middleware on /auth/login and /auth/refresh
- app.ts already has trust proxy settings — verify they're set correctly
- Not applied globally
```

---

## Part 4: Updating the Context File

Before the implementation session, update `CLAUDE.md`:

```markdown
## Current work
Implementing auth endpoint rate limiting. Spec in docs/rate-limiting-spec.md.
Key decisions: express-rate-limit, in-memory store, IP-based, 
login=10/15min, refresh=60/15min, CF-Connecting-IP as primary key.

## New pattern being introduced
Middleware in src/middleware/ directory.
Factory function pattern: createRateLimiter(options) returns middleware.
Store is injected — don't hardcode MemoryStore.
```

---

## Part 5: Implementation — Session 1

Now we actually start writing code. The context file is updated. The spec is written. The decisions are made. The first prompt should be narrow.

---

**Prompt:**

```
I'm adding rate limiting to my Express API. Spec:

- express-rate-limit v7 (already installed)
- Factory function: createRateLimiter(options: RateLimiterOptions) 
  returns RequestHandler
- Options: { windowMs: number, max: number, keyPrefix: string }
- IP from CF-Connecting-IP header, fallback to req.ip
- 429 on limit exceeded: JSON {error: 'Too many requests', retryAfter: <number>}
- Retry-After header set to seconds remaining
- File: src/middleware/rateLimiter.ts

Current middleware directory has: auth.ts, validate.ts, errorHandler.ts.
The auth.ts pattern is attached for style reference:

[auth.ts content pasted — 35 lines]
```

**AI response:**

```typescript
import rateLimit, { Options, RateLimitRequestHandler } from 'express-rate-limit'
import { Request, Response } from 'express'

interface RateLimiterOptions {
  windowMs: number
  max: number
  keyPrefix: string
  store?: Options['store']
}

export function createRateLimiter(options: RateLimiterOptions): RateLimitRequestHandler {
  const { windowMs, max, keyPrefix, store } = options

  return rateLimit({
    windowMs,
    max,
    keyGenerator: (req: Request): string => {
      const cfIp = req.headers['cf-connecting-ip']
      const ip = Array.isArray(cfIp) ? cfIp[0] : cfIp || req.ip || 'unknown'
      return `${keyPrefix}:${ip}`
    },
    handler: (req: Request, res: Response) => {
      const retryAfter = Math.ceil(
        (req.rateLimit.resetTime.getTime() - Date.now()) / 1000
      )
      res.setHeader('Retry-After', retryAfter)
      res.status(429).json({
        error: 'Too many requests',
        retryAfter,
      })
    },
    standardHeaders: false,
    legacyHeaders: false,
    ...(store ? { store } : {}),
  })
}
```

---

**Review before moving on.** Ask the AI to explain it back:

**Prompt:** `Walk me through what this does, especially the keyGenerator and the retryAfter calculation.`

**AI response:**

```
keyGenerator builds a unique key per IP. It prefers CF-Connecting-IP — 
handles the array case (multiple IPs in the header, takes the first). 
Falls back to req.ip, then 'unknown'. The keyPrefix separates counters 
for different endpoints — login and refresh won't share counters.

retryAfter is calculated from req.rateLimit.resetTime, which express-rate-limit 
populates. It's the timestamp when the current window expires. We subtract 
Date.now() and convert to seconds, rounding up.

One thing to flag: req.rateLimit.resetTime could potentially be undefined 
in edge cases (if the request was the very first and the window just started). 
You may want to add a fallback: 
const retryAfter = req.rateLimit?.resetTime 
  ? Math.ceil((req.rateLimit.resetTime.getTime() - Date.now()) / 1000)
  : Math.ceil(windowMs / 1000)
```

Good catch. The AI flagged its own edge case in the explanation. Update the code.

**Prompt:** `Good catch. Update the handler to use that fallback.`

**AI response updates just the handler:**

```typescript
handler: (req: Request, res: Response) => {
  const retryAfter = req.rateLimit?.resetTime
    ? Math.ceil((req.rateLimit.resetTime.getTime() - Date.now()) / 1000)
    : Math.ceil(windowMs / 1000)
  res.setHeader('Retry-After', retryAfter)
  res.status(429).json({
    error: 'Too many requests',
    retryAfter,
  })
},
```

Verify: does `req.rateLimit` exist as a type? Check the express-rate-limit v7 types. It does — the package augments the Express Request type. Good.

Now: apply the middleware to the routes.

---

**Prompt:**

```
Apply the rate limiters to the auth routes. Current auth router is attached 
[routes/auth.ts pasted — 42 lines]. 

Login limiter: windowMs: 15 * 60 * 1000, max: 10, keyPrefix: 'rl:login'
Refresh limiter: windowMs: 15 * 60 * 1000, max: 60, keyPrefix: 'rl:refresh'

Apply as route-level middleware, not router-level. Don't change anything 
else in the file.
```

**AI response — the relevant part:**

```typescript
const loginLimiter = createRateLimiter({
  windowMs: 15 * 60 * 1000,
  max: 10,
  keyPrefix: 'rl:login',
})

const refreshLimiter = createRateLimiter({
  windowMs: 15 * 60 * 1000,
  max: 60,
  keyPrefix: 'rl:refresh',
})

router.post('/login', loginLimiter, loginHandler)
router.post('/refresh', refreshLimiter, refreshHandler)
```

Clean. Doesn't touch anything else. Exactly what was asked.

---

## Part 6: Testing the Implementation

Run the existing test suite first:

```bash
npm test
# All 47 tests pass
```

Good. Nothing broke. Now write tests for the new behavior.

---

**Prompt:**

```
Write tests for the rate limiter middleware. The test should verify:
1. Requests under the limit pass through (200 from the route)
2. Request at exactly max is still allowed (boundary condition)
3. Request exceeding max gets 429 with correct body and Retry-After header
4. Different IPs have independent counters
5. Requests with CF-Connecting-IP use that header for keying

Use supertest and Jest (our existing pattern). The mock app pattern is 
in tests/helpers/testApp.ts (attached — 28 lines). 
Don't test the actual auth logic — mock loginHandler to return 200.
```

**AI writes 60 lines of tests.** Before running them, read them. Things to check:

- Test #2 (boundary): does it make exactly `max` requests? Confirmed.
- Test #4 (different IPs): does it reset the mock store between tests? Check — yes, using `beforeEach` cleanup.
- Test #5 (CF-Connecting-IP): does it set the header correctly in the test request? Confirmed.

One issue noticed while reading: the AI mocked time for the window expiry test but didn't restore the mock. Jest's fake timers need explicit cleanup.

**Prompt:** `In the window expiry test, you're using jest.useFakeTimers() but not restoring real timers after. Add afterEach cleanup.`

**AI adds:**

```typescript
afterEach(() => {
  jest.useRealTimers()
})
```

Run the tests:

```bash
npm test src/middleware/rateLimiter.test.ts
# 5 tests pass
```

---

## Part 7: A Detour — Where Things Went Wrong

During manual testing, something unexpected: hitting the login endpoint from the dev machine returned 429 after the first request in certain conditions.

Not after 10 requests. After 1.

This looked like a bug in the implementation. First instinct: paste the error into a new AI prompt. Wrong move. That's the reactive debugging anti-pattern.

Pause. Think. What could cause rate limiting to trigger on the first request?

- The IP is resolving to `unknown` (the fallback in keyGenerator), and multiple services share the same `unknown` counter
- `trust proxy` isn't set correctly and all IPs appear the same
- The counter is being shared across test requests from a previous test run
- Something is wrong with how the dev environment resolves CF-Connecting-IP

Check the dev environment: no Cloudflare in development. `CF-Connecting-IP` header doesn't exist. Fallback to `req.ip`. What is `req.ip` in the dev environment?

```javascript
// Quick debug route (temporary)
app.get('/debug-ip', (req, res) => {
  res.json({ ip: req.ip, headers: req.headers })
})
```

Result: `req.ip` is `::1` (IPv6 localhost). That's fine — it should be the same for all dev requests.

But wait. Check the keyPrefix. The counter key is `rl:login:::1`. Every request from localhost goes through the same counter. After 10 login attempts in the dev environment (during a test session earlier), the counter maxed out and didn't reset because the server stayed running.

Not a bug. Expected behavior. The in-memory store persists across requests for the lifetime of the process.

Fix for development: either restart the server, or add a dev-only route to clear the rate limit store. Not worth building the second one — just document it.

The lesson: before pasting an error into AI, think for two minutes. The issue was environmental, not in the code.

---

## Part 8: The Commit

Full diff review before committing. Files changed:
- `src/middleware/rateLimiter.ts` — new file, 45 lines
- `src/routes/auth.ts` — 6 lines changed (imports + 2 middleware applications)
- `src/middleware/rateLimiter.test.ts` — new file, 68 lines

Read every changed line. Check:
- Does the middleware have any exposed attack surface? (No — it only reads headers and counters, writes nothing)
- Did AI modify anything in auth.ts beyond what was asked? (No)
- Are the test assertions meaningful? (Yes — checked while reading earlier)

One thing noticed in the diff: AI added an import I didn't check — `Options` from express-rate-limit. Is it used? Yes — it's in the `store?: Options['store']` type. Fine.

Commit message:

```
Add IP-based rate limiting to auth endpoints

Login: 10 req/15min, Refresh: 60 req/15min, keyed by IP.
Uses CF-Connecting-IP header (Cloudflare) with fallback to req.ip.
Store injected via constructor for Redis migration path.

Protects against credential stuffing on /auth/login.
429 response includes Retry-After header and seconds in body.

In-memory store resets on process restart — document in runbook.
```

Commit.

---

## Part 9: What Made This Session Work

Looking back at what happened:

**The planning conversation happened before any code.** The `trust proxy` and CF-Connecting-IP issues were surfaced before they could become production bugs. The decision about in-memory-first with a Redis-ready design was made deliberately, not by accident.

**The spec was written before the first implementation prompt.** The first prompt had everything the AI needed to produce correct code on the first attempt. There was no iteration on the basic structure — only refinement (the resetTime edge case).

**"Explain it back to me" caught a real bug.** The AI flagged the resetTime edge case in its own explanation. That would have been a runtime error in a specific — probably rare but real — condition.

**The detour was handled without AI.** The development environment issue didn't warrant an AI prompt. Two minutes of thinking identified the cause. Recognizing when to debug yourself vs. when to use AI is part of the practice.

**The diff was read.** Not skimmed. The import check caught nothing (the import was fine), but checking it is how you catch the ones that aren't.

Total prompts to AI: 7. Total time: ~3 hours including planning. The implementation itself (after planning and spec) was about 90 minutes.

---

## Reference: The Prompts, in Order

1. Planning: understanding the decisions to make
2. Planning: Cloudflare IP header specifics
3. Implementation: create the rateLimiter middleware file
4. Review: explain it back
5. Refinement: fix the resetTime edge case
6. Integration: apply to routes
7. Tests: write the test suite

Seven prompts, each with clear scope and sufficient context. No iteration on basic structure. The planning up front is what made the implementation straight-line.