# Contributing to vibe-coding

First: thank you for wanting to add to this. The whole point of this repo is that AI-assisted development is a moving target — tools change, workflows evolve, and what works in one context doesn't always work in another. Fresh perspectives and hard-won experience from people working in different stacks and setups are what keep it useful.

That said, there's a quality bar. This isn't a link dump or a tutorial aggregator. Every addition should reflect real experience, be honest about limitations, and be useful to a working developer on a regular workday. Here's how to contribute effectively.

---

## Before You Open a PR

**Open an issue first** for anything substantial — a new tool guide, a new workflow doc, a significant restructure of an existing section. This isn't bureaucracy; it's how we avoid situations where you write 400 lines and then we have to have an awkward conversation about whether it belongs here.

For smaller things — fixing a factual error, improving a code example, adding a prompt variant, fixing a typo — just open the PR directly.

If you're not sure whether something belongs, open an issue and ask. The bar is: would a developer who already knows how to code find this useful when working with AI tools? If yes, it probably belongs somewhere.

---

## What We're Looking For

### Tool Guides (`tools/`)

A tool guide covers one specific AI coding tool (Cursor, Claude Code, Copilot, Gemini CLI, Windsurf, etc.) and explains how to use it well — not how to install it.

Good tool guide additions:
- Specific settings or configuration that meaningfully changes quality of output
- The rules/context system for that tool (`.cursor/rules/`, `AGENTS.md`, system prompts, etc.) with real examples
- Honest notes on what the tool is bad at, not just good at
- Workflow-specific tips: "when doing X type of task, do Y differently with this tool"

What doesn't belong:
- Marketing copy or feature lists you could find on the tool's homepage
- "Getting started" tutorials — link to official docs for that
- Comparisons that make one tool look perfect and others look broken

### Workflow Docs (`workflows/`)

A workflow doc walks through a complete, realistic development scenario with AI assistance. Think "I need to add a new API endpoint to an existing codebase" or "I'm debugging a race condition I don't fully understand yet."

Good workflow docs:
- Use a real (or realistic, anonymized) example — not a toy problem
- Show the actual prompts used, not cleaned-up idealized versions
- Include what went wrong and how you course-corrected
- Are specific enough that a developer can adapt them to their own situation

What doesn't belong:
- Abstract descriptions without concrete examples
- Workflows that assume the AI will always do the right thing on the first try

### Prompt Patterns (`prompts/`)

A prompt pattern is a reusable template for a specific type of task, with notes on when it works and when it doesn't.

Each prompt pattern should include:

```markdown
## [Pattern Name]

**Task type:** [what kind of task this is for]
**Works well with:** [tools / models where this performs well]

### Template

[The actual prompt, with `[PLACEHOLDERS]` for the parts you swap out]

### Notes

[2-4 sentences on when this works well and what to watch for]

### When this doesn't work

[Be honest — when does this pattern fail or need adaptation?]

### Example

[A concrete before/after or example usage]
```

### Patterns (`patterns/`)

Higher-level interaction patterns — not tool-specific, not task-specific, but general principles with concrete implementation. Things like "always get a plan before implementation" or "give the AI a failing test to work from."

Each pattern doc should be grounded in at least one concrete example. Abstract principles without examples don't land.

Anti-patterns are just as valuable as positive patterns. "Never do X, and here's why" — with a real failure case — is some of the most useful content in here.

### Context File Templates (`context-files/`)

Templates for the context files that AI tools read: `AGENTS.md`, `.cursor/rules/` files, system prompts, and similar. These should be:

- Ready to use with minimal modification
- Clearly annotated to explain why each section is included
- Specific to a project type (web app, library, CLI tool, data pipeline, etc.)

Don't add generic boilerplate — add templates that reflect actual conventions and decisions a real project would have.

### Examples (`examples/`)

Before/after examples showing a real interaction that went wrong and how it was fixed. Anonymize client details, project names, etc. These are extremely valuable because they're concrete — keep them coming.

---

## Quality Bar

Ask yourself these questions before submitting:

1. **Is this based on real experience?** Not "I think this would work" but "I've done this and here's what happened."
2. **Is it honest about limitations?** If you're only writing the happy path, you're leaving out the useful part.
3. **Is it specific enough to act on?** Abstract advice is everywhere. Concrete guidance with examples is rare.
4. **Does it assume basic developer competence?** We're not explaining what a function is or how to use a terminal.
5. **Would it be useful on a regular workday, not just in theory?** The test is pragmatic.

---

## Writing Style

The repo has a specific voice — personal, practitioner, not corporate. When adding content, try to match it:

- Write in second person ("you'll find", "your project") or first ("I've seen this fail when...")
- Use contractions (don't, isn't, you'll, it's)
- Mix prose and lists — don't convert everything into bullets
- Be honest about failure cases. "This doesn't always work" is a feature, not a weakness
- Vary sentence length. Short punchy sentences. Then a longer one that fills in context and nuance.

Avoid:
- Nested bullet points more than 2 levels deep
- Marketing language: "powerful", "seamless", "game-changing", "cutting-edge"
- Hedging everything into uselessness ("it depends on your situation" is fine once; it's not a substitute for an opinion)
- Emoji in section headers

---

## PR Checklist

Before you submit a PR, go through this:

- [ ] I opened an issue first (if this is a substantial new addition)
- [ ] The content is based on real experience, not speculation
- [ ] I've included honest notes on limitations or failure cases
- [ ] There are concrete examples, not just abstract descriptions
- [ ] The writing style matches the rest of the repo (personal, specific, no marketing language)
- [ ] I haven't introduced broken Markdown (links, code blocks, tables all render correctly)
- [ ] Placeholder files use `.gitkeep`; no accidental large files committed
- [ ] If I'm adding a prompt template, it follows the pattern format in `prompts/`
- [ ] If I'm adding a context file template, it's annotated to explain why each section is there

---

## What Doesn't Belong Here

To save everyone's time, here's what will be declined:

- **Tool advertisements or sponsored content.** Any contribution that reads like marketing copy for a specific tool will be closed.
- **Generic "AI tips" that apply to ChatGPT chats, not coding specifically.** This is a developer workflow resource.
- **Tutorials for beginners learning to code.** The audience already writes code.
- **One-time tips with no explanation of the underlying principle.** A tip without the "why" doesn't age well.
- **Large content dumps without clear organization.** If you have a lot to add, let's discuss structure first.
- **Content that's demonstrably wrong.** (If you catch something in the existing content that's wrong, please do flag it.)

---

## Getting Help

Open an issue and label it `question`. Or start a discussion in the Discussions tab if you want to talk through whether something belongs here before writing it up.

---

## Acknowledgments

Everyone who's contributed a pattern, a workflow example, an honest failure story, or a correction to something that was wrong. The goal is a resource that gets more useful over time, and that only happens when people share what they actually learned.