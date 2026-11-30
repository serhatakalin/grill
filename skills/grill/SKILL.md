---
name: grill
description: Use when the user wants to start development from their open GitHub issues - runs a pick-one, ship-one loop that reads issues, gathers context, confirms a plan, implements, builds, and pushes. Triggers on "/grill", "start grilling", "pick up issues", "what should I work on", "work through the backlog".
---

# Grill

Turn the repo's open GitHub issues into a development loop: **list → pick → context → plan → implement → build → ship → next**.

One issue at a time. The user chooses what to work on and approves the plan. You do the rest.

This is the last of three lanes. If the work isn't written down yet, it starts upstream:
`spec` (idea → spec) → `issues` (spec → GitHub issues) → **`grill`** (issues → shipped).

## Before you start

Run these once per session:

- `git rev-parse --show-toplevel` — find the repo root. If it fails, tell the user grill needs a git repo and stop.
- `gh auth status` — if it fails, tell the user to run `gh auth login` and stop. Do not try to work around it.

## 1. List the issues

```bash
gh issue list --state open --limit 50 --json number,title,labels,assignees,url
```

Sort them:

1. Priority labels first — `P0`, `critical`, `urgent`, `high`, `bug`, in that order
2. Then oldest issue number first
3. Drop issues assigned to someone else, unless the user asked to include them

If the user is working inside a subdirectory (a package, a module), also prefer issues whose labels, title, or milestone match that folder name — mention that you filtered.

Render the list as a table. Keep titles on one line; truncate past ~60 characters with `…`.

```
✔ owner/repo · 4 open issues · branch main

  1.  #204  Dark mode flashes white on first paint        [bug]
  2.  #182  Token refresh fails on 401 retry              [P0]
  3.  #171  Add --json flag to export command             [feature]
  4.  #160  Flaky test in upload queue suite              [chore]

? Which issue do you want to work on?  (number, or "next" for the top one)
```

**Stop here and wait.** Never auto-start an issue, even when only one is open.

### When the backlog is empty

Don't stop at "no open issues" — that's an upstream problem, so route to the lane that fixes it:

```
○ owner/repo · no open issues

  Nothing to grill. Where do you want to start?

  1.  /spec     you have an idea, not a spec yet
  2.  /issues   you have a spec, but no issues
  3.  —         look at recently closed issues instead

? Which one?
```

If those skills aren't installed, say so plainly and offer to work from a description in the conversation instead.

## 2. Read the issue

```bash
gh issue view <number> --comments
```

Read the body *and* the comments — the real acceptance criteria are often in a comment, not the description.

Check whether someone already started:

```bash
gh pr list --state open --search "<number>"
```

If a PR already references the issue, surface it and ask whether to continue that branch or start fresh.

## 3. Gather context

Before writing any code:

- Open every file the issue names
- Search the codebase for the symbols, routes, strings, and error messages it mentions
- Read the surrounding code well enough to match its conventions
- Find the existing tests that cover the area

Report what you found in a couple of lines — which files are in the blast radius — so the user can correct you early.

## 4. Confirm the plan

Outline the approach in **2–5 bullets**: what changes, where, and how you will verify it.

**Stop and wait for approval.** If the issue is vague or has no acceptance criteria, ask for clarification now rather than guessing.

## 5. Implement

- Edit existing files rather than creating new ones
- Keep the diff tight and scoped to the issue — no drive-by refactors
- Follow the file's existing style, naming, and error handling
- Add or update tests when the repo has a test suite for that area

## 6. Build — mandatory

The task is not done until the build passes. Detect the command:

| Signal | Command |
| --- | --- |
| `package.json` with a `build` script | `npm run build` (or the repo's pm) |
| `Makefile` | `make` / `make build` |
| `*.xcodeproj` / `*.xcworkspace` | `xcodebuild` |
| `Package.swift` | `swift build` |
| `Cargo.toml` | `cargo build` |
| `go.mod` | `go build ./...` |
| `pyproject.toml` | the project's configured check |

If none of these match, ask the user once for the build command and reuse it for the rest of the session. Run the test suite too when there is one.

If the build fails, fix the errors and rebuild until it passes. Never report success on a red build — show the failing output instead.

## 7. Ship

Once the build is green:

1. Stage only the files you changed
2. Commit with a message that references the issue: `fix: retry token refresh (#182)`
3. Push to the current branch

If the current branch is the default branch, create a topic branch first (`fix/182-token-refresh`) and push that.

Then report the result and offer the next one:

```
✔ #182 shipped · built · committed · pushed

? Next issue?
```

## Rules

- **Never auto-start.** The user picks the issue and approves the plan.
- **Never close or comment on an issue** without explicit approval.
- **Never skip the build.** A green build is the definition of done.
- **Never widen the scope.** Unrelated problems you spot get mentioned, not fixed.
- **One issue per commit.** Finish and ship before moving on.
