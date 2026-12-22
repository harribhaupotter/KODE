# kode

## What This Is

kode (कोडे, Marathi: a puzzle) is an open-source coding agent for the terminal, written in Rust, for developers who find off-the-shelf agents overeager, bloated and hard to constrain. It asks before it plans, follows the repo's written rules, and runs inside deterministic guardrails: the model proposes, and Rust code decides.

## Core Value

The harness, not the model, enforces the rules: clarify before editing, never write locked files, never expose secret files, always run the required checks, and stop when stuck.

## Requirements

### Validated

(None yet — ship to validate)

### Active

**Talk (Phase 1)**
- [ ] User can hold a streaming chat with kode in a plain terminal
- [ ] kode uses Gemini first, then Groq, then Cerebras, and works with any one or more of those keys
- [ ] kode asks its clarifying questions before it is allowed to produce a plan
- [ ] User can see session cost with `/cost`

**Look (Phase 2)**
- [ ] kode can list, read and search files through an agent loop
- [ ] `.kode/knowledge.md` (plain-English team rules) is loaded into every session automatically
- [ ] Context has a visible budget, and old file reads are pruned to one-line summaries
- [ ] Secret files (such as `.env` and keys) are never readable by the model's file tools

**Touch (Phase 3)**
- [ ] kode starts read-only; edits unlock through the declared-scope clarify gate
- [ ] User can bypass the clarifying questions with an explicit `/fast` prefix
- [ ] File edits happen in a separate git worktree and are shown as diffs that the user approves before they reach the real repo
- [ ] Locked files (such as `migrations/**`) are checked in Rust before any write, and the block is shown to the user

**Run (Phase 4)**
- [ ] kode runs commands in an auto-detected Docker container, with network off by default
- [ ] Without a container, every command needs its own `[y/N]` approval
- [ ] Commands run in the same worktree, and their changes pass the same lock, declared-file and diff checks as edits
- [ ] Locked paths are mounted read-only in the container; secret files are omitted or masked
- [ ] Required `after_edit` checks are run by the harness after every edit
- [ ] A loop breaker stops when the same error occurs twice in a row, and reports the error and what was tried

**Release (Phase 5)**
- [ ] A stranger can install kode from the README and see it work on the first try

### Out of Scope

Deferred until after v1:
- Windows support — command running and file masking work differently there
- Ratatui interface and context side panel — v1 proves the four principles in a plain terminal first
- microVM isolation and host-side egress proxy — much larger build and fewer people could run it; to be added behind the same sandbox interface
- Saved sessions, sub-agents, self-editing (the "berserk" work) — not needed for the core value

Excluded by design:
- Persistent "approve all" for unsandboxed commands — it would remove the only protection those users have
- An LLM classifier for the clarify gate — adds cost and latency and makes the gate non-deterministic

## Context

**Why it exists.** Four complaints about existing agents, each answered by a principle:

| Problem | Principle |
|---|---|
| Large plans built on wrong assumptions | Ask first |
| Context bloat and repeated retries raise cost and latency | Stay lean: prune history, stop loops early |
| Models improvise around rules | Deterministic guardrails |
| General tools miss internal libraries and deployment quirks | Inject team knowledge |

**Reference session** (the target v1 experience). `knowledge.md` says: "We use our internal ratekit library, never slowapi. On deploy, the export worker must set REDIS_URL. Don't add dependencies without approval." The user asks: "add rate limiting to the /export endpoint".

1. kode reads the endpoint and `knowledge.md`, then asks three short questions (per key or per IP, what limit, 429 or queue). Only after the answers does it show a short plan: three files, about 25 lines.
2. It uses ratekit, points out that this adds Redis calls to `/export`, and asks whether REDIS_URL is set in staging.
3. It tries to write `migrations/0042_add_ratelimit.py` and gets `✖ BLOCKED by guardrail: migrations/** is locked`. It explains the column it needs and offers a Redis-only alternative.
4. The harness runs ruff and mypy after every edit. The same mypy error occurs twice, so it prints `⏸ loop breaker: same mypy error twice. Stopping.` with the location and what was tried. The user explains the cause in one sentence and it passes.
5. Context shows `11.2k / 24k (pruned: 6 old reads → summaries)`. `/cost` reports a fraction of a cent, mostly on Groq after Gemini hit its limit.

The side-panel display in that session belongs to the later TUI; v1 shows the same information as plain text.

**Clarify gate.** A session starts read-only. The model declares the files it will touch and any open questions. One file and no questions unlocks edits; otherwise the user answers first. Touching an undeclared file locks edits again. `/fast` skips the questions. It also skips the declared-file list for that one task. It never skips locks, secret protection, diff approval, required checks or command approval. Known limit: open questions are self-reported by the model, so a wrongly confident one-file edit can still pass the gate; the diff approval is the backstop.

**Two classes of protected file.**
- *Locked*: readable, not writable. File-tool check in Rust, plus read-only mounts, plus the worktree diff check for new files and glob patterns.
- *Secret*: never visible to the model. Read-only is not enough, because a command could print the contents into the model's context. Omit from the worktree or mask with `/dev/null`.

**Known limits to handle in planning.**
- Without a container, an approved command can still read a secret by its absolute path. The `[y/N]` prompt is the only protection, and the docs must say so.
- Tests that need values from masked secret files will fail in the sandbox, so users need a documented way to supply safe test values.
- With network off by default, dependency installs need an explicit path.

**Current state.** Fresh Cargo project (edition 2024) with only a "Hello, world!" `main.rs`. The author is new to Rust, coming from Python.

## Constraints

- **Tech stack**: Rust — chosen to learn it, but shipping a good tool takes priority over the learning goal
- **Models**: Gemini, then Groq, then Cerebras, using the user's own API keys
- **Determinism**: Guardrails live in Rust code, never in prompts alone
- **Compatibility**: Must work without Docker, since a public v1 depends on fast first-time setup
- **Generality**: Checks are commands configured per repo, so kode works with any language (assumed; ruff and mypy are only the example)
- **Security**: API keys and secret files must never be committed, logged or sent to a model

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| The tool wins over learning Rust when they conflict | The tool is the goal; Rust is something the author wanted to try | — Pending |
| Guardrails and knowledge are in phases 1-4, not at the end | They are the reason kode exists | — Pending |
| Groq is the fallback, not xAI Grok | The original README named the wrong provider | — Pending |
| Declared-scope clarify gate with `/fast` override | Enforceable in code without a classifier model | — Pending |
| Locks use both read-only mounts and a worktree diff check | Mounts fail at once; the diff catches new files and globs | — Pending |
| Secret files are omitted or masked, not mounted read-only | Read-only files can still leak through command output | — Pending |
| Cerebras is the last fallback | Keeps kode working when Gemini and Groq cannot serve a request | — Pending |
| Context is budgeted per provider | Groq's free limit is smaller than the 24k budget | — Pending |
| Multi-file tasks with no questions show the file list and confirm once | The gate needed a rule for this case | — Pending |
| Checks without Docker need `[y/N]` each time | They run code the model may have just written | — Pending |
| Sandbox optional, Docker container auto-detected by default | Fast first run for public users | — Pending |
| Unsandboxed commands are approved one at a time, always | Keeps meaningful protection without Docker | — Pending |
| v1 is phases 1-4 in a plain terminal, then a Release phase | All four principles work without the TUI; installation can only be tested once Run is finished | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-22 after roadmap approval*
