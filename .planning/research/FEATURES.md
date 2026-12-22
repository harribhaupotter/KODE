# Feature Research

**Domain:** Terminal AI coding agents
**Researched:** 2026-12-22
**Confidence:** MEDIUM overall. No claim is rated HIGH: only web search and web fetch were available.

Source tags used below:

| Tag | Meaning |
|-----|---------|
| [O] | First-party docs, repo or issue, fetched directly |
| [S] | Search summary, often of secondary sources. Check before relying on exact defaults |
| [U] | Unverified: third-party claim, general knowledge, or an absence I could not prove |

Phases: P1 Talk, P2 Look, P3 Touch, P4 Run, REL public release.

## Read First: Flags for Requirements

None of these reopens a PROJECT.md decision. Each is a place where the decisions, as worded, need one more rule or may not work.

| # | Flag | Severity | What requirements must settle |
|---|------|----------|-------------------------------|
| F1 | **Groq fallback may not fit the context budget.** Groq's published limits show 8K tokens per minute for `gpt-oss-120b` and `gpt-oss-20b` [O]; a single request over that cap is rejected with 413 and retrying does not help [S]. The reference session shows 11.2k of 24k in use, "mostly on Groq". | **Blocker on low-limit Groq accounts** | Budget per provider, treat 413 as "shrink" not "retry", or pick a model/plan with a higher cap. Verify in the Groq console in P1. |
| F2 | **Gemini free tier may be very small.** Third parties report about 20 requests per day on Flash and 500 on Flash-Lite [U]. An agent loop uses many requests per task. | High | Check real limits in AI Studio. Make model IDs configurable. State expected limits in the README. |
| F3 | **"Check after every edit" plus "same error twice" can trip on healthy multi-file changes.** After file 1 of 3, a type error is expected; after file 2 it is still there; the breaker stops. | High | Define an "edit" as one model edit batch, and count a repeat only when the model saw the error, attempted a fix, and got it again. Decide how errors that existed before the change are treated (suggest a baseline run). |
| F4 | **A git worktree holds tracked files only.** `.venv`, `node_modules`, build caches and uncommitted user edits are absent [S]. With network off, checks fail on first run. | High | How uncommitted changes reach the worktree, how dependencies are provided, which container image has the toolchain, and behaviour outside a git repo. |
| F5 | **Command-produced changes are only covered for locked files.** Scope and diff approval are written for file edits. A shell command can edit any other file. | High | The worktree diff must also apply the declared scope and show a diff for approval before changes reach the real repo. |
| F6 | **Multi-file task with no questions is undefined.** The gate says "otherwise the user answers first", but there is nothing to answer. | Medium | Show the file list and ask `proceed? [y/N]`. Also define when scope expires (suggest: at the next user request). |
| F7 | **Without Docker, each required check needs its own `[y/N]`**, on every edit. | Medium | Keep it as decided, but a declined check is reported as "not run", never as passed. F3's batch rule also cuts the prompt count. |

## Feature Landscape

### Table Stakes (Users Expect These)

"In PROJECT.md" says whether an Active requirement already covers it: Yes, Partial or **Missing**.

#### A. Install, setup and config

| Feature | Why expected | Complexity | Phase | Depends on | In PROJECT.md | Notes |
|---------|--------------|------------|-------|------------|---------------|-------|
| Install without cloning the repo | First thing a stranger does | LOW-MEDIUM | REL | - | Partial | Prebuilt Linux/macOS binaries, or at least `cargo install`. |
| Key discovery and missing-key message | Every agent documents env var and config options for keys [S, aider] | LOW | P1 | - | **Missing** | Environment variable first, then a user-level file such as `~/.config/kode/`. **Do not rely on `./.env`**: in a user's project that is their app's `.env`, which kode also treats as secret. The README's `cp .env.example .env && cargo run` only works inside kode's own checkout. Name the missing variable and where to get a key. Work with only one of the two keys. |
| Config file (user and per-repo) | Locks, secrets, checks, image and model IDs need a home | LOW | P1 user, P3 repo | - | Partial | Suggest `.kode/config.toml` for rules and `.kode/knowledge.md` for prose. Ship a commented example. |
| Trust prompt for repo-supplied commands | A cloned repo must not run code just because kode opened it. Real CVEs: Claude Code hooks (CVE-2025-59536), Codex project config (CVE-2025-61260) [S], Gemini CLI headless trust (CVE-2026-12537) [S] | LOW-MEDIUM | P4 | Repo config | **Missing** | Show check commands, image and mounts; ask once per repo; ask again if they change. This trusts user-written config only, never model-written commands. |
| `--help`, `--version`, `/help`, `/exit` | Basic CLI manners | LOW | P1 | - | **Missing** | Bundle into P1. |

