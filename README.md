# kode

> **kode** (कोडे, Marathi): a puzzle, a complex problem.
> A mini coding agent for the terminal, written in Rust, built while learning Rust.

## Why kode exists

Most coding agents guess, bloat and improvise. kode is built on four principles:

1. **Ask first.** A few quick questions before a plan, not a 40-line plan built on guesses.
2. **Stay lean.** Old context is pruned, and repeated failures stop the loop instead of burning tokens.
3. **Rules are code.** Locked files and required checks are enforced in Rust. The model never gets a vote.
4. **Know the team.** Your libraries, conventions and deployment quirks live in `.kode/knowledge.md` and are always loaded.

## What it is

`kode` is a CLI coding agent. You describe a problem, and it reads your code,
proposes edits, runs commands and tests, and works through the *kode* with you.

- **Language:** Rust (first time; coming from Python)
- **UI:** plain terminal first, then a [Ratatui](https://ratatui.rs) TUI
- **Models:** Google Gemini, with Groq and then Cerebras as fallbacks; any one key is enough
- **Built with:** Claude Code + [GSD Core](https://github.com/open-gsd/gsd-core)
  (discuss → plan → execute → verify, one phase at a time)

## Roadmap

1. **Talk:** streaming chat in a plain terminal that asks before it plans
2. **Look:** the agent loop, tools to list, read and search files, `.kode/knowledge.md`, and a context budget with pruning
3. **Touch:** file edits shown as diffs that you approve, with locked files checked before any write
4. **Run:** sandboxed commands, required checks after every edit, and a loop breaker

5. **Release:** v1, installable on Linux and macOS

After v1:

6. **Face:** a full Ratatui interface
7. **Berserk:** saved sessions, sub-agents, self-editing

## Setup

```bash
cp .env.example .env   # add any of GEMINI_API_KEY, GROQ_API_KEY, CEREBRAS_API_KEY
cargo run
```

## The journey

*A log of what I built, what broke and what clicked, one phase at a time.*

### Phase 0: Setup (2026-12-22)

- Picked Rust over Go: it's harder, but teaches more coming from Python.
- Found out the original `get-shit-done-cc` package is deprecated; GSD now
  lives on as GSD Core.
- Installed Rust 1.100 via rustup and Node 26 via nvm, then GSD Core locally.
- Named it **kode**.
