# Debugging Session Walkthrough: Tracking Down a Race Condition

This one took four hours. It should have taken two, but the first theory was wrong and it took longer than it should have to figure that out. That part's in here too.

**The bug:** A Node.js task management API has an intermittent issue where two concurrent requests can both successfully claim the same task. Tasks are supposed to be claimable only once — first caller gets it, everyone else gets 409. It works 95% of the time. Under load it fails.

**The stack:** Node 20, Express, PostgreSQL 15, node-postgres (pg), TypeScript.

**The symptoms:**
- Only happens under concurrent load (load test: 50 VUs hammering `/tasks/:id/claim`)
- In logs: two requests for the same task both return 200
- In database: `claimed_by` has one user, but two users think they own the task
- Doesn't reproduce locally with manual testing

This is a textbook race condition. The diagnosis is going to require understanding the exact sequence of operations and where the window opens.

---

## Part 1: Before Touching AI

Don't open a chat tab yet. Read the code first.

Here's the claim endpoint logic:

```typescript
async function claimTask(taskId: string, userId: string): Promise<Task> {
  const task = await db.query(
    'SELECT * FROM tasks WHERE id = $1',
    [taskId]
  )

  if (!task.rows[0]) {
    throw new AppError('Task not found', 404)
  }

  if (task.rows[0].claimed_by !== null) {
    throw new AppError('Task already claimed', 409)
  }

  const updated = await db.query(
    `UPDATE tasks 
     SET claimed_by = $1, claimed_at = NOW() 
     WHERE id = $2 
     RETURNING *`,
    [userId, taskId]
  )

  return updated.rows[0]
}
```

Stare at this for a minute.

The race condition is obvious once you see it: there's a gap between reading the task state (`SELECT`) and writing the new state (`UPDATE`). Two concurrent requests can both do the `SELECT`, both see `claimed_by = null`, both pass the check, and both execute the `UPDATE`. Last writer wins — PostgreSQL's row-level locking prevents a torn write, but it doesn't prevent two sequential writes that both thought they were first.

This is a classic check-then-act race condition. In database terms: you need a `SELECT FOR UPDATE` or an atomic conditional update.

Now that you understand the problem, open the chat.

---

## Part 2: The Initial AI Conversation

The instinct to fight: just paste the error and ask for a fix. Don't.

Pasting "I have a race condition in my task claiming endpoint" without context produces generic answers about transactions and locking. Technically correct, not useful for your specific situation.

---

**Prompt:**

```
I have a race condition in a PostgreSQL task-claiming endpoint. Here's the 
current code:

[claimTask function pasted]

Two concurrent requests can both pass the "claimed_by !== null" check and 
both execute the UPDATE, resulting in the last writer's userId in the DB 
but both callers getting 200.

I understand the problem: the SELECT and UPDATE aren't atomic. 
I see two fixes:
1. SELECT FOR UPDATE to lock the row before reading it
2. Change the UPDATE to be conditional: WHERE id = $1 AND claimed_by IS NULL, 
   check affected rows

Which would you recommend for this use case, and why? Are there other 
approaches I'm not considering?
```

Notice what this prompt does: it demonstrates that the problem is already understood. This focuses the AI on decision-making rather than diagnosis. It also asks for options the developer might not have considered.

**AI response:**

```
Both approaches work. Here's the practical difference:

SELECT FOR UPDATE: Locks the row when you read it. Other transactions trying 
to read (with FOR UPDATE) or modify the same row will block until your 
transaction commits. This is correct but introduces contention — under high 
load, many requests will queue behind each other waiting for the lock.

Conditional UPDATE (WHERE claimed_by IS NULL): Let all requests race to the 
UPDATE. PostgreSQL's row-level locking ensures only one UPDATE wins at a time. 
The loser gets 0 rows affected and you return 409. This is optimistic 
concurrency — no blocking, just detection.

For task claiming, I'd recommend the conditional UPDATE approach:
- It's simpler (no need to open an explicit transaction)
- It scales better under load (requests don't block each other)
- It matches the semantics: you don't care who gets there first, 
  you care that exactly one person succeeds

A third option worth knowing: advisory locks. PostgreSQL's 
pg_try_advisory_xact_lock() lets you acquire a named lock without holding 
a row lock. Useful when the check and act span multiple tables. Probably 
overkill here.

One thing to add regardless of approach: you should verify the returned row 
after the UPDATE. Currently you're returning updated.rows[0] without checking 
if it's defined — if the conditional WHERE excludes the row, rows[0] is 
undefined and you'd throw a confusing error rather than a clean 409.
```

