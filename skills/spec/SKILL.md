---
name: spec
description: Use when the user has a feature idea that isn't written down yet and wants it turned into a short, buildable spec before any code or issues exist. Triggers on "/spec", "write a spec", "write a PRD", "turn this into requirements", "I have an idea for", "plan this feature".
---

# Spec

Turn a rough idea into a **one-page spec someone could build from** — then hand it to `issues` to slice up, and `grill` to ship.

A spec that fits on one page gets read. A twenty-page PRD gets skimmed and misremembered. Write the short one.

## 1. Interrogate the idea

An idea arrives underspecified. Before writing anything, ask the questions whose answers would change what gets built — and **only** those. Three or four, in one message.

Good questions to pull from:

- **Who hits this problem, and how often?** Daily annoyance and yearly edge case get built differently.
- **What do they do today instead?** The workaround tells you what "good enough" means.
- **What's explicitly not in this?** The fastest way to shrink a feature to a shippable size.
- **How do we know it worked?** If there's no observable change, there's nothing to verify.

Skip questions the codebase can answer — go read it instead.

## 2. Ground it in the repo

A spec written without looking at the code invents work that is already done and misses work that is load-bearing.

- Find the files and modules the feature would touch
- Note what already exists that this can reuse
- Note the constraints the current design imposes
- Check whether a related spec or issue already covers part of it

## 3. Write it

Default to `specs/<slug>.md` in the repo, or wherever the repo already keeps planning docs. Keep it under a page.

```markdown
# <Feature name>

**Problem.** Who is stuck, on what, and what it costs them. Two or three sentences.

**Outcome.** What becomes true when this ships. One sentence, observable.

## Scope

In:
- the smallest set of changes that delivers the outcome

Out:
- what this deliberately does not do, and why
- the obvious next thing someone will ask for

## How it works

The shape of the solution — flow, states, and the decisions already made.
Name real files and modules. Enough for someone else to start, not a line-by-line plan.

## Acceptance criteria

- [ ] Observable, checkable statements
- [ ] Each one testable by someone who did not write the code
- [ ] Cover the error and empty states, not just the happy path

## Open questions

- Anything still genuinely undecided, with who decides it

## Risks

- What could make this harder than it looks
```

## 4. Confirm

Show the spec and ask for a verdict before moving on. Two things to flag explicitly:

- **Assumptions you made** where the answer was unclear
- **Anything you cut** from the original idea to keep the scope shippable

Then offer the handoff: *"Want me to break this into issues?"* — that's the `issues` skill.

## Rules

- **Never invent requirements.** Unknown stays in Open questions; it does not become a silent decision.
- **Out of scope is mandatory.** A spec with no boundary is a wish.
- **Acceptance criteria are observable** — "feels faster" is not a criterion, "p95 under 200ms" is.
- **Match the repo's reality.** Real file names, real module names, the stack that's actually there.
- **One page.** If it doesn't fit, the scope is too big — split it and say so.