#### B. Conversation and control

| Feature | Why expected | Complexity | Phase | Depends on | In PROJECT.md | Notes |
|---------|--------------|------------|-------|------------|---------------|-------|
| Streaming replies | Baseline | MEDIUM | P1 | - | Yes | |
| **Interrupt the current turn** | Claude Code: `Esc` or `Ctrl+C` stops mid-turn and keeps work done so far [O] | MEDIUM | P1, extended in P4 | Streaming | **Missing** | In Rust, default `Ctrl+C` kills the process. Required: first press cancels the request or tool, kills the command and its children or container, returns to the prompt; `Ctrl+D` or a second press at an empty prompt exits. Leave history valid (no unanswered tool call). Design for it in P1; retrofitting cancellation is painful. |
| Line editing, history, multiline paste | A plain REPL that breaks on pasted stack traces feels broken | LOW | P1 | - | **Missing** | Use an existing line-editor crate. |
| Visible tool activity | Users need to see what was read, edited and run | LOW | P2 | Agent loop | Partial | One line per tool call. |
| Clear API errors, retry and fallback notice | Rate limits are normal on free keys | LOW-MEDIUM | P1 | Providers | Partial | Say which model is answering and why it switched; if both are limited, say when to retry. |
| `/clear` | Start a new task without restarting | LOW | P1 | - | **Missing** | Also resets declared scope. |

#### C. Tools and editing

| Feature | Why expected | Complexity | Phase | Depends on | In PROJECT.md | Notes |
|---------|--------------|------------|-------|------------|---------------|-------|
| List, read, search | Baseline | MEDIUM | P2 | Agent loop | Yes | Respect `.gitignore`, cap output size, stay inside the repo root. |
| Diff view and approve/reject | Baseline | MEDIUM | P3 | Edit tool | Yes | Rejecting should accept a reason that goes back to the model. |
| Reliable edit application | Failed or stale edits are the fastest way to lose trust | MEDIUM | P3 | Read tool | Partial | Exact-match replace; fail if the file changed since it was read. |
| **Undo kode's last change** | Claude Code `/rewind` [O], aider `/undo` [O], OpenCode `/undo` [S]. Codex removed `/undo`; the request to restore it is open with 514 upvotes [O] | LOW-MEDIUM | P3, P4 | Edit tool | **Missing** | Snapshot each file before writing; `/undo` reverts the last turn, including command changes applied from the worktree. Never discard the user's own uncommitted work. No auto-commits needed. |
| Run commands with approval and timeout | Baseline | HIGH | P4 | Sandbox | Yes | Show exit code; truncate long output (keep the end). |

#### D. Safety basics

| Feature | Why expected | Complexity | Phase | Depends on | In PROJECT.md | Notes |
|---------|--------------|------------|-------|------------|---------------|-------|
| **Built-in protection for `.kode/**` and `.git/**`** | Otherwise the model can edit its own locks and checks. Claude Code protects its config and `.git` paths [O] | LOW | P3 | Lock check | **Missing** | Always locked, not configurable off. |
| **Built-in secret globs** | Protection must work with zero config. OpenCode asks before reading `*.env` by default [O] | LOW | P2 | File tools | Partial | `.env`, `.env.*` (allow `.env.example`), `*.pem`, `*.key`, SSH keys. Search must skip them too. Resolve symlinks before matching. |
| **Scrubbed environment for child processes** | `env` or `printenv` would print kode's own API keys into model context. Codex keeps `*KEY*`/`*SECRET*` variables by default [S, citing O] | LOW | P4 | Command runner | **Missing** | Pass an allow-list of variables to host commands and containers. Implied by the PROJECT.md security constraint but not a requirement yet. |

#### E. Project instructions and cost

