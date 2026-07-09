# Prompt Patterns & Library

Good prompts are the difference between AI that helps you think and AI that wastes your afternoon.

This section covers two related but distinct things:

1. **Prompt patterns** — reusable structures for recurring situations
2. **A prompt library** — ready-to-use prompts you can copy, fill in, and fire

---

## What is a prompt pattern?

A prompt is something you write once for a specific situation. A prompt pattern is a named, reusable template that solves a class of problems.

Think of it like a design pattern in software: you don't memorize the exact code, you internalize the shape of the solution. When you recognize the situation, you reach for the pattern.

**Example difference:**

- *Prompt:* "Fix the bug in my authentication middleware that's returning 403 for valid JWTs."
- *Pattern:* The **Explain Then Fix** pattern — always make the AI explain what it thinks is wrong before it touches any code. This works for any bug, not just JWT bugs.

Patterns compound. Once you know 10-12 good patterns, you can mix and match them for almost any situation.

---

## Why prompt patterns matter

Most people's AI interactions fail not because the AI is bad, but because the prompt is underspecified. The AI picks a path — often the most average, most generic path — and you spend 20 minutes steering it back.

Patterns solve this by:

- **Pre-loading constraints** before the AI starts generating
- **Separating thinking from doing** so you catch problems early
- **Naming the shape of the work** so the AI understands the mode you're in
- **Preventing common failure modes** that are predictable and avoidable

---

## How to use this section

Start with [`prompt-patterns.md`](./prompt-patterns.md) to understand the patterns. Read the "Common mistakes" section for each pattern — those are the expensive lessons.

When you need something immediately, go to [`prompt-library.md`](./prompt-library.md). Find the section for your task type, copy the prompt, fill in the `[PLACEHOLDERS]`, and go.

---

## A note on placeholders

Every prompt in this section uses `[UPPERCASE_PLACEHOLDERS]` for the parts you fill in. Some placeholders are optional — they're marked with a `?` like `[OPTIONAL_CONTEXT?]`.

The placeholders aren't there to be annoying. They're there to force you to think about what you're actually asking before you ask it. Half the time, filling in a placeholder reveals that you didn't actually know what you wanted.

---

## Files in this section

| File | What's in it |
|------|-------------|
| [`prompt-patterns.md`](./prompt-patterns.md) | 12+ named patterns with templates, examples, mistakes, and variations |
| [`prompt-library.md`](./prompt-library.md) | Copy-paste prompts organized by task type |
