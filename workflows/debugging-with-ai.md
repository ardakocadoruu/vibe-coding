# Debugging with AI

Debugging with AI is a different skill from building with AI. When you're building, you're giving the AI a spec and evaluating whether the output matches. When you're debugging, you don't fully understand the problem yet — and neither does the AI. You're thinking together, not delegating.

Most people approach AI debugging the same way they approach AI building: describe the thing, accept the output, apply it. That works about 30% of the time, which feels good until you realize the other 70% either wasted your time or made things worse.

Here's how to do it better.

---

## The Common Mistake: Pasting Just the Error

This is the most common failure mode in AI-assisted debugging:

```
I'm getting this error:
TypeError: Cannot read properties of undefined (reading 'map')
```

The AI will produce something. It might even be right, by accident. But it's working with almost no information:

- It doesn't know what data structure you expected
- It doesn't know which line threw the error
- It doesn't know what the data actually was at runtime
- It doesn't know the shape of your component or function
- It doesn't know what you recently changed

So it guesses. It produces the most common fix for that error pattern — probably something like "check if the array exists before mapping it." That might fix the symptom. It almost certainly doesn't fix the root cause, because the root cause isn't in the error message.

---

## The "Explain This Error" Prompt vs the "Here's the Context, What's Wrong?" Prompt

Compare these two approaches to the same problem.

### The weak prompt

```
Getting this error in React:
TypeError: Cannot read properties of undefined (reading 'map')
    at UserList (UserList.jsx:12)
```

The AI responds: "This error means you're calling .map() on undefined. Try adding a check: `{users && users.map(...)}` or `{users?.map(...)}`"

This is technically true and completely useless. You've added a null check that hides the real problem — `users` is undefined when it shouldn't be.

### The strong prompt

```
Getting a React error and I'm not sure why. Here's the context:

Error:
TypeError: Cannot read properties of undefined (reading 'map')
    at UserList (UserList.jsx:12)

Component (UserList.jsx):
```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Parent component (Dashboard.jsx):
```jsx
function Dashboard() {
  const [users, setUsers] = useState();  // <-- initialized here
  
  useEffect(() => {
    fetchUsers().then(data => setUsers(data.users));
  }, []);
  
  return <UserList users={users} />;
}
```

fetchUsers() response shape:
```json
{ "data": { "users": [...] } }
```

What I expected: users loads from the API, displays in list.
What's happening: crash immediately on render.
```

Now the AI can actually help. It can see:
- `useState()` initializes to `undefined`, not `[]`
- The response is `data.users`, but the code uses `data.users` when it's actually `response.data.users`
- `UserList` receives `users` before the fetch completes

That's three distinct issues, all visible from the context. The error message alone reveals none of them.

---

## Giving AI Enough Context to Actually Help

The rule of thumb: give the AI at least as much information as you'd give a senior developer on a pair programming call.

When you call a colleague over to look at a bug, you don't just show them the error. You explain what you were trying to do, show them the relevant code, tell them what you changed recently, and describe what you expected vs what happened. The AI needs the same.

### The debugging context checklist

Before prompting, have these ready:

**1. The full error, including stack trace**
Not just the first line. The full stack trace shows you where the error propagated from, which is often different from where it originated.

**2. The relevant code**
The function or component where the error occurred, plus any functions it calls that are relevant. Don't paste your whole codebase — just the files mentioned in the stack trace.

**3. What the data looked like at runtime**
This is the one people skip most often. "The API returns user data" is less useful than "the API returns `{ data: { users: [...] } }` but I was destructuring it as `{ users }`." Log the actual values and include them.

**4. What you recently changed**
Most bugs were introduced by a recent change. If you changed something in the last hour, mention it. The AI doesn't have access to your git history — you do.

**5. What you expected vs what happened**
This sounds obvious but it forces clarity. If you can't articulate the expected behavior, you don't fully understand the system yet, and the AI definitely won't.

**6. What you've already tried**
Don't make the AI suggest things you've already ruled out. "I've already confirmed the API is returning the right data" eliminates a whole class of suggestions.

### Example: debugging a failing API test

**Without context:**
```
My test is failing:
Expected 200 but got 500
```

**With context:**
```
Integration test failing on POST /auth/login. Expected 200, getting 500.

Test:
```js
it('logs in with valid credentials', async () => {
  const res = await request(app)
    .post('/auth/login')
    .send({ email: 'test@example.com', password: 'password123' });
  expect(res.status).toBe(200);
});
```

Server error log when test runs:
```
Error: secretOrPrivateKey must have a value
    at /node_modules/jsonwebtoken/sign.js:101:20
    at Object.module.exports [as sign] (/node_modules/jsonwebtoken/sign.js:157:12)
    at loginUser (/src/routes/auth.js:34:18)
```