| Feature | Why expected | Complexity | Phase | Depends on | In PROJECT.md | Notes |
|---------|--------------|------------|-------|------------|---------------|-------|
| **Read `AGENTS.md`** | Cross-tool standard under the Agentic AI Foundation; OpenAI claims 60,000+ projects [S, vendor claim]. Claude Code now reads it when no `CLAUDE.md` exists [O] | LOW | P2 | Knowledge loader | **Missing** | Load `.kode/knowledge.md`, and `AGENTS.md` at the repo root if present; print both names and sizes. |
| `/cost` with tokens | Users on their own keys watch spend | LOW | P1 | Provider usage data | Yes | Label it an estimate; show tokens per provider since free-tier money cost is zero. |

### The Six Distinctive Ideas

#### 1. Clarify-before-edit gate with declared scope (HIGH complexity, P1 questions, P3 gate)

**What exists**
- Claude Code: plan mode plus a question tool the model may call; edits through file tools are usually blocked until approval, but shell commands during planning can change files [O]. `Ctrl+G` edits the plan.
- Gemini CLI: read-only plan mode with `ask_user` [S].
- OpenCode: a `plan` agent that denies edits [O].
- Aider: manual `/ask` then code mode [O].
- Third-party add-ons enforce a declared file or directory scope through hooks [S]. I found no mainstream agent that gates edits on a model-declared file list by default [U, absence].

**User reaction:** both directions. Some say agents ask too little and produce large plans nobody reads; others say over-asking feels like filling in a form. One UX guide suggests one to three scope-defining questions [S].

**Expected behaviour**
- Reading is never gated; kode investigates before asking, and does not ask what the code already answers.
- At most about three numbered questions in one round, answerable in one line, with "you decide" accepted.
- The declared file list is always shown, even when the gate opens automatically.
- Scope change shows the new file and the reason, then asks.
- `/fast` skips questions only. Say so in `/help`; Claude Code uses `/fast` for something else (a model speed setting).

**Dependencies:** tool-call based scope declaration (a structured tool, not parsed prose), edit tool, F5, F6. P1's "asks before it plans" is prompt-only until the P3 gate exists; do not describe it as enforced before then.

#### 2. Repo knowledge file (LOW complexity, P2)

**What exists:** `CLAUDE.md`/`AGENTS.md` [O], Codex `AGENTS.md` chain with a size cap [S], aider `--read` conventions file [S].

**User reaction:** widespread complaint that rules get ignored; Claude Code's docs say these files are context, not enforced configuration, and advise under 200 lines [O]. People turn to hooks for must-hold rules [S].

**Expected behaviour:** loaded at start and reported; counted in the budget; never pruned; warn when large; missing file is fine. Docs should say plainly: prose goes in `knowledge.md` (model may ignore it), hard rules go in config (Rust enforces them).

**Differentiator?** No on its own. The split between advice and enforced rules is.

#### 3. Visible context budget with pruning (MEDIUM complexity, P2)

**What exists:** Claude Code `/context` breakdown, `/compact`, clearing of old tool results [S]; Goose auto-compacts at a threshold and has `/compact` [S]; OpenCode can prune old tool output without a model call [S, defaults differ by version].

**User reaction:** compaction losing instructions and repeating old corrections is a recurring complaint [S]. An OpenCode issue reports edits made from stale content after read results were replaced by a placeholder [S]. Pruning history also breaks prompt caching once [S].

**Expected behaviour**
- One status line after each turn: `11.2k / 24k (pruned: 6 old reads)`.
- Prune tool output only. Never prune user messages, answers to clarifying questions, knowledge file or declared scope.
- Summary keeps path, line range and size, and says "re-read before editing". The edit tool enforces this.
- Summaries are generated by code, not a model call (free, deterministic).
- At the limit with nothing left to prune: say so and suggest `/clear`. Never silently drop.

**Dependencies:** token counting per provider, F1.

#### 4. Locked and secret files (MEDIUM, secrets HIGH with sandbox; P2 secrets, P3 locks, P4 mounts)

**What exists**
- Claude Code deny rules: best effort for built-in tools; they do not cover `grep -r` from a directory or scripts that open files themselves; `.claudeignore` has no effect [O]. Its OS sandbox can add read restrictions.
- OpenCode asks before reading `.env` [O].
- Aider has read-only files [S]. Goose's `.gooseignore` status is reported inconsistently [S].

