# Examples

Documentation tells you what to do. Examples show you what it looks like when someone actually does it.

The walkthroughs in this directory are realistic. Not idealized. They include the moments where AI was wrong, where the developer pushed back, where a session had to restart. If the examples showed only the happy path, they'd be useless for the situations that actually cause problems.

## What's here

### [Feature Development](./feature-development.md)

A complete walkthrough of adding a rate limiter to a REST API. This covers the full lifecycle: deciding what the feature actually means, writing the project context, planning prompts, breaking the work into tasks, implementation with real prompt/response/review cycles, and the commit process.

This is the reference example for how a good session is structured. Specific enough to be useful. General enough that the pattern applies to any non-trivial feature.

### [Debugging Session](./debugging-session.md)

A realistic debugging session tracking down a race condition in an async Node.js application. Same format — real prompts, plausible responses, commentary on what was decided and why.

Debugging is where vibe coding is easiest to do badly. The pressure to find an answer fast leads to the worst prompting patterns: throwing the error message at the AI, accepting the first answer, not understanding the fix. This walkthrough shows what good looks like.

## How to read these

The commentary is as important as the prompts. Throughout each example, the reasoning behind choices is explained inline: why a prompt was phrased that way, what was checked before moving on, why a restart was necessary.

Don't copy the prompts wholesale. The specific wording matters less than understanding what made each prompt effective — and the commentary is where that explanation lives.

## Why these specific examples

Rate limiting and race condition debugging were chosen deliberately:

**Rate limiting** involves enough genuine complexity — storage strategy, distributed systems concerns, library selection, middleware integration — that the planning decisions matter. It's also a feature that has real security and production reliability implications, which makes the "trust but don't verify" failure mode concrete and high-stakes.

**Race conditions** are hard to debug with AI because the AI can only see the code, not the runtime behavior. It requires iterative hypothesis testing and the ability to push back when the AI's first theory is wrong. It's the kind of debugging problem where the bad approach (paste the error, accept the first fix) produces code that looks fixed but isn't.

## What these don't cover

Single-file implementations, language-specific idioms, framework-specific patterns. Those belong in the tools guides or in workflow examples specific to the tool. What these cover is the process — how to structure the thinking, how to collaborate with AI across a multi-step problem.

The process transfers to any stack.