Route handler (auth.js, line 34 is the jwt.sign call):
```js
const token = jwt.sign(
  { userId: user.id, email: user.email },
  process.env.JWT_SECRET,
  { expiresIn: '7d' }
);
```

Test setup (setup.js):
```js
beforeAll(async () => {
  await db.migrate();
  await db.seed();
});
```

What I changed recently: nothing in the auth code, but I moved the test setup file from the root to src/__tests__/.

Question: why would jwt.sign fail with "secretOrPrivateKey must have a value"?
```

With this context, the AI immediately identifies the issue: `JWT_SECRET` isn't in the environment during tests, probably because the `.env` file path broke when the setup file moved. It can point you to loading dotenv in the test setup, or setting `JWT_SECRET` explicitly in the test environment.

---

## Binary Search Debugging with AI

When you have a bug but don't know where it is, binary search is the right structure. The AI is good at this when you use it as a thinking partner rather than an answer machine.

### How it works

Instead of asking "what's wrong?", ask "what should we check first to narrow this down?"

```
I have a bug: the user's subscription status isn't updating in the UI after they upgrade.
The purchase flow completes (Stripe confirms, I see it in the Stripe dashboard),
but the UI still shows them as free tier.

Possible locations:
1. Stripe webhook isn't firing
2. Webhook handler isn't processing the event
3. DB isn't being updated
4. API is reading stale data
5. Frontend is using cached data

What's the highest-leverage thing to check first to eliminate the most possibilities?
```

The AI will reason through the dependency chain. Checking whether the webhook is firing (e.g., checking your webhook logs or Stripe's dashboard) eliminates possibilities 1–4 if it's not firing, or narrows to 2–4 if it is. That's more useful than guessing at the answer.

After each check:
```
Confirmed: the webhook is firing. Here's the Stripe event log entry: [paste].
The webhook endpoint is at POST /webhooks/stripe. Here's the handler: [paste].
What should I check next?
```

Keep bisecting. You'll find it faster than either randomly inspecting code or getting the AI to guess.

### When to stop bisecting and let the AI look at the code

Once you've narrowed it down to a specific function or file, show it to the AI directly. The binary search phase is for locating the problem; once you've located it, the investigation becomes a code review.

---

## When AI Debugging Makes Things Worse

Be honest about this: sometimes asking the AI to help debug produces a confident-sounding fix that doesn't fix the problem, and now you have modified code on top of a broken foundation.

This happens in specific patterns:

### Hallucinated API behavior

The AI thinks `Array.prototype.findLast` is available in Node 14 because it's in the spec. It's not — it landed in Node 18. You apply the fix. The bug changes shape. You're now debugging a different error, and the AI's confidence has made you doubt yourself about what was wrong in the first place.

**What to do:** For any API or method the AI points you at, verify it exists in your actual runtime version. Don't trust the AI's knowledge of what's available when — it's version-agnostic by default, which causes real problems.

### Symptom fixing

You show the AI `TypeError: Cannot read properties of undefined` on a `.filter()` call. It suggests adding `?.filter()`. The error goes away. But `users` is undefined because the fetch failed silently three lines earlier. The optional chaining just masked it.

**What to do:** When a fix makes an error disappear without a clear explanation of *why*, be suspicious. A disappearing error without a corresponding "and here's what was actually wrong" is often a masked error. Ask the AI to explain the root cause, not just the fix.

### Cascade changes

You show the AI a function that's producing wrong output. It modifies the function. The output is still wrong. It modifies it again, in a different way. Now the function is completely different from what you started with, and you're not sure if anything it does is right.

**What to do:** Before applying a second AI-suggested fix, revert to the original state and re-examine. Make sure you understand why the first fix didn't work before trying a second one. Don't let the AI accumulate changes on a broken foundation.

### Confident hallucinations

The AI explains, with great confidence, why the bug is in one place. You spend 20 minutes looking there. It's not. The AI was wrong.

This happens because the AI has no access to your runtime. It's reasoning from the code, not from the actual execution. It can be confidently wrong because confidence is a function of the reasoning structure, not of access to ground truth.

**What to do:** Treat AI reasoning about bugs as a hypothesis, not a diagnosis. Verify empirically — add logging, use a debugger, check the actual values. The AI's theory is a starting point for investigation, not a conclusion.

---

## Rubber Duck Debugging 2.0

The original rubber duck debugging is a technique from software engineering: explain your problem out loud to an inanimate object (a rubber duck). The act of articulating the problem often reveals the solution before the duck responds.

AI is a more interesting rubber duck because it responds. But the most useful AI debugging interactions aren't "here's my code, find the bug" — they're "here's my understanding of what's happening, does my reasoning hold?"

### How to use AI as a thinking partner

Instead of asking for the answer, narrate your current understanding and ask the AI to poke holes in it:

```
Let me describe my current understanding of this bug and tell me if my reasoning
has any gaps.