---

Good. Conditional UPDATE is the right call for this case. And the AI spotted a second bug: the missing row-count check after the UPDATE. That one would have produced a confusing undefined error on the race-condition loser path, not a clean 409.

---

## Part 3: The First Fix Attempt (That Was Wrong)

**Prompt:**

```
Implement the conditional UPDATE approach. The fix should:
1. Change the UPDATE to include WHERE claimed_by IS NULL
2. Check affected rows — if 0, the task was already claimed, throw 409
3. Keep the initial SELECT for the "task not found" check (404 case)

Same file, same function signature.
```

**AI response:**

```typescript
async function claimTask(taskId: string, userId: string): Promise<Task> {
  const task = await db.query(
    'SELECT * FROM tasks WHERE id = $1',
    [taskId]
  )

  if (!task.rows[0]) {
    throw new AppError('Task not found', 404)
  }

  const updated = await db.query(
    `UPDATE tasks 
     SET claimed_by = $1, claimed_at = NOW() 
     WHERE id = $2 AND claimed_by IS NULL
     RETURNING *`,
    [userId, taskId]
  )

  if (updated.rowCount === 0) {
    throw new AppError('Task already claimed', 409)
  }

  return updated.rows[0]
}
```

This looks correct. Read it carefully.

There's still a race condition. It's smaller, but it's there.

The `SELECT` and `UPDATE` are still two separate queries. The `SELECT` is now only used for the 404 check — task existence. A task could be deleted between the SELECT and the UPDATE. In that case, the UPDATE returns 0 rows, and the caller gets 409 ("already claimed") instead of 404 ("not found").

For this specific use case: tasks probably aren't deleted concurrently with being claimed, so this might be acceptable. But it's worth understanding. And there's a cleaner solution.

---

**Prompt:**

```
Wait — there's still a TOCTOU issue. If the task is deleted between the 
SELECT (existence check) and the UPDATE, the caller gets 409 instead of 404. 
We probably can't distinguish "already claimed" from "doesn't exist" with 
just the UPDATE.

Is there a way to handle both 404 and 409 correctly with a single query?
```

**AI response:**

```
Yes. You can do this with a single UPDATE that returns enough information 
to distinguish the cases:

Option 1: Return the pre-update row state

UPDATE tasks
SET claimed_by = $1, claimed_at = NOW()
WHERE id = $2 AND claimed_by IS NULL
RETURNING id, claimed_by, (SELECT claimed_by FROM tasks WHERE id = $2) as prev_claimed_by

This is awkward — the subquery runs before the update, which is what you want, 
but it's hard to read.

Option 2: Single query with existence check via CASE

Actually, the cleanest approach: don't use RETURNING to distinguish. 
Instead, do one query to check existence, and rely on the conditional UPDATE 
for the atomicity. The "task deleted between check and update" scenario is 
genuinely a 409 or a 404 depending on your data model — in most task systems, 
tasks aren't deleted while active, so mapping it to 409 is acceptable.

Option 3: Use a CTE

WITH task_check AS (
  SELECT id, claimed_by FROM tasks WHERE id = $1
)
UPDATE tasks t
SET claimed_by = $2, claimed_at = NOW()
FROM task_check
WHERE t.id = task_check.id AND task_check.claimed_by IS NULL
RETURNING t.*, task_check.claimed_by as prev_claimed_by

This runs atomically. If the task doesn't exist, task_check is empty and 
the UPDATE affects 0 rows. You can check rowCount = 0, but you still can't 
distinguish "didn't exist" from "already claimed" with just rowCount.

For your use case, I'd stick with the two-query approach. The delete-during-claim 
race is extremely unlikely and the 409 vs 404 distinction for that case is 
probably not observable by real users. Document the edge case and move on.
```

