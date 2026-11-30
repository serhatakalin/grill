<div align="center">

# 🔥 grill

**Three agent skills that take a feature from one sentence to a pushed commit.**

Write the spec. Slice it into issues. Ship them one at a time.

<img alt="Three skills" src="https://img.shields.io/badge/skills-3_lanes-bc8cff?style=flat-square">
<img alt="Requires gh" src="https://img.shields.io/badge/requires-gh_cli-58a6ff?style=flat-square">
<img alt="License MIT" src="https://img.shields.io/badge/license-MIT-3fb950?style=flat-square">

</div>

<br>

![the three lanes](assets/pipeline.svg)

## Start here

```
/grill
```

That's the only command worth remembering. Grill reads the repo, works out how far along the work
already is, and enters the lane that fits — then tells you which one it picked, so you can override it.

| | Lane | Takes | Gives back | Grill routes here when |
| --- | --- | --- | --- | --- |
| `01` | **`/spec`** | a rough idea | a one-page spec you could build from | nothing is written down yet |
| `02` | **`/issues`** | that spec | vertical-slice GitHub issues, opened with `gh` | a spec exists, but no issues |
| `03` | **ship** | those issues | reviewed, built, committed, pushed code | there are open issues |

Lane 03 is grill itself — the shipping loop lives in the same skill as the front door.

Every lane is also directly callable. Already have a spec? `/issues`. Know you want to write one? `/spec`.

## The shipping lane

![grill in action](assets/demo.svg)

Picking the next thing to work on is its own kind of work. Lane 03 collapses that: it reads your open
issues, ranks them, and hands you a numbered list. You pick a number — it does the reading, the plan,
the code, the build, and the push, then comes back for the next one.

![the loop](assets/loop.svg)

## Install

```bash
git clone https://github.com/serhatakalin/grill.git ~/src/grill
ln -s ~/src/grill/skills/* ~/.claude/skills/
```

Symlinking means `git pull` updates all three. To copy instead of link:

```bash
cp -R ~/src/grill/skills/* ~/.claude/skills/
```

Only want the shipping lane? Each skill is one self-contained file — take `skills/grill/SKILL.md` alone.

Works in any agent that loads Markdown skills with YAML frontmatter.

## Use

Hand grill an idea and it starts at lane 01:

```
/grill  dark mode keeps flashing white on first paint
```

Or call it bare and let it find you:

```
/grill

  open issues   0
  specs/        1   specs/dark-mode.md

→ lane 02 · there's a spec, but nothing sliced from it yet

? Run /issues on specs/dark-mode.md?
  (y · or jump: 1 spec, 3 ship)
```

Once issues exist, the same command drops you straight into the shipping loop:

```
✔ owner/repo · 4 open issues · branch main

  1.  #204  Dark mode flashes white on first paint        [bug]
  2.  #182  Token refresh fails on 401 retry              [P0]
  3.  #171  Add --json flag to export command             [feature]
  4.  #160  Flaky test in upload queue suite              [chore]

? Which issue do you want to work on?
```

## What they won't do

| | |
| --- | --- |
| **Start without you** | You pick the issue. You approve the spec, the slices, and the plan. |
| **Skip the build** | Green build or it isn't done. |
| **Invent requirements** | Unknowns land in *Open questions*, not in silent decisions. |
| **Invent labels** | `/issues` uses the labels your repo already has. |
| **Widen the scope** | Unrelated bugs get mentioned, not fixed. |

## Requirements

- A git repository
- [GitHub CLI](https://cli.github.com) authenticated — `gh auth login`

## Configure

No config file — the skills read your repo:

- **Priority labels.** `P0`, `critical`, `urgent`, `high`, and `bug` float to the top of grill's list.
- **Build command.** Auto-detected from `package.json`, `Makefile`, `Package.swift`, `Cargo.toml`, `go.mod`, and friends. If yours is unusual, grill asks once and remembers for the session.
- **Issue labels and templates.** Read from `gh label list` and `.github/ISSUE_TEMPLATE/`.

## License

MIT