**User reaction:** repeated reports of secrets reaching context despite ignore or deny rules [S].

**Expected behaviour**
- Block message names the path, pattern and config file: `BLOCKED: migrations/0042.py matches locked pattern migrations/** (.kode/config.toml)`.
- The model receives the same reason so it can offer an alternative.
- No override from chat; the user edits the config.
- Secrets report "denied: secret file", not "not found", so the model does not recreate the file.
- README states the unsandboxed limit (approved commands can read secrets) and notes that secrets already committed to git history can be read through git if the sandbox can see the repository.

**This is the strongest differentiator,** provided docs claim only what the sandbox delivers.

#### 5. Mandatory after-edit checks (MEDIUM, P4)

**What exists:** aider lints edited files by default, runs tests if configured, and feeds non-zero exits back to the model [O]. Claude Code can do this with user-written hooks [S]. So running checks is not new; making them required and impossible for the model to skip or edit is the distinction.

**User reaction:** formatters that exit non-zero after reformatting get mistaken for errors [O, aider docs].

**Expected behaviour:** show each command and pass/fail; timeout; truncated output to the model; "command not found" or missing dependency is a setup error reported to the user, not sent to the model to "fix" and not counted by the loop breaker; never report success while a check fails or did not run.

**Dependencies:** repo config, command runner, trust prompt, F3, F4, F7.

#### 6. Loop breaker (LOW-MEDIUM, P4)

**What exists:** Gemini CLI detects repeated calls and content, with a model-based check [S]; Goose has `--max-tool-repetitions` and a turn limit [S]; OpenCode had a repeated-identical-call guard that asks the user [S] (its current docs say it is not a V2 permission [O]).

**User reaction:** Gemini CLI issues report false positives on slow commands and on plan text, and lost tool results during recovery [S]. A loop detector that interrupts wrongly is resented.

**Expected behaviour**
- Compare errors after normalising line numbers, timestamps and temp paths, otherwise a shifted line hides the repeat.
- On stop, print the error, location and what was tried, and return to the prompt with history intact. The user's next message resets the counter.
- Add a cheap backstop: a maximum number of model steps per user request (configurable), which also catches alternating errors and re-read loops.

### Differentiators (Competitive Advantage)

| Feature | Value proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Rust-enforced locks with a visible block | Rules hold regardless of the model | MEDIUM | Lead the README with this. |
| Secrets withheld from file tools and sandbox | Goes beyond best-effort deny rules | HIGH | Depends on worktree and masking. |
| Declared-scope gate, on by default | Targets overeager edits; approvals become meaningful | HIGH | Users approve 93% of permission prompts in Claude Code [O], so scope plus hard blocks matter more than another y/N. |
| Required checks the model cannot skip | Zero-effort verification once configured | MEDIUM | |
| Deterministic loop breaker | Caps wasted tokens without a second model | LOW-MEDIUM | |
| Always-visible context line | Cost and pruning are transparent | LOW | |
| Small and predictable | Answers "bloated, hard to constrain" | LOW | Protect by saying no to the list below. |

### Anti-Features (Commonly Requested, Often Problematic)

| Anti-feature | Why requested | Why problematic | Alternative |
|--------------|---------------|-----------------|-------------|
| Persistent "approve all" / bypass mode for unsandboxed commands | Prompt fatigue | Removes the only protection (settled) | Use the Docker sandbox. |
| "Don't ask again" command allow-lists | Claude Code and OpenCode offer it [O] | Pattern matching on shell is subtle; same effect as above without a sandbox | Trust only user-written check commands. |
| Model-based classifier for gate or loop detection | Feels smarter | Cost, latency, non-determinism; false positives | Rules in code (settled for the gate). |
| MCP, plugins, hooks in v1 | Common in mainstream agents, so some users will ask | Third-party tools bypass locks and secret protection; large surface | State in README; revisit after v1. |
| Web fetch/search tool | Looking up docs | Prompt injection and data leaving with network off elsewhere | User pastes the snippet. |
| Auto-commit every edit | Aider's undo model [O] | Writes to the user's history unasked | Snapshot-based `/undo`; user commits. |
| Model-written compaction summaries | Longer sessions | Loses instructions; costs tokens | Code-based pruning plus `/clear`. |
| More providers in v1 | "Support my model" | Each has different tool-call behaviour | Two providers, configurable model IDs, clean provider interface. |
| TUI, sessions, sub-agents, self-editing, microVM | Parity | Already out of scope | As in PROJECT.md. |

