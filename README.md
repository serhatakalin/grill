<div align="center">

# 🔥 grill

**An agent skill that turns your open GitHub issues into a development loop.**

One issue at a time — listed, picked, understood, built, and pushed.

<a href="#install"><img alt="Install" src="https://img.shields.io/badge/install-30_seconds-d29922?style=flat-square"></a>
<img alt="Requires gh" src="https://img.shields.io/badge/requires-gh_cli-58a6ff?style=flat-square">
<img alt="License MIT" src="https://img.shields.io/badge/license-MIT-3fb950?style=flat-square">

</div>

<br>

![grill in action](assets/demo.svg)

## Why

Picking the next thing to work on is its own kind of work. `grill` collapses that:
it reads your open issues, ranks them, and hands you a numbered list. You pick a number —
it does the reading, the plan, the code, the build, and the push, then comes back for the next one.

It never starts without you, and it never calls a task done on a red build.

![the loop](assets/loop.svg)

## Install

Drop the skill into your agent's skills directory:

```bash
git clone https://github.com/serhatakalin/grill.git ~/.claude/skills/grill
```

Or copy a single file — `SKILL.md` is the whole skill:

```bash
mkdir -p ~/.claude/skills/grill
curl -o ~/.claude/skills/grill/SKILL.md \
  https://raw.githubusercontent.com/serhatakalin/grill/main/SKILL.md
```

Works in any agent that loads Markdown skills with YAML frontmatter.

## Use

```
/grill
```

Or just say *"pick up issues and start working."*

```
✔ owner/repo · 4 open issues · branch main

  1.  #204  Dark mode flashes white on first paint        [bug]
  2.  #182  Token refresh fails on 401 retry              [P0]
  3.  #171  Add --json flag to export command             [feature]
  4.  #160  Flaky test in upload queue suite              [chore]

? Which issue do you want to work on?
```

## What it won't do

| | |
| --- | --- |
| **Auto-start an issue** | You pick the number. Always. |
| **Skip the build** | Green build or it isn't done. |
| **Close or comment on issues** | Not without you saying so. |
| **Widen the scope** | Unrelated bugs get mentioned, not fixed. |

## Requirements

- A git repository
- [GitHub CLI](https://cli.github.com) authenticated — `gh auth login`

## Configure

`grill` reads the repo, not a config file. Two things shape its behaviour:

- **Priority labels** — `P0`, `critical`, `urgent`, `high`, and `bug` float to the top of the list.
- **Build command** — auto-detected from `package.json`, `Makefile`, `Package.swift`, `Cargo.toml`, `go.mod`, and friends. If yours is unusual, it asks once and remembers for the session.

## License

MIT
