# Patterns

This section documents two things: what works, and what doesn't. Both matter equally.

## Why anti-patterns deserve documentation

Most best-practices guides tell you what to do. They're aspirational. "Always write specs first." "Keep context minimal." "Review before committing." Great advice. Hard to follow when you're in the middle of a session, deadline looming, and the AI just wrote something that looks almost right.

Anti-patterns are more useful in those moments because they're descriptive. They tell you what you're *already doing*. You recognize them in real time — "oh, I'm doing the vague brief thing again" — and that recognition is the intervention. You can't course-correct on advice you've never seen violated.

The patterns documented here come from real workflows. Not idealized ones. The anti-patterns in particular come from the kind of mistakes that produce working-looking code that causes production incidents six weeks later.

## What's in here

### [Anti-patterns](./anti-patterns.md)

Fifteen common mistakes developers make with AI coding tools. Each one is documented with:

- What it looks like in practice
- Why developers fall into it (usually there's a reason that makes sense in the moment)
- Why it causes problems downstream
- The better approach
- A concrete before/after example

These aren't edge cases. They're the things that happen in almost every session if you're not paying attention.

### [Good practices](./good-practices.md)

Ten practices that consistently produce better outcomes. The flip side of the anti-patterns — documented not as rules but as techniques that work and why.

## How to use these

Don't try to memorize all of them before your next session. That's not how this works.

Skim the anti-patterns list once. Identify the two or three that made you wince — the ones where you thought "I definitely do that." Focus on those. One at a time.

The good practices are worth reading before you start a new project or a new complex feature. They're structured around workflow moments: what to do before you start coding, during implementation, and at the end of a session.

## A note on prescriptiveness

None of this is dogma. Experienced practitioners break these patterns deliberately and successfully all the time. The point isn't to follow rules — it's to understand the tradeoffs well enough to break them intentionally.

If you're reading "anti-pattern #3: trust but don't verify" and thinking "I shipped three AI-generated endpoints without testing them and they were all fine" — great. You got lucky, or you have excellent judgment about when to skip verification. The anti-pattern is still real; you're just operating at a level where you know when it applies.

The developers who get hurt by these patterns are the ones who don't know they're doing them.
