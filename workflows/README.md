# Workflows

Most vibe-coding advice focuses on tools. Which model to use. Which IDE plugin. Which prompt framework. That's almost entirely the wrong thing to optimize for.

The tool is maybe 20% of the outcome. The workflow is the other 80%.

You can be using GPT-4o or Claude 3.5 Sonnet and still produce garbage if your process is broken. You can also get consistently good output from a mediocre model if you know how to work with it. The developers who've figured out AI-assisted coding aren't the ones with the best prompts memorized — they're the ones who've built a repeatable process around the AI's actual capabilities and limitations.

This directory is about that process.

---

## The three failure modes

Almost every bad AI coding experience comes from one of three places:

### 1. No plan

You sit down, open a chat window, and start describing what you want to build. The AI produces something. You react to it. It changes it. You react again. Three hours later you have something that sort of works but doesn't match what you actually needed, and you're not entirely sure how you got here.

This is the most common failure mode because it feels like progress. Output is being generated. Code is appearing. But without a plan — a real one, not "I want to build a todo app" — you're just reacting. The AI can't tell you what you should build. It can only generate what you describe. If your description is fuzzy, the output will be fuzzy. And once you've accepted fuzzy output, you're iterating on a bad foundation.

The fix is front-loading the thinking. Before you write a single prompt, you need to know what you're building, why, and what "done" looks like. The [`plan-implement-verify.md`](./plan-implement-verify.md) guide covers this in detail.

### 2. Too much freedom

You have a plan. But you hand the AI a large, underspecified task and let it make all the decisions. It picks the database schema. It picks the API design. It picks the folder structure. It picks the error handling strategy. None of those choices are *wrong*, exactly, but they're not *yours*, and they don't necessarily fit together or match what the rest of your codebase does.

This is especially brutal in refactoring work. "Refactor this module to be more maintainable" gives the AI so much latitude that it will produce something technically defensible but practically alien. You'll spend more time understanding what it did than you would have spent doing it yourself.

The fix is decomposition and constraint. Smaller tasks, more explicit requirements, clearer boundaries. The AI shouldn't be making architectural decisions — that's your job.

### 3. No verification

The AI produces code. It looks right. You move on.

This is how bugs sneak in. AI output looks confident. The syntax is correct. The logic sounds reasonable when you read it. But AI models hallucinate — not randomly, but in specific predictable ways. They'll use an API that's been deprecated. They'll handle the happy path and silently drop the error. They'll write tests that test the wrong thing. They'll add a feature that almost works.

Skipping verification is fine when the stakes are low and you're moving fast. It's a disaster when you're building something real. The verification phase isn't optional — it's where you catch the 20% of AI output that would have cost you hours to debug later.

---

## What's in here

| File | What it covers |
|------|----------------|
| [`plan-implement-verify.md`](./plan-implement-verify.md) | The core workflow loop. Read this first. |
| [`context-management.md`](./context-management.md) | How to give the AI the right information at the right time. |
| [`multi-agent.md`](./multi-agent.md) | Using multiple AI agents for complex work. |
| [`debugging-with-ai.md`](./debugging-with-ai.md) | AI-assisted debugging, which is a different skill from AI-assisted building. |

Start with `plan-implement-verify.md`. Everything else builds on it.