I think the problem is in the data fetching layer. Here's my reasoning:
- The UI shows "0 results" but the API returns 5 items when I test it in Postman
- This means either the API is returning different data to the browser than to Postman,
  or the frontend is receiving the data but not rendering it
- I've checked the Network tab and the response in the browser is also 5 items
- So the data is arriving correctly
- That means the problem is in how the frontend is processing or rendering the data
- I'm looking at the component that renders the list, and it seems correct

My next step is to add console.log in the component to see what data it's receiving.
Does this reasoning make sense, or am I missing something?
```

This is more useful than "why does my component show 0 results?" for several reasons:
- Articulating the reasoning often reveals the gap yourself, before the AI responds
- The AI can engage with your reasoning directly, validating or challenging specific steps
- You're treating it as a peer review, not an oracle
- The AI's response will be calibrated to your actual level of understanding

### The AI's superpower in this mode

AI is particularly good at asking the right clarifying questions. When you narrate your debugging process, a good AI response will often say something like: "Your reasoning tracks up to step 3, but when you say 'the data is arriving correctly' — have you verified the data structure matches what the component expects, not just the count?" That single question might be the one you needed.

### What this isn't

This is not about having a conversation with the AI for its own sake. It's a structured technique with a specific goal: use the AI's response to either confirm your reasoning or identify where it breaks down. Stay focused on the specific bug, not on general discussion.

---

## Putting It Together: A Complete Debugging Session

Here's what a productive AI debugging session looks like from start to finish.

### The scenario

A Node.js API endpoint that should send a password reset email is silently failing — no error, no email, just a 200 response with no effect.

### Step 1: Gather before prompting

Before opening a chat window:
- Checked server logs: no errors logged when the route is called
- Checked the email service logs: no sends recorded
- Checked the route handler: no obvious errors
- Confirmed the route is being hit (200 response, and added a temp console.log that fires)
- Recent change: moved from Nodemailer to a new email service SDK yesterday

### Step 2: Context-rich prompt

```
Silent failure in a password reset endpoint — it returns 200 but no email is sent.

What I know:
- Route is being hit (confirmed with logging, getting 200)
- No errors in server logs
- Email service (Resend SDK) shows no sends in their dashboard
- This worked yesterday with Nodemailer, switched to Resend SDK this morning

Route handler:
```js
router.post('/auth/forgot-password', async (req, res) => {
  const { email } = req.body;
  const user = await findUserByEmail(email);
  
  if (!user) {
    // Return 200 even if user doesn't exist (security)
    return res.status(200).json({ message: 'If that email exists, we sent a link.' });
  }
  
  const token = generateResetToken();
  await saveResetToken(user.id, token);
  
  sendPasswordResetEmail(user.email, token);  // <-- no await
  
  return res.status(200).json({ message: 'If that email exists, we sent a link.' });
});
```

sendPasswordResetEmail function:
```js
async function sendPasswordResetEmail(email, token) {
  const resend = new Resend(process.env.RESEND_API_KEY);
  
  await resend.emails.send({
    from: 'noreply@example.com',
    to: email,
    subject: 'Reset your password',
    html: `<a href="${process.env.BASE_URL}/reset/${token}">Reset password</a>`
  });
}
```

What's the most likely cause of the silent failure?
```

### Step 3: Engage with the AI's response

The AI identifies two likely issues:
1. `sendPasswordResetEmail` is called without `await` — any error it throws is swallowed silently
2. `RESEND_API_KEY` might not be set in the environment, which would cause a silent auth failure

It suggests adding `await` and wrapping in try/catch to surface the error.

The key: don't just apply the fix. Ask why: "If the API key is missing, wouldn't `new Resend(undefined)` throw immediately?" The AI clarifies: Resend's SDK probably validates the key lazily (on first use), not at instantiation. That's useful context that informs how you verify the fix.

### Step 4: Apply and verify

Add `await` and try/catch. Run again. Now there's an error: `Invalid API key`. The `RESEND_API_KEY` env var wasn't set in the local `.env` file (only in production). Silent failure explained.

### Step 5: Fix properly

Update `.env.example` to document the variable. Add a startup check that logs a warning if `RESEND_API_KEY` isn't set. Done.

Total prompts: 2. Total time with the AI: about 10 minutes. The gathering and reasoning before prompting made the session efficient — the AI wasn't guessing, it was analyzing.

---

## Quick Reference: What to Always Include When Debugging

When something isn't working and you're going to ask for help, include:

1. **The exact error** (full stack trace, not just the message)
2. **The relevant code** (the failing function, plus what it calls)
3. **The actual data** (log it and paste it — don't describe it)
4. **What changed recently** (the bug was probably introduced here)
5. **What you've already tried** (don't make the AI re-suggest it)
6. **Expected vs actual behavior** (be specific)

And remember: the AI's suggestions are hypotheses. Verify empirically before accepting them.