---

**Disagree with the conclusion. Push back.**

The AI is recommending accepting a known incorrect behavior because it's "unlikely." That's a sycophancy trap in reverse — the AI might be right, but the reasoning deserves scrutiny.

**Prompt:**

```
I want to push back on "acceptable." The reason I care: if a task is deleted 
by an admin while a user is trying to claim it, the user gets "Task already 
claimed" — which is confusing and wrong. They might file a support ticket. 
We have a soft-delete (deleted_at timestamp), not hard delete, so this is 
more likely than you might think — admins soft-delete tasks regularly.

Is the CTE approach cleaner than it looks? Can we make it distinguish 
"task doesn't exist or is soft-deleted" from "task exists but is claimed"?
```

**AI response:**

```
Yes, with soft delete this is much more tractable. Here's a CTE that gives 
you a status you can branch on:

WITH task_status AS (
  SELECT 
    id,
    claimed_by,
    deleted_at,
    CASE 
      WHEN deleted_at IS NOT NULL THEN 'deleted'
      WHEN claimed_by IS NOT NULL THEN 'claimed'
      ELSE 'available'
    END as status
  FROM tasks 
  WHERE id = $1
)
UPDATE tasks t
SET claimed_by = $2, claimed_at = NOW()
FROM task_status
WHERE t.id = task_status.id 
  AND task_status.status = 'available'
RETURNING t.id, t.claimed_by, task_status.status as pre_update_status

If rowCount = 0: check if the task_status CTE found anything. 
If it didn't find the row: 404.
If it found the row but status was 'claimed' or 'deleted': return that status.

But — you can't directly query task_status after the query runs.
What you can do: run task_status as a separate SELECT if the UPDATE returns 
0 rows. This adds a second query only in the failure case (which is rare), 
so it doesn't hurt the happy path.

Revised approach:
1. Conditional UPDATE (WHERE claimed_by IS NULL AND deleted_at IS NULL)
2. If rowCount > 0: return the updated row (success)  
3. If rowCount = 0: run a diagnostic SELECT to determine why — 
   task not found, deleted, or already claimed
4. Throw the appropriate error

The diagnostic SELECT only runs on failure — not on every claim request.
```

---

This is correct and better than the first suggestion. The push-back was worth it.

---

## Part 4: Final Implementation

**Prompt:**

```
Implement the revised approach:
1. Conditional UPDATE: WHERE id = $1 AND claimed_by IS NULL AND deleted_at IS NULL
2. If rowCount > 0: success
3. If rowCount = 0: diagnostic SELECT to get task status
4. Map status to: 404 (not found), 404 (deleted — same response), 409 (claimed)

Same function signature. Keep the AppError pattern. Add the diagnostic 
SELECT as a private helper function in the same file.
```

**AI response:**

```typescript
async function getTaskStatus(
  taskId: string
): Promise<'not_found' | 'deleted' | 'claimed' | 'available'> {
  const result = await db.query(
    'SELECT claimed_by, deleted_at FROM tasks WHERE id = $1',
    [taskId]
  )

  if (!result.rows[0]) return 'not_found'
  if (result.rows[0].deleted_at !== null) return 'deleted'
  if (result.rows[0].claimed_by !== null) return 'claimed'
  return 'available'
}

async function claimTask(taskId: string, userId: string): Promise<Task> {
  const updated = await db.query(
    `UPDATE tasks 
     SET claimed_by = $1, claimed_at = NOW() 
     WHERE id = $2 
       AND claimed_by IS NULL 
       AND deleted_at IS NULL
     RETURNING *`,
    [userId, taskId]
  )

  if (updated.rowCount > 0) {
    return updated.rows[0]
  }

  const status = await getTaskStatus(taskId)

  switch (status) {
    case 'not_found':
    case 'deleted':
      throw new AppError('Task not found', 404)
    case 'claimed':
      throw new AppError('Task already claimed', 409)
    case 'available':
      // This shouldn't happen: task is available but UPDATE returned 0 rows.
      // Possible under extreme concurrent conditions. Retry or treat as 409.
      throw new AppError('Task already claimed', 409)
  }
}
```

