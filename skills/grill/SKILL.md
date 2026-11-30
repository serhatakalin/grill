---
name: grill
description: The front door for issue-driven development - detects whether the work needs a spec, needs slicing into issues, or is ready to build, then enters that lane. Runs the pick-one, ship-one loop itself. Triggers on "/grill", "start grilling", "pick up issues", "what should I work on", "work through the backlog", "let us build this".
---

# Grill

Turn the repo's open GitHub issues into a development loop: **list → pick → context → plan → implement → build → ship → next**.

One issue at a time. The user chooses what to work on and approves the plan. You do the rest.

**Grill is the front door.** It is both the router for a three-lane pipeline and the lane that
does the shipping. You type `/grill` and nothing else — it works out where the work already is:

| | Lane | When grill routes here |
| --- | --- | --- |
| `01` | `spec` | there's an idea, but nothing written down |
| `02` | `issues` | there's a spec, but no issues to work from |
| `03` | **ship** | there are open issues — grill handles this one itself |

## 0. Find the lane

Run the checks first:

```bash
git rev-parse --show-toplevel                     # must be a git repo
gh auth status                                    # must be authenticated
gh issue list --state open --limit 50 --json number,title,labels,assignees,url
ls specs/*.md docs/specs/*.md 2>/dev/null         # or wherever the repo keeps planning docs
```

Then route:

- **Open issues exist** → lane 03. Stay in this file, continue at step 1.
- **No open issues, but a spec exists** → lane 02. Hand the spec to the `issues` skill.
- **Neither** → lane 01. Hand to the `spec` skill.
- **The user's message already carries the idea** (`/grill dark mode flashes white`) → skip detection, go straight to lane 01 with that idea.

Always say which lane you picked and why, and let the user override before you start:

```
○ owner/repo · branch main

  open issues   0
  specs/        1   specs/token-refresh.md

→ lane 02 · there's a spec, but nothing sliced from it yet

? Run /issues on specs/token-refresh.md?
  (y · or jump: 1 spec, 3 ship)
```

Routing is a suggestion, not a decision. **Never enter a lane the user hasn't confirmed** — except lane 03, where the issue list is itself the prompt.

If a lane's skill isn't installed, say so plainly and offer to do that lane's work inline from the conversation instead.

---

# Lane 03 · ship

The rest of this file is the shipping lane: open issues in, pushed commits out.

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

If the list came back empty after you already routed here, go back to step 0 — the backlog changed
underneath you.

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
- **Never auto-route.** Announce the lane you detected; wait for confirmation before leaving this file.
- **Never close or comment on an issue** without explicit approval.
- **Never skip the build.** A green build is the definition of done.
- **Never widen the scope.** Unrelated problems you spot get mentioned, not fixed.
- **One issue per commit.** Finish and ship before moving on.
