# Prompt Library

Copy-paste ready prompts organized by task type. Fill in the `[PLACEHOLDERS]`, fire, and go.

Placeholders marked with `?` are optional — include them if you have the information, skip them if you don't.

---

## Table of Contents

1. [Starting a New Project](#starting-a-new-project)
2. [Adding Features](#adding-features)
3. [Debugging](#debugging)
4. [Code Review](#code-review)
5. [Refactoring](#refactoring)
6. [Documentation](#documentation)
7. [Testing](#testing)
8. [Git and PRs](#git-and-prs)

---

## Starting a New Project

### Initial project scaffold

```
Create the initial scaffold for a [PROJECT_TYPE] project.

Tech stack:
- Language: [LANGUAGE_AND_VERSION]
- Framework: [FRAMEWORK_AND_VERSION]
- Database: [DATABASE?]
- Testing: [TEST_FRAMEWORK?]
- Other: [OTHER_KEY_TOOLS?]

Output:
1. The directory structure (tree format)
2. The key files with their initial contents — focus on config, entry points, and the skeleton
3. A brief explanation of why each top-level directory exists

Constraints:
- [CONSTRAINT_1 — e.g., "No Docker — this runs directly on the host"]
- [CONSTRAINT_2?]

Skip boilerplate I can generate myself (node_modules, lock files, etc.).
Focus on the skeleton I need to make decisions about.
```

---

### Architecture decision: choose between approaches

```
I'm building [WHAT_YOU'RE_BUILDING] and need to decide between these approaches:

Option A: [FIRST_APPROACH]
Option B: [SECOND_APPROACH]
Option C: [THIRD_APPROACH?]

Context:
- Scale: [EXPECTED_SCALE — e.g., "100 users at launch, maybe 10k in a year"]
- Team: [TEAM_SIZE_AND_EXPERIENCE — e.g., "solo, intermediate TypeScript"]
- Constraints: [HARD_CONSTRAINTS — e.g., "must deploy to Vercel, budget under $50/month"]
- Timeline: [HOW_LONG_TO_BUILD]

For each option:
- Pros for my specific situation (not generic)
- Cons for my specific situation
- What kind of team/project this option is actually a good fit for

Then give me your recommendation with reasoning. If you'd need more information
to recommend, tell me what.
```

---

### File structure for a new feature

```
I'm adding a [FEATURE_NAME] feature to my [PROJECT_TYPE] project.

Current project structure:
[PASTE_RELEVANT_PARTS_OF_TREE]

Tech stack: [KEY_TECHNOLOGIES]

The feature needs to:
[BULLET_LIST_OF_WHAT_IT_DOES]

Propose the file structure for this feature:
- Which new files to create and what each one is responsible for
- Which existing files to modify and why
- How this feature's code should be organized within the project

Explain the reasoning behind any non-obvious placement decisions.
Don't generate file contents yet — I want to review the structure first.
```

---

### Technology evaluation

```
I need to choose a [LIBRARY/TOOL_TYPE] for my [PROJECT_TYPE] project.

What I need it to do:
[REQUIREMENTS_LIST]

Nice to have:
[NICE_TO_HAVES?]

Hard requirements:
- [HARD_REQUIREMENT_1 — e.g., "must be actively maintained", "must be MIT licensed"]
- [HARD_REQUIREMENT_2?]

My context:
- Language/runtime: [LANGUAGE_AND_VERSION]
- Existing dependencies: [RELEVANT_EXISTING_DEPS?]
- Team familiarity: [WHAT_THE_TEAM_ALREADY_KNOWS?]

Evaluate 3-4 options. For each:
- Does it meet my requirements?
- Does it meet my hard requirements?
- What's the trade-off I'm making by choosing it?
- Who is it actually a good fit for?

Give a recommendation at the end.
```

---

### Environment and tooling setup

```
Set up [TOOL_OR_ENVIRONMENT] for a [PROJECT_TYPE] project.

My environment:
- OS: [OS_AND_VERSION]
- Existing tools: [WHAT_YOU_ALREADY_HAVE_INSTALLED?]

What I need at the end:
[WHAT_DONE_LOOKS_LIKE — e.g., "I can run npm test and it runs my Jest tests"]

Provide step-by-step instructions. For any step that commonly fails or has
platform-specific behavior, say so. Include verification commands so I can
check each step worked before continuing.

Don't add anything beyond what's needed to achieve the stated goal.
```

---

## Adding Features

### Implement a new function or module

```
Implement [FUNCTION_OR_MODULE_NAME].

What it does:
[DESCRIPTION_OF_BEHAVIOR]

Interface:
[FUNCTION_SIGNATURE_OR_MODULE_API]

Edge cases to handle:
- [EDGE_CASE_1]
- [EDGE_CASE_2?]

Error conditions:
- [ERROR_CONDITION_1 — what to do when X happens]
- [ERROR_CONDITION_2?]

Constraints:
- [CONSTRAINT_1]
- [CONSTRAINT_2?]

Context:
[RELEVANT_EXISTING_CODE_OR_PATTERNS]

After the implementation, add a brief comment explaining any non-obvious choices.
```

---

### Implement an API endpoint

```
Implement a [HTTP_METHOD] endpoint at [PATH].

What it does:
[DESCRIPTION]

Request:
- Auth required: [YES/NO — and what type if yes]
- Body/params: [DESCRIBE_INPUTS]

Response:
- Success: [STATUS_CODE and shape of response body]
- Errors: [LIST_ERROR_CASES_AND_STATUS_CODES]

Validation:
[WHAT_TO_VALIDATE_AND_RULES]

Business logic:
[WHAT_HAPPENS — database operations, side effects, etc.]

Framework: [FRAMEWORK — e.g., Express, FastAPI, Next.js Route Handler]
Auth middleware: [HOW_AUTH_WORKS_IN_THIS_PROJECT?]
Database access: [HOW_DB_IS_ACCESSED — e.g., "Prisma client imported from lib/db.ts"]

Follow the patterns in the existing code — don't introduce new patterns.
```

---

### Add a React component

```
Create a React component: [COMPONENT_NAME]

Purpose: [WHAT_IT_DOES_AND_WHERE_IT'S_USED]

Props:
[LIST_PROPS_WITH_TYPES_AND_DEFAULTS]

Behavior:
- [BEHAVIOR_1]
- [BEHAVIOR_2]
- [EDGE_CASE_BEHAVIOR?]

Styling: [STYLING_APPROACH — e.g., Tailwind, CSS Modules, styled-components]
State management: [LOCAL_STATE_ONLY / USE_ZUSTAND / USE_REACT_QUERY / ETC]

Design constraints:
- [VISUAL_CONSTRAINT_1?]
- [ACCESSIBILITY_REQUIREMENT?]

Export as a named export, not default. Put types in the same file unless I say otherwise.

Example usage:
[OPTIONAL_USAGE_EXAMPLE?]
```

---

### Add a CLI command

```
Add a new CLI command to [CLI_TOOL_NAME].

Command: [COMMAND_NAME]
Syntax: [FULL_SYNTAX — e.g., "tool deploy --env [staging|production] [--dry-run]"]

What it does:
[DESCRIPTION]

Flags:
- [FLAG_1]: [TYPE] — [DESCRIPTION] — default: [DEFAULT?]
- [FLAG_2?]: ...

Validation: [WHAT_TO_VALIDATE_AND_HOW_TO_ERROR]

Output:
- On success: [WHAT_TO_PRINT]
- On failure: [WHAT_TO_PRINT_AND_EXIT_CODE]

CLI framework: [FRAMEWORK — e.g., commander, click, cobra]
Follow the pattern in [EXISTING_SIMILAR_COMMAND?] for consistency.
```

---

### Integrate a third-party service

```
Integrate [SERVICE_NAME] into our [PROJECT_TYPE].

What we need from the integration:
[LIST_WHAT_YOU_NEED_IT_TO_DO]

We already have:
- API keys/credentials: [WHERE_THEY'LL_COME_FROM — e.g., "environment variables"]
- [EXISTING_SETUP?]

Create:
1. A service/client module that wraps [SERVICE_NAME]'s SDK — don't scatter SDK calls
   around the codebase
2. The specific methods we need for this integration
3. Error handling — translate [SERVICE_NAME] errors into our error types

Do not create any UI or route handlers yet — just the service layer.

Constraints:
- [CONSTRAINT_1 — e.g., "don't add new packages without asking"]
- [CONSTRAINT_2?]
```

---

## Debugging

### Runtime error (with stack trace)

```
I'm getting an error and need help understanding it.

Error:
[PASTE_FULL_ERROR_AND_STACK_TRACE]

Code where the error occurs:
[PASTE_RELEVANT_CODE]

What I was doing when it happened:
[WHAT_TRIGGERED_IT]

What I've already tried:
[WHAT_YOU_TRIED?]

Before suggesting a fix: explain what you think is happening and why.
I want to understand the root cause, not just apply a patch.
```

---

### Logic bug (no error, wrong output)

```
My code runs without errors but produces wrong output.

Expected behavior:
[WHAT_SHOULD_HAPPEN]

Actual behavior:
[WHAT_ACTUALLY_HAPPENS]

Relevant code:
[PASTE_THE_FUNCTION_OR_MODULE]

Input that triggers the bug:
[SPECIFIC_INPUT — e.g., "When I pass an empty array" or "When the user has no email"]

What I think might be happening:
[YOUR_HYPOTHESIS? — or "I have no idea"]

Before fixing: explain what you think the bug is and where in the code it originates.
If you're not certain, say so and tell me what you'd need to verify.
```

---

### Performance issue

```
I have a performance problem.

What's slow:
[DESCRIBE_THE_OPERATION]

How slow:
[CURRENT_PERFORMANCE — e.g., "8 seconds for a list of 500 items"]

What acceptable looks like:
[TARGET — e.g., "under 500ms", "doesn't block the UI"]

Code:
[PASTE_THE_SLOW_CODE]

What I've already profiled/measured:
[PROFILING_DATA? — or "I haven't profiled yet"]

First, help me understand where the time is going — don't optimize blindly.
Then suggest the highest-impact changes. Prefer changes that don't require a
fundamental rewrite unless the rewrite is clearly necessary.
```

---

### Intermittent / flaky bug

```
I have a bug that doesn't happen consistently.

What happens:
[WHAT_GOES_WRONG]

How often:
[FREQUENCY — e.g., "about 1 in 5 times", "only under load", "only in production"]

Environment where it happens:
[WHERE — e.g., "only in CI", "only when multiple users hit it at once"]

Relevant code:
[PASTE_THE_CODE — focus on async operations, shared state, timers]

What makes me think it's flaky:
[EVIDENCE]

Walk me through the possible causes of intermittent bugs in this type of code.
For each cause, tell me how I'd verify if it's the culprit.
```

---

### Debugging a failing test

```
This test is failing and I don't understand why.

Test:
[PASTE_THE_TEST]

Failure output:
[PASTE_THE_FAILURE_MESSAGE_AND_ANY_DIFF]

Implementation being tested:
[PASTE_THE_IMPLEMENTATION]

Setup/fixtures:
[PASTE_RELEVANT_TEST_SETUP?]

Is this a new test or was it passing before?
[NEW_TEST / WAS_PASSING — if it was passing, what changed?]

Before fixing anything: explain what the test is asserting, what the implementation
actually does, and where the mismatch is.
```

---

## Code Review

### Review for correctness

```
Review this [LANGUAGE] code for correctness.

I'm specifically worried about:
- [CONCERN_1 — e.g., "race conditions in the async code"]
- [CONCERN_2 — e.g., "the error handling around the database calls"]
- [CONCERN_3?]

For each issue you find:
- Quote the specific code
- Explain the problem clearly
- Rate severity: critical / high / medium / low
- Suggest how to fix it (brief — I'll ask for details)

Only flag real issues. Skip style comments and minor nitpicks.

[CODE_TO_REVIEW]
```

---

### Review for security

```
Review this [LANGUAGE] code for security issues.

Context:
- This code handles: [WHAT_IT_DOES — e.g., "user authentication", "file uploads"]
- It runs in: [ENVIRONMENT — e.g., "a web server accessible from the internet"]
- It processes data from: [DATA_SOURCES — e.g., "user input", "external API"]

For each security finding:
- Quote the vulnerable code
- Name the vulnerability class (e.g., SQL injection, SSRF, path traversal)
- Describe a concrete attack scenario — how would an attacker exploit this?
- Rate severity: critical / high / medium / low
- Suggest a fix

Only flag things with a realistic attack path. No hypotheticals.

[CODE_TO_REVIEW]
```

---

### Review AI-generated code before shipping

```
I had AI generate the following [LANGUAGE] code. Review it before I ship it.

What it's supposed to do:
[INTENDED_BEHAVIOR]

Review it for:
1. Correctness — does it actually do what it's supposed to?
2. Edge cases — what inputs or conditions could make it fail?
3. Error handling — are all failure modes handled? Any silent failures?
4. AI-specific mistakes — hallucinated API methods, wrong library versions,
   patterns that look right but aren't

For each finding, quote the code, explain the problem, and rate it:
critical / should fix / minor.

[AI_GENERATED_CODE]
```

---

### Quick sanity check

```
Quick sanity check on this [LANGUAGE] code.

It's supposed to [ONE_SENTENCE_DESCRIPTION].

Tell me:
1. Does it actually do that?
2. Anything obviously wrong or suspicious?
3. What would you want to verify before running this in production?

[CODE]
```

---

## Refactoring

### Improve readability without changing behavior

```
Refactor this [LANGUAGE] code to improve readability. Do not change behavior.

Current problems:
- [READABILITY_ISSUE_1 — e.g., "too long, hard to follow the logic"]
- [READABILITY_ISSUE_2?]

Constraints:
- Keep the same public interface — callers should not need to change
- Same error handling behavior
- No new dependencies

Show me the refactored version. For any structural change you make (extract function,
rename, etc.), add a one-line comment explaining what you changed and why.
I want to understand the diff, not just get a new version.

[ORIGINAL_CODE]
```

---

### Extract a reusable abstraction

```
I have this code in multiple places:

[REPEATED_CODE_OR_DESCRIPTION_OF_PATTERN]

I want to extract it into a reusable [function/class/hook/module].

Requirements:
- The abstraction should handle: [WHAT_IT_NEEDS_TO_DO]
- It should be flexible enough for: [VARIATIONS_THAT_EXIST?]
- It should not be so generic that: [WHERE_TO_STOP]

Context:
- Language: [LANGUAGE]
- Where this will live: [FILE_OR_MODULE_LOCATION?]
- Existing utilities it can use: [RELEVANT_HELPERS?]

First, propose the interface (not the implementation). I'll confirm the interface,
then you can implement.
```

---

### Reduce complexity

```
This [LANGUAGE] function is too complex. Help me simplify it.

What it's supposed to do:
[DESCRIPTION — one clear sentence]

Current problems:
- [COMPLEXITY_PROBLEM_1 — e.g., "deep nesting makes it hard to follow"]
- [COMPLEXITY_PROBLEM_2?]

Constraints:
- Same external behavior
- Prefer early returns over else branches
- [ADDITIONAL_CONSTRAINT?]

Refactor it. You can split into multiple functions if needed. Aim for a version
a new engineer could understand in 2 minutes.

[ORIGINAL_CODE]
```

---

### Migrate from one pattern to another

```
I want to migrate this code from [OLD_PATTERN] to [NEW_PATTERN].

Example of the old pattern:
[EXAMPLE_OF_OLD_PATTERN]

Example of the new pattern:
[EXAMPLE_OF_NEW_PATTERN — or describe it]

The code to migrate:
[CODE_TO_MIGRATE]

Requirements:
- Behavior must be identical for: [CRITICAL_BEHAVIORS]
- Acceptable changes: [WHAT_CAN_CHANGE]

Before implementing, tell me if any parts of the old code don't map cleanly
to the new pattern, and what you'd do about them.
```

---

## Documentation

### Write a README

```
Write a README for [PROJECT_NAME].

What it is:
[ONE_SENTENCE_DESCRIPTION]

Who it's for:
[TARGET_AUDIENCE]

What they need to know:
1. What it does (and what it doesn't)
2. How to install / get started
3. Basic usage with a concrete example
4. [ADDITIONAL_SECTION?]

Tech stack (for the setup section):
[KEY_TECHNOLOGIES_AND_VERSIONS]

Tone: [TONE — e.g., "concise and technical", "friendly and approachable"]

Do not:
- Write a wall of text in the description
- Add "Contributing" or "License" sections unless I ask
- Use marketingspeak ("powerful", "seamless", "robust")

Length: enough to get someone productive, not exhaustive.
```

---

### Write function/module documentation

```
Write documentation for the following [LANGUAGE] [function/class/module].

What to document:
- What it does
- Parameters (type, meaning, constraints, defaults)
- Return value (type, meaning, possible values)
- Errors/exceptions it can throw
- A usage example

Use [DOCSTRING_FORMAT — e.g., JSDoc, Python docstrings, Rust doc comments].

Keep it factual — describe what the code does, not what the developer was thinking.
If a parameter name is self-explanatory, don't write a filler explanation.

[CODE_TO_DOCUMENT]
```

---

### Write inline comments

```
Add inline comments to this [LANGUAGE] code.

Rules:
- Only comment things that aren't obvious from the code itself
- Comment WHY, not WHAT — the code already says what
- Don't narrate ("// increment counter" above i++ is useless)
- Flag anything suspicious with "// NOTE:" or "// FIXME:"

[CODE_TO_COMMENT]
```

---

### Write a technical decision record (ADR)

```
Write an Architecture Decision Record (ADR) for this decision:

Decision: [WHAT_WAS_DECIDED]

Context (why this decision was needed):
[WHAT_SITUATION_FORCED_THIS_DECISION]

Options considered:
- [OPTION_1]: [BRIEF_DESCRIPTION]
- [OPTION_2]: [BRIEF_DESCRIPTION]
- [OPTION_3?]: [BRIEF_DESCRIPTION]

Why we chose [CHOSEN_OPTION]:
[REASONING]

Trade-offs accepted:
[WHAT_YOU'RE_GIVING_UP — be honest]

Format: Standard ADR (Title, Status, Context, Decision, Consequences).
Keep it to one page. Past tense for context, present tense for the decision.
```

---

### Write changelog entries

```
Write changelog entries for these changes:

Changes made:
[LIST_OF_CHANGES — rough bullet points, commit messages, whatever you have]

Audience: [DEVELOPERS_USING_THE_LIBRARY / END_USERS / INTERNAL_TEAM]

Format: [KEEPACHANGELOG / FREE_FORM / GITHUB_RELEASE_NOTES]

Rules:
- Group by type: Added, Changed, Fixed, Deprecated, Removed, Security
- Write from the user's perspective — what changed for them, not what I changed in code
- Be specific about breaking changes — call them out clearly
- Version: [VERSION_NUMBER?]
```

---

## Testing

### Generate unit tests

```
Write unit tests for this [LANGUAGE] [function/class/module].

Test framework: [FRAMEWORK — e.g., Jest, pytest, Go testing, RSpec]

Test cases to cover:
- Happy path: [DESCRIBE_NORMAL_INPUTS_AND_EXPECTED_OUTPUT]
- Edge cases:
  - [EDGE_CASE_1]
  - [EDGE_CASE_2]
- Error conditions:
  - [ERROR_CONDITION_1 — what input/state causes it, what should happen]
  - [ERROR_CONDITION_2?]

Don't test implementation details — test behavior. If you're mocking, only mock I/O
(database, network, filesystem), not internal functions.

[CODE_TO_TEST]
```

---

### Generate integration tests

```
Write integration tests for [WHAT_TO_TEST].

What to test:
[DESCRIPTION — e.g., "the POST /users endpoint from HTTP request to database write"]

Test framework: [FRAMEWORK]
Test database: [HOW_THE_TEST_DB_IS_SET_UP — e.g., "SQLite in-memory"]

Scenarios:
- [SCENARIO_1 — e.g., "Valid user creation with all required fields"]
- [SCENARIO_2 — e.g., "Missing required field returns 422"]
- [SCENARIO_3 — e.g., "Duplicate email returns 409"]

Setup/teardown: [HOW_STATE_IS_MANAGED — e.g., "transactions rolled back after each test"]

[RELEVANT_CODE_OR_API_SPEC]
```

---

### Write a test for a bug fix

```
I just fixed a bug. Write a test that:
1. Would fail without my fix (proves the bug existed)
2. Passes with my fix (proves it's fixed)

The bug:
[DESCRIBE_THE_BUG — what was happening, what should happen]

My fix:
[DESCRIBE_OR_PASTE_THE_FIX]

Test framework: [FRAMEWORK]

The test should:
- Be self-contained (clear setup, action, assertion)
- Have a name that describes the bug being prevented, not just "test for fix"
- Serve as a regression test — it should catch a reintroduction of this bug
```

---

### Improve existing tests

```
These tests are [passing but low quality / hard to maintain / missing coverage].
Improve them.

Problems I see:
- [PROBLEM_1 — e.g., "they test implementation details and break when I refactor"]
- [PROBLEM_2 — e.g., "the test names don't describe what's being tested"]
- [PROBLEM_3?]

Constraints:
- Keep the test framework the same
- Don't add test utilities that aren't already in the project
- Each test should have exactly one reason to fail

For each change you make, explain why the original approach was a problem.

[EXISTING_TESTS]
```

---

### Generate test fixtures

```
Generate test fixtures for [WHAT_YOU'RE_TESTING].

Data model:
[SCHEMA_OR_TYPE_DEFINITION]

Fixtures needed:
- [FIXTURE_1 — e.g., "a standard valid user"]
- [FIXTURE_2 — e.g., "a user with no email (for testing optional fields)"]
- [FIXTURE_3 — e.g., "an admin user"]
- [FIXTURE_4?]

Format: [JSON / TypeScript objects / Python dicts / SQL INSERT statements]

Use realistic-looking data (not "foo", "bar", "test@test.com"). Use names from
different cultures. Make sure edge case fixtures actually exercise the edge case.
```

---

## Git and PRs

### Write a commit message

```
Write a commit message for these changes.

Changes made:
[DESCRIBE_OR_PASTE_THE_DIFF — rough description is fine]

Convention: [CONVENTIONAL_COMMITS / YOUR_TEAM_FORMAT / FREE_FORM]

Rules:
- Imperative mood in the subject ("Add X", "Fix Y", not "Added X")
- Subject line: max 72 characters
- If the change needs explanation, add a body paragraph
- Don't mention file names unless architecturally significant
- Focus on why, not what — the diff shows what

Breaking changes: [YES / NO]
Related issue/ticket: [ISSUE_NUMBER?]
```

---

### Write a PR description

```
Write a PR description for this change.

What this PR does:
[DESCRIBE_THE_CHANGE]

Why this change is being made:
[MOTIVATION — bug fix, new feature, refactor, etc.]

How it works (if non-obvious):
[BRIEF_EXPLANATION?]

Testing done:
[HOW_IT_WAS_TESTED]

Breaking changes: [YES / NO — if yes, what breaks and how to migrate]
Related issues: [ISSUE_NUMBERS?]

Format with these sections:
## What
## Why
## How (only if non-obvious)
## Testing
## Breaking changes (only if applicable)

Keep it concise — reviewers are busy.
```

---

### Generate release notes

```
Write release notes for version [VERSION_NUMBER].

Changes in this release:
[LIST_OF_CHANGES — can be commit messages, a list, etc.]

Audience: [END_USERS / DEVELOPERS / BOTH]
Tone: [FORMAL / CASUAL]

Include:
- A one-paragraph summary of the most important changes
- Breaking changes section (if any) — clearly marked, with migration instructions
- Grouped list of changes by type

Do not include:
- Internal refactors that don't affect users
- Typo fixes
- Dependency updates (unless they affect users)

Highlight: [MOST_IMPORTANT_FEATURE_OR_FIX?]
```

---

### Write a `.gitignore`

```
Generate a .gitignore for a [PROJECT_TYPE] project.

Tech stack:
- Language: [LANGUAGE]
- Framework: [FRAMEWORK?]
- Build tool: [BUILD_TOOL?]
- IDEs/editors the team uses: [EDITORS?]
- OS: [OS — or "mixed team"]

Additional patterns to ignore:
- [EXTRA_PATTERN_1 — e.g., "our local .env.local files"]
- [EXTRA_PATTERN_2?]

Don't add:
- Patterns for tools we don't use
- OS patterns for operating systems we're not on

Group entries with brief comments explaining each group.
```

---

### Review a diff before committing

```
I'm about to commit this diff. Review it before I do.

Check for:
1. Anything that shouldn't be committed (debug statements, forgotten TODOs,
   commented-out code, hardcoded credentials, test-only changes accidentally included)
2. Anything that looks unintentional or surprising
3. Whether the diff matches what I said I was trying to do

What I intended to change:
[DESCRIPTION_OF_WHAT_YOU_MEANT_TO_CHANGE]

[PASTE_GIT_DIFF]

Keep it brief — I just want a quick sanity check, not a full code review.
```