---

**Read this carefully before approving.**

The `'available'` case in the switch: the AI is right that this shouldn't happen, but the comment is misleading. If a task shows as `available` in the diagnostic query after the UPDATE returned 0 rows, it means something more unusual happened — possibly that between the UPDATE and the diagnostic SELECT, the task was unclaimed by another process, or there's a bug. Treating it as 409 is defensible but we should log it.

**Prompt:**

```
In the 'available' case of the switch: you're right that this shouldn't happen, 
but if it does, I want to know about it. Log an error with the taskId and userId 
before throwing. Use the logger from src/utils/logger.ts.
```

**AI updates:**

```typescript
case 'available':
  logger.error('claimTask: UPDATE returned 0 rows but task appears available', {
    taskId,
    userId,
  })
  throw new AppError('Task already claimed', 409)
```

Good. Now there's a signal if this weird state occurs in production.

---

## Part 5: Verifying the Fix Actually Fixes the Problem

This is the part that gets skipped. Don't skip it.

The fix looks correct. The logic is sound. But race conditions are notoriously hard to test — the bug only appeared under concurrent load, and the fix can only be verified under concurrent load.

**Prompt:**

```
Write a load test scenario using k6 that will expose the original race condition 
if it still exists. The test should:
- Send 50 concurrent requests to POST /tasks/:id/claim for the same task ID
- Verify that exactly 1 request returns 200
- Verify all others return 409
- Log any 200 responses beyond the first (these are the bug)

I'll use this to test before and after the fix. k6 syntax.
```

**AI response:**

```javascript
import http from 'k6/http'
import { check, sleep } from 'k6'
import { Counter } from 'k6/metrics'

const successCount = new Counter('successful_claims')
const raceConditionCount = new Counter('race_condition_detected')

export const options = {
  vus: 50,
  iterations: 50, // 50 total requests, all for the same task
}

const BASE_URL = __ENV.BASE_URL || 'http://localhost:3000'
const TASK_ID = __ENV.TASK_ID
const AUTH_TOKEN = __ENV.AUTH_TOKEN

export default function () {
  const res = http.post(
    `${BASE_URL}/tasks/${TASK_ID}/claim`,
    null,
    {
      headers: {
        Authorization: `Bearer ${AUTH_TOKEN}`,
        'Content-Type': 'application/json',
      },
    }
  )

  if (res.status === 200) {
    successCount.add(1)
    if (successCount.value > 1) {
      raceConditionCount.add(1)
      console.error(`RACE CONDITION: ${TASK_ID} claimed twice. VU: ${__VU}`)
    }
  }

  check(res, {
    'status is 200 or 409': (r) => r.status === 200 || r.status === 409,
    'not a 500': (r) => r.status !== 500,
  })
}

export function handleSummary(data) {
  const successes = data.metrics.successful_claims?.values?.count || 0
  const races = data.metrics.race_condition_detected?.values?.count || 0

  console.log(`\nResults:`)
  console.log(`  Total requests: 50`)
  console.log(`  Successful claims: ${successes}`)
  console.log(`  Race conditions detected: ${races}`)
  console.log(`  Test ${races === 0 && successes === 1 ? 'PASSED' : 'FAILED'}`)
}
```

---

**Run the test against the old code first.** (Using a feature branch to get the before state.)

```bash
TASK_ID=task-123 AUTH_TOKEN=... k6 run load-test-claim.js

# Results:
# Successful claims: 3
# Race conditions detected: 2
# Test FAILED
```

Good. The bug is reproducible. Three requests successfully claimed the same task. Now run against the fix:

```bash
# After deploying the fix to the test environment
TASK_ID=task-456 AUTH_TOKEN=... k6 run load-test-claim.js

# Results:
# Successful claims: 1
# Race conditions detected: 0
# Test PASSED
```

The fix works under the same load that triggered the bug.

---

## Part 6: What Took Longer Than It Should Have