## Feature Dependencies

```
Provider streaming + tool calls (P1)
    ├──> Interrupt/cancel            (design in P1)
    ├──> Token usage ──> /cost, context budget (P2)
    └──> Agent loop (P2)
            ├──> list/read/search ──requires──> secret globs + repo-root check
            ├──> knowledge.md + AGENTS.md
            └──> pruning ──requires──> re-read-before-edit rule (P3)

User config (P1) ──> Repo config (P3) ──> lock patterns, secret patterns
                                     └──> check commands, image (P4)

Edit tool (P3)
    ├──requires──> lock check incl. built-in .kode/** and .git/**
    ├──requires──> declared-scope gate ──> diff approval
    └──> snapshots ──> /undo

Command runner (P4)
    ├──requires──> trust prompt, env scrubbing, interrupt
    ├──> container + worktree ──> diff check (locks, scope, approval) ──> apply ──> /undo
    └──> after_edit checks ──> loop breaker

Non-interactive mode ──conflicts──> clarify gate and per-command approval
```

### Dependency Notes

- **Repo config comes in P3, not P4:** locks need it before checks do.
- **Env scrubbing and trust prompt ship with the first command execution,** not afterwards.
- **Worktree decisions (F4, F5) should be designed before the P4 command runner is planned.** This is the part most likely to need its own research.
- **Non-interactive mode conflicts with the gate:** there is nobody to answer. Codex `exec` defaults to read-only, requires a git repo and sends progress to stderr [O]; `claude -p` denies what would need approval in manual mode [O].

## MVP Definition

### Launch With (v1)

Everything already in PROJECT.md Active, plus these additions. Each is small and prevents a first-day failure or a broken promise.

| # | Addition | Phase | Why essential | Complexity |
|---|----------|-------|---------------|------------|
| 1 | Interrupt/cancel | P1, P4 | No way to stop a wrong turn otherwise | MEDIUM |
| 2 | First-run setup: key lookup, missing-key, no-Docker and no-git messages | P1, P4 | The Public release requirement depends on it | LOW |
| 3 | Config file with model IDs, locks, secrets, checks, image | P1, P3, P4 | Checks and locks cannot be per-repo without it | LOW |
| 4 | `/undo` for kode's changes | P3, P4 | Strong demand; cheap while all writes go through kode | LOW-MEDIUM |
| 5 | Safety defaults: protected `.kode/**` and `.git/**`, default secret globs, scrubbed child environment | P2-P4 | Without them the Core Value can be bypassed | LOW |
| 6 | Trust prompt for repo-supplied commands | P4 | Cloned-repo code execution | LOW-MEDIUM |
| 7 | Read `AGENTS.md` | P2 | Existing repos work with no setup | LOW |

Small items to fold into P1 requirements without separate scoping: line editing and paste, `/help`, `/clear`, `--version`. Refine the loop breaker requirement with the step cap.

### Add After Validation (v1.x)

- [ ] Non-interactive mode (`-p`): read-only by default, no prompts, distinct exit codes. Trigger: CI or scripting requests. In v1, simply exit with a message when stdin is not a terminal.
- [ ] `/init` to draft `knowledge.md` and config. Trigger: users struggling to set up checks. A commented example covers v1.
- [ ] Batch diff approval within declared scope. Trigger: approval-fatigue reports.
- [ ] `/context` detailed breakdown; manual `/compact`.
- [ ] `@file` mentions in prompts.

### Future Consideration (v2+)

- [ ] TUI, saved sessions/resume, sub-agents, self-editing, microVM (already deferred).
- [ ] MCP client: only with a design that keeps locks and secrets enforced.
- [ ] More providers and local models.
- [ ] Nested per-directory instruction files.

## Feature Prioritization Matrix

