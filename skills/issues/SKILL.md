---
name: issues
description: Use when a spec, plan, or feature description needs to become real GitHub issues. Slices work into independently shippable vertical slices and opens them with gh. Triggers on "/issues", "break this into issues", "create issues from this spec", "split this up", "open issues for this".
---

# Issues

Take a spec, a plan, or a paragraph of intent, and turn it into **GitHub issues someone could pick up cold.**

The unit is a **vertical slice**: a thin cut through every layer that leaves the product working and a little better. Not "add the database column," not "build the UI" — those strand each other. One slice, end to end, demoable on its own.

## Before you start

- `git rev-parse --show-toplevel` — needs a git repo
- `gh auth status` — if it fails, say so and stop

## 1. Read the source

Work from what exists, in this order:

1. A spec file the user names, or the most recent file in `specs/`
2. The plan or description in the conversation
3. If neither exists, say so — and offer the `spec` skill first. Do not invent a spec silently.

## 2. Learn the repo's conventions

Issues that ignore local convention create cleanup work:

```bash
gh label list --limit 100
ls .github/ISSUE_TEMPLATE/ 2>/dev/null
gh issue list --state all --limit 10 --json number,title,labels
```

Use the labels that **already exist**. Don't invent a taxonomy; if nothing fits, leave it unlabelled and mention it.

## 3. Slice it

Each slice must be:

- **Independently shippable** — merging it alone leaves `main` working
- **Demoable** — there's something you can point at and say "this now works"
- **Half a day to two days.** Bigger means split it; much smaller means fold it into its neighbour.

Order them so the first slice is the thinnest end-to-end path — the tracer bullet — and later slices thicken it.

When a slice genuinely depends on another, say so in the body rather than merging them into one big issue.

## 4. Draft, then confirm

Show the full set as a list **before creating anything**:

```
4 issues from specs/token-refresh.md

  1.  Retry 401s once with a refreshed token          [bug]
  2.  Surface refresh failures in the session banner  [feature]
  3.  Back off on repeated refresh failures           [feature]
  4.  Cover the refresh path in the auth test suite   [chore]

? Create these? (y / edit n / cancel)
```

**Wait for approval.** Never open issues straight from a draft.

## 5. Write the bodies

Each issue, in this shape:

```markdown
## Context
Why this exists, in two sentences. Link the spec.

## What to do
The change, concretely. Name the files you expect to touch.

## Acceptance criteria
- [ ] Observable and checkable
- [ ] Includes the error and empty states

## Out of scope
What belongs to a sibling issue, so nobody gold-plates this one.
```

A title is a sentence about a change, not a noun. "Retry 401s once with a refreshed token" — not "Token handling."

## 6. Create them

```bash
gh issue create --title "<title>" --body-file <tmp> --label "<existing-label>"
```

Create them in dependency order so the numbers read sensibly. Then report what was opened:

```
✔ opened #204 #205 #206 #207

? Start working on them? (that's /grill)
```

## Rules

- **Never create issues without explicit approval** of the full list.
- **Never invent labels or milestones.** Use what the repo has.
- **No horizontal slices.** "Add the schema" is not an issue; it's half of one.
- **One issue, one outcome.** If the title needs "and", it's two issues.
- **Don't assign or close anything** unless asked.