Four hours instead of two. Where did the extra time go?

**The first thirty minutes:** Before writing the first prompt, spent too long re-reading the old code trying to find something other than the obvious race condition. Kept second-guessing the diagnosis. Should have trusted the initial read, confirmed it in the planning prompt, and moved on.

**The first fix:** Accepted the AI's first implementation without catching the remaining SELECT/UPDATE race on soft-deletes. Spent forty minutes going back on this after thinking through the soft-delete scenario. The lesson: "looks correct" after reading is not the same as "is correct after thinking about your specific data model."

**The push-back:** When the AI said the delete-during-claim race was "probably acceptable," took a few minutes to formulate the push-back. Worth it — the final implementation is clearly better. But should have been faster to question the recommendation.

**The k6 test:** Spent twenty minutes trying to write the load test without AI before giving up and prompting for it. In retrospect, should have started with the prompt — k6 syntax is specific enough that looking it up manually was slower.

---

## Part 7: The Commit

Read the diff:

- `src/services/tasks.ts`: `claimTask` function replaced (35 lines removed, 52 added). `getTaskStatus` helper added (16 lines).
- `tests/services/tasks.test.ts`: 4 new tests (covering 404, 404-deleted, 409, success path). 1 existing test updated.
- `tests/load/claim-race-condition.js`: New k6 load test.

Check the tests. The AI wrote:
1. Test for task not found → 404 ✓
2. Test for soft-deleted task → 404 ✓
3. Test for already claimed → 409 ✓
4. Test for successful claim → 200 with task returned ✓

Missing: a test for the `'available'` edge case in the switch. That case is intentionally unreachable under normal conditions, so not testing it directly is acceptable — but document it.

One thing noticed in the diff: the AI removed the old import for a `TaskNotFoundError` class that was only used in the old SELECT check. The import is now unused. The TypeScript compiler would catch this, but it's good to notice manually.

Check for unused imports: none. The AI cleaned it up.

Run the full test suite:

```bash
npm test
# 51 tests pass (47 existing + 4 new)
```

Commit:

```
Fix race condition in task claim endpoint

Two concurrent requests could both pass the claimed_by check and 
both succeed. Classic TOCTOU.

Fix: atomic conditional UPDATE (WHERE claimed_by IS NULL AND deleted_at IS NULL).
Diagnostic SELECT runs only on failure path to determine correct error code.

- 404 for missing or soft-deleted tasks
- 409 for already-claimed tasks  
- Logs an error if task appears available after failed UPDATE (shouldn't happen)

Load test confirms fix: 50 concurrent claim requests → exactly 1 success.
k6 test in tests/load/claim-race-condition.js for regression testing.
```

---

## What Made This Session Work

**Read the code before touching AI.** The race condition was diagnosed before the first prompt was written. This made the first prompt useful (decision-making) instead of diagnostic (here's my bug, what is it?).

**Framed the first prompt as a decision, not a diagnosis.** Got tradeoff analysis instead of a generic "here's how to fix race conditions" response.

**Pushed back when the recommendation was wrong.** The AI's "probably acceptable" conclusion about the soft-delete case was wrong for this specific system. Pushing back with specific reasoning got a better answer.

**Verified with load testing.** The fix looked correct. Load testing confirmed it was. "Looks correct" is not enough for a race condition fix — these bugs only exist under concurrent load.

**The "available" edge case got an error log.** Not because it's expected to happen. Because if it does happen in production, you want to know.

---

## The Prompts, in Order

1. Initial planning: presenting the diagnosis, asking for approach comparison
2. First implementation: conditional UPDATE approach
3. Push-back: reconsidering the SELECT/UPDATE gap for soft-deletes
4. Revised approach clarification: CTE vs two-query approach
5. Final implementation: full function with diagnostic helper
6. Refinement: add error logging to the edge case
7. Load test: k6 script for verification

Seven prompts over four hours — but two of those hours were thinking time, reading time, and test execution time. Active prompting was maybe forty minutes.

That ratio is roughly right. Debugging is mostly thinking. AI is a thinking partner, not a replacement for it.