| Feature | User value | Implementation cost | Priority |
|---------|------------|---------------------|----------|
| Key setup and errors | HIGH | LOW | P1 |
| Interrupt | HIGH | MEDIUM | P1 |
| Undo | HIGH | LOW | P1 |
| Safety defaults and env scrubbing | HIGH | LOW | P1 |
| Trust prompt | HIGH | LOW | P1 |
| Config file | HIGH | LOW | P1 |
| AGENTS.md | MEDIUM | LOW | P1 |
| Step cap | MEDIUM | LOW | P1 |
| Non-interactive mode | MEDIUM | MEDIUM | P2 |
| `/init`, `/context`, batch approval | MEDIUM | MEDIUM | P2 |
| MCP | MEDIUM | HIGH | P3 |

Priority key: P1 must have for launch; P2 add when possible; P3 future. (Here P1-P3 are priorities, not phases.)

## Competitor Feature Analysis

| Feature | Claude Code | Codex CLI | Gemini CLI | Aider | OpenCode | Goose | kode approach |
|---------|-------------|-----------|------------|-------|----------|-------|---------------|
| Ask before edit | Plan mode, question tool [O] | Plan mode [S] | Plan mode, `ask_user` [S] | `/ask` [O] | Plan agent [O] | Chat and approval modes [S] | Gate tied to declared files |
| Undo | `/rewind` [O] | Removed; requested [O] | Checkpointing [S] | `/undo` via commits [O] | `/undo`, needs git [S] | not checked | Snapshot `/undo` |
| Instructions | CLAUDE.md, AGENTS.md [O] | AGENTS.md [S] | GEMINI.md [U] | `--read` [S] | AGENTS.md [U] | not checked | knowledge.md, AGENTS.md |
| Protected files | Deny rules, protected paths [O] | Sandbox modes [S] | Trusted folders [S] | Read-only files [S] | allow/ask/deny [O] | Unclear [S] | Rust locks and secrets |
| Checks after edit | Hooks, opt-in [S] | not checked | not checked | Lint on, tests opt-in [O] | not checked | not checked | Required |
| Loop control | not checked | not checked | Loop detection [S] | not checked | Repeat guard [S] | Repetition and turn limits [S] | Same error twice, step cap |
| Headless | `-p` [O] | `exec` [O] | yes [S] | not checked | `run` [S] | not checked | Deferred |

Note: Google moved consumer Gemini CLI users to Antigravity CLI in mid-2026 [S]; API-key users were reported as unaffected.

## Gaps and Open Items

- Real free-tier limits for both providers (F1, F2): check the account consoles. This is the most urgent item.
- Gemini API free-tier data-use terms: not verified this session. Check before writing the README, because users' code is sent to the provider.
- Goose and Codex loop or check features were not researched in depth.
- User-reaction evidence is from issues and blogs, not measured surveys (the two numeric data points are Codex issue upvotes and Claude Code's 93% approval rate).

## Sources

Primary [O]
- https://code.claude.com/docs/en/permission-modes
- https://code.claude.com/docs/en/permissions
- https://code.claude.com/docs/en/checkpointing
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/interactive-mode
- https://code.claude.com/docs/en/headless
- https://learn.chatgpt.com/docs/non-interactive-mode
- https://github.com/openai/codex/issues/9203
- https://aider.chat/docs/usage/lint-test.html
- https://aider.chat/docs/git.html
- https://aider.chat/docs/usage/modes.html
- https://opencode.ai/docs/permissions/
- https://console.groq.com/docs/rate-limits
- https://www.anthropic.com/engineering/claude-code-auto-mode

Search-derived [S]/[U]
- https://openai.com/index/agentic-ai-foundation/
- https://developers.openai.com/codex/config-reference.md
- https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/plan-mode.md
- https://github.com/google-gemini/gemini-cli/issues/19519, /15133, /29815
- https://github.com/anomalyco/opencode/issues/59321, /47485
- https://github.com/anthropics/claude-code/issues/29890
- https://goose-docs.ai/docs/guides/environment-variables/
- https://github.com/aaif-goose/goose/issues/13171
- https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/
- https://www.govinfosecurity.com/codex-bug-let-repo-files-execute-hidden-commands-a-30186
- https://github.com/advisories/GHSA-wpqr-6v78-jr5g
- https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- https://code.claude.com/docs/en/worktrees
- https://agentic-ux.com/patterns/clarifying-questions
- https://www.aifreeapi.com/en/posts/gemini-api-rate-limits-per-tier (low reliability)

---
*Feature research for: terminal AI coding agents*
*Researched: 2026-12-22*
