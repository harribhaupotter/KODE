# Project Research Summary

**Project:** kode
**Domain:** Terminal coding agent in Rust. Gemini primary, Groq fallback, guardrails enforced in code.
**Researched:** 2026-12-22
**Confidence:** MEDIUM overall. Crate and API shapes are HIGH. Free-tier limits, the cross-provider replay and the sandbox behaviour are MEDIUM or LOW and need spikes in Phases 1, 2 and 4.

Source files: `STACK.md`, `FEATURES.md`, `ARCHITECTURE.md`, `PITFALLS.md` in this directory. This summary does not repeat them in full.

## Executive Summary

kode is a terminal coding agent for developers who find existing agents overeager and hard to constrain. Mainstream agents (Claude Code, Codex CLI, Gemini CLI, Aider, OpenCode, Goose) share one shape: UI, then an agent loop, then a provider adapter and tool dispatcher, with a policy step between the model's request and any side effect. kode's difference is where the policy lives. Every gate is a Rust type or function, not prompt text. The model proposes; Rust decides.

The recommended build is the one PROJECT.md already settles: four phases (Talk, Look, Touch, Run) in a plain terminal, one Rust crate, hand-written provider clients, and the `git` and `docker` CLIs driven through `tokio::process`. The architecture to build toward is: a provider-neutral history kept by kode, a single `policy` checkpoint for every path, a `gate` that mints write permits, a `workspace` that is the only writer to the real repo through `promote()`, and a `sandbox` enum whose approvals are values that a command consumes. The first build step is a `Fake` provider and a test harness, so every guardrail can be tested without a key or a rate limit.

The main risks are concrete, not theoretical. (1) Groq's free-plan limit of 8K tokens per minute on the `gpt-oss` models is far below the 24K context in the reference session, so a Groq fallback can fail with 413 once history grows. The fallback must be built around per-provider budgets, and the README must say what works on free keys. (2) Locks and secret protection are easy to bypass: `run_command` can write any file, `git status` is blind to ignored and assume-unchanged files, and without a container an approved command can read secrets by absolute path. The enforcement therefore has to come from a filesystem manifest and a `promote()` check, not from read-only mounts or `git status` alone. (3) Gemini's free tier may use prompts to improve products and allows human review, and it is restricted for EEA, UK and Swiss users. A public tool that sends source code must say this plainly in the README.

## Key Findings

### Read first: items that change the roadmap

| # | Finding | Effect | Confidence |
|---|---------|--------|------------|
| 1 | Groq free plan lists 8K tokens/min for `openai/gpt-oss-120b`, `gpt-oss-20b`, `qwen3.8-27b`. A request over the cap returns 413. The models page lists 250K tokens/min for "Developer", so the 8K figure is probably the free tier. | Per-provider context budget and a "shrink, do not retry" rule on 413. Verify the real limit from the account and response headers in Phase 1. | HIGH for the table, MEDIUM for which plan it applies to |
| 2 | Gemini free tier: Google may use prompts and replies to improve products, with human review. EEA, UK and Swiss API clients may use only paid services. | README must say both things. Public users' source code leaves the machine. | HIGH (STACK, PITFALLS). FEATURES did not verify it. |
| 3 | Gemini free-tier request caps are small and not published. Third-party reading: 3.8 Flash about 20 requests/day. | Agent loops will hit fallback often. Model IDs must be config values. | LOW |
| 4 | List price for the flagship free-tier-eligible model is $1.50 in / $7.50 out per 1M tokens. | An 11K-token request costs about 1.7 cents at list price. The reference session's "fraction of a cent" implies free tier or mostly Groq. Label `/cost` as "estimate at list price" and show tokens per provider. | HIGH for prices |
| 5 | `run_command` can write any file. A gate that guards only edit tools can be bypassed. | One `promote()` function checks every changed path against locks, secrets and declared scope. | HIGH (ARCHITECTURE, PITFALLS tested) |
| 6 | `git status` hides new files matching `.gitignore`, files marked `assume-unchanged`, and files listed in `.git/info/exclude`. | The lock check must walk the filesystem and compare hashes against a manifest, with all ignore filtering off. Do not use `git status` as the lock check. | HIGH (tested, PITFALLS) |
| 7 | A git worktree has tracked files only. Untracked files, uncommitted edits, `.venv`, `node_modules` and `target` are absent. Checks fail on the first run with network off. | Seed the worktree with the user's current state, plus a dependency story (image, named volume, or an explicit approved setup step). | HIGH (tested) |
| 8 | Read-only mounts on nested paths can be bypassed by renaming the parent and recreating the path. | Mounts are an early warning. The diff check is the authority. | HIGH (tested) |

Finding 1 does not reopen "Gemini, then Groq". It changes how the fallback must be built.

### Recommended stack

Settled from STACK.md, with versions compiled and tested together on a scratch crate (Rust 1.100, edition 2024; set `rust-version = "1.96"`, because `grep-searcher` needs it).

**Core technologies:**
- `tokio` 1.55: async runtime, processes, timers, Ctrl-C. Required by `reqwest`.
- `reqwest` 0.13 with rustls, no default features: HTTPS to both APIs. Set `connect_timeout` and an idle `read_timeout`, never one total timeout.
- `sse-stream` 0.3: parses streamed replies. Compiled and tested. Avoid `reqwest-eventsource` (tied to reqwest 0.12, and auto-reconnect can resend a paid POST).
- `serde`, `serde_json`: keep provider state as raw `Value` so it can be echoed back untouched.
- Hand-written provider clients: an `enum Provider`, not `dyn Trait`.
- `git` and `docker` CLIs via `tokio::process`: both can be copied into a shell to debug.
- `rustyline` 19: line input, history, `[y/N]` prompts. Only one thing owns stdin.

**Supporting libraries (by phase):**
- Phase 1: `futures-util`, `tokio-util` (CancellationToken), `anyhow`, `thiserror`, `tracing` with a log file, `secrecy`, `etcetera`, `clap` 4.6, `anstream`/`anstyle`.
- Phase 2: `ignore` 0.4 (walker), `globset` 0.4 with `literal_separator(true)`, `grep-searcher` and `grep-regex`, `toml` 1.2.
- Phase 3: `similar` 3 for diffs.
- Dev: `wiremock`, `insta`, `assert_cmd`, `predicates`, `tempfile`. Release: `cargo-deny`, `cargo-dist` 0.34.

**Gemini (MEDIUM for the default model choice):**
- Use the Interactions API, stateless, `store: false`. `POST https://generativelanguage.googleapis.com/v1beta/interactions?alt=sse`, key in the `x-goog-api-key` header (never `?key=`). `Api-Revision: 2026-05-20` header (MEDIUM).
- kode owns history, so resend every model step exactly as received, including `thought` steps and signatures.
- Proposed default `gemini-helium` (GA 2026-12-18, free tier, 1M context). Its free cap is unknown. Read real limits at AI Studio before fixing the default. Make IDs configurable.
- Do not send `temperature`, `top_p` or `top_k` (`top_k` returns 400). Do not copy `gemini-2.5-*` or `gemini-2.0-*` from tutorials.
- Price table in one file with a "valid as of" date. Gemini 3.8 Flash's price doubles on 2027-01-01. Gemini 4 cache writes cost 1.25x input from 2027-01-12.

**Groq (HIGH for the API shape):**
- Chat Completions at `https://api.groq.com/openai/v1/chat/completions`, `Authorization: Bearer`.
- Default `openai/gpt-oss-120b`. `stream: true`, `stream_options: {include_usage: true}`, explicit `max_completion_tokens`.
- Do not rely on parallel tool calls for `gpt-oss`. Do not send `logprobs`, `logit_bias`, `top_logprobs` or `messages[].name` (400).
- 413 means shrink the request. 429 `retry-after` is set. 400 `failed_generation` means a malformed tool call. Retry once, and count it toward the breaker.
- Groq retires models often. Make the ID a config value. Map `model_not_found` and `model_decommissioned` to a readable message.

**Token counting:** no local tokenizer. Estimate at 3.5 characters per token (safer than 4 for Groq's cap), then correct from the `usage` each response reports.

**Keys and environment:** read keys from environment variables, then a user config file. Never load the target repo's `.env` (`dotenvy` on the working directory is ruled out). Remove `GEMINI_API_KEY` and `GROQ_API_KEY` from every child process with `env_clear()` and an allowlist.

**Release:** `cargo-dist` generates GitHub Release archives and a `curl | sh` installer for Linux x86_64/aarch64 and macOS x86_64/arm64. Check that the crate name is free early. Commit `Cargo.lock`. `aws-lc-rs` needs a C compiler to build from source, so say that next to `cargo install`. Static musl builds are LOW confidence.

**Do not use:** `rig-core` or other agent frameworks (they own the loop), `genai` (pre-1.0, hides wire details), `serde_yaml` (deprecated), `figment`/`config`, `tiktoken-rs`/`tokenizers`, `inquire`/`dialoguer` next to `rustyline`, `ratatui` in v1, `backon`/`tokio-retry` (fallback rules differ per status), `gemini-rust`, `groq-api-rs`.

### Expected features

**Must have (table stakes), beyond PROJECT.md's Active list:**
- Interrupt and cancel. First Ctrl-C cancels the request or command, kills children (and the container), and returns to the prompt with history valid. Design it in Phase 1; retrofitting is painful.
- First-run setup: key lookup order, a missing-key message naming the variable and where to get a key, one-key-only operation, a no-Docker message, a no-git message.
- Config file: `.kode/config.toml` for rules and checks, `.kode/knowledge.md` for prose, a commented example.
- `/undo` for kode's own changes, snapshot-based. Never discard the user's uncommitted work. No auto-commits.
- Safety defaults with zero config: built-in locks for `.kode/**` and `.git/**` (not configurable off), built-in secret globs (`.env`, `.env.*` except `.env.example`, `*.pem`, `*.key`, `id_*`), scrubbed child environment.
- Trust prompt for repo-supplied check commands and mounts, asked once per repo and again when the config changes.
- Read `AGENTS.md` alongside `.kode/knowledge.md`, and report both names and sizes.
- Small items for Phase 1: line editing and paste, `/help`, `/clear` (also resets declared scope), `--version`, a step cap per request.

**Should have (differentiators, all already in PROJECT.md):**
- Rust-enforced locks with a visible block message that names the path, the pattern and the config file.
- Secrets withheld from file tools, search and the sandbox. Secret reads report "denied: secret file", not "not found".
- Declared-scope clarify gate, on by default. Approvals mean more when scope and hard blocks exist (Claude Code users approve 93% of permission prompts [O]).
- Required `after_edit` checks the model cannot skip.
- Deterministic loop breaker, plus a step cap.
- Always-visible context line, for example `11.2k / 24k (pruned: 6 old reads)`.

**Defer (v1.x or v2+):**
- Non-interactive `-p` mode (v1: exit with a message when stdin is not a terminal).
- `/init`, `/context` breakdown, manual `/compact`, batch diff approval within scope, `@file` mentions.
- TUI, saved sessions, sub-agents, self-editing, microVM, MCP (MCP only after a design that keeps locks and secrets enforced), more providers, local models.
- Anti-features to keep out of v1: "approve all" and "don't ask again" allow-lists, a model classifier for the gate or loop, MCP, plugins and hooks, a web fetch tool, auto-commit per edit, model-written compaction summaries, more providers.

**Gate behaviour (from FEATURES.md, extends PROJECT.md):**
- Reading is never gated. Ask at most three numbered questions per round, each answerable in one line, with "you decide" accepted.
- Always show the declared file list, even when the gate opens automatically.
- A scope change shows the new file and the reason, then asks.
- Keep the tool list identical in every state (prompt cache, and Groq 400s on calls to removed tools [REPORT]). Refuse at dispatch instead.

### Architecture approach

The build order and the boundaries are the most reusable part of the research. ARCHITECTURE.md has the detail.

**Major components:**
1. `ui` (plain terminal now, Ratatui later): renders events, reads input, parses `/fast` and `/cost`, asks y/N. Makes no policy decisions.
2. `agent`: turn loop, step cap, ordering. Never prints or reads stdin. Talks to the UI through a `Frontend` trait that emits events.
3. `provider`: wire formats, SSE parsing, retry and fallback, usage and cost. Adapters translate; history stays canonical.
4. `context`: append-only history, knowledge text, budget, pruning. Replaces tool-result bodies only. Never deletes or reorders messages.
5. `gate`: clarify state machine (`ReadOnly`, `Clarifying`, `Unlocked`) that mints a `WritePermit`. Only `gate.rs` can construct one.
6. `policy`: canonicalizes paths, applies locked and secret globs. Secret beats locked beats normal.
7. `workspace`: snapshot, worktree, diff, `promote()`. The only writer to the real repo.
8. `sandbox`: runs one command on the Host or in Docker. Decides nothing about whether it is allowed.
9. `checks` and `breaker`: runs `after_edit` commands the harness owns; fingerprints errors and counts attempts.

**Key patterns:**
- Gate and approvals as types. `WritePermit` is not `Clone` and is consumed by the write. `Approval` is created only by the y/N prompt, is bound to one command string, and is consumed by `run_host`. "Approve all" cannot be expressed.
- `ToolRequest::effect()` is an exhaustive `match` with no `_` arm, so a new tool does not compile until it is classified.
- One path checkpoint: every model path becomes a `CheckedPath` or a refusal. Check the lexical and resolved forms. Refuse writes through any symlink. Match globs case-insensitively.
- Canonical history with provider metadata kept opaque. `ProviderMeta` is replayed only to the provider and model that produced it.
- Worktree as the only workspace. Phase 3 edits go through the worktree too. Phase 4 adds the exec backend and mounts without changing the edit flow.
- Checks and loop breaker run in the harness. Output is appended to the tool result of the step that edited, so call/result pairing holds.

**Suggested build order (from ARCHITECTURE.md):** types and events, then provider, agent loop, gate. Then config, policy, read tools, context. Then workspace, edit tool, sandbox, checks, breaker. Host backend before Docker, because Host is the required fallback and the simpler one.

### Critical pitfalls

1. **One context budget for two providers.** A 24K budget cannot be sent to Groq's 8K-per-minute free cap. Give each provider `max_request_tokens`, output reserve and pruning threshold. Count the system prompt, `knowledge.md` and tool schemas inside the budget. Treat 413 as "shrink", never "retry". Prune to the target's budget before switching. Prevention: Phases 1 (limits as data, fake provider) and 2 (per-provider budget and pruning).

2. **Mid-turn fallback corrupts history.** Fall back only at a request boundary. Commit a response only after its terminal event. Discard partial tool calls. Never re-run a tool that has a result. Do not fall back on a 400, which is a kode bug. A daily quota switches and stays switched until reset (Gemini resets at midnight Pacific). Print a visible marker on switch. Spike a Gemini to Groq to Gemini round trip with a tool call in each leg before writing the history type.

3. **Path checks on the string the model sent.** Use one `resolve()` that is the only way to build the path type tools accept. Reject absolute paths and `..`. Resolve the nearest existing ancestor. Refuse writes through symlinks and files with link count above 1. Note `root.join(p)` replaces `root` when `p` is absolute. Prevention: Phase 2 (reads, secrets) and Phase 3 (writes, locks). Adversarial path table tests.

4. **Command-made writes and host git.** Build the lock check as a filesystem manifest (hash, type, symlink) taken before and after each command, with ignore filtering off. Run host git only with `-c core.hooksPath=/dev/null -c core.fsmonitor=false`, `--no-ext-diff --no-textconv`, and the system git by absolute path. A worktree `.git` file points at an absolute host path and must not be trusted. Without a container, this detects but cannot prevent, so the docs must say so. Prevention: Phase 4 (Phase 3 for `.git/**` write block).

5. **Secrets reach the model by a side door.** Put one `sanitize()` on the only road into the provider request. It covers search results, command output, error messages, `knowledge.md` and logs. Mask only files that exist (a mask on a missing path creates a root-owned empty file). Masks are fixed at container start. Canary test: plant a fake value in a secret file and grep every outgoing request body. Prevention: Phase 2 and Phase 4.

Also important: loop breaker that fires on normal multi-file edits (Phase 4); approval prompts that can be spoofed with escape codes and must default to No on EOF (Phase 3 and 4); Docker that works on one machine (SELinux, root-owned files, containers left after Ctrl-C; Phase 4); Rust traps (`kill_on_drop` is off by default, `tokio::io::stdin` cannot be cancelled, pipes must be drained, no `unwrap()` on network or model data; Phase 1).

## Implications for Roadmap

The four phases in PROJECT.md are settled. The research adds scope detail, one placement change, and some ordering rules. Release is a gate after Phase 4, not a numbered phase, unless the roadmapper wants one.

### Phase 1: Talk

**Rationale:** Everything else depends on streaming, tool-call parts in history, and the provider contract. The provider spike and the replay test are the riskiest unknowns, so they come first, before any file tool exists.

**Delivers:** Streaming chat in a plain terminal. `types` with tool-call parts from day one. `Frontend` trait and plain UI. `Fake` provider with scripted responses. Gemini and Groq adapters with fallback at request boundaries. Cancellation. Key lookup and first-run messages. `/cost` as an estimate, with tokens per provider. `declare_scope` as a structured tool, so questions are asked before a plan (no enforcement yet). `/help`, `/clear`, `/exit`, `--version`. Logging to a file, off by default.

**Addresses:** Streaming, interrupt, line editing, key setup, `/cost`, `/clear`, rate-limit notices, clarify questions (asked, not enforced).

**Avoids:** Pitfalls 1, 2, 3, 4 (byte-split and mid-stream fixtures), 16 (Rust scope traps: no trait until a third provider, one agent task). Keys never from the repo `.env`. Child env scrubbed.

**Must settle in Phase 1:** whether the Gemini adapter uses the Interactions API or the OpenAI-compatible endpoint (see Disagreements); the Groq real limit; Gemini's free-tier caps.

### Phase 2: Look

**Rationale:** Reads need the path checkpoint and the secret rules before the first file tool. Pruning needs real token counts, so it follows the provider work.

**Delivers:** `config.rs` (`.kode/config.toml`, `knowledge.md`, `AGENTS.md`). `policy` with built-in secret and locked globs, `globset` with `literal_separator` and case-insensitive matching, and a matcher listing that shows which files each rule currently covers. Read, list and search tools using `ignore` and `grep-searcher`, behind the same secret filter. Context with pruning per provider budget, a step cap, and `sanitize()` on outbound text.

**Uses:** `ignore`, `globset`, `grep-searcher`, `toml`, `tracing`.

**Implements:** `policy`, `context`, read tools. Built-in locks for `.kode/**` and `.git/**` are added here so Phase 3 can enforce them.

**Avoids:** Pitfalls 5 (adversarial path tests), 6 (glob table tests, fail closed on invalid patterns), 10 (canary test), 13 (pruning removes what is needed; never prune user messages, clarify answers or scope).

### Phase 3: Touch

**Rationale:** Edits need the workspace abstraction before the first edit, not in Phase 4. Writing the real repo directly would force a rewrite of edit, diff approval and lock checks.

**Delivers:** Worktree creation (`git worktree add --detach`, under the user cache directory) and seeding with the user's current tracked and untracked non-secret files, each recorded by hash. Edit tool with exact-match replace that fails if the file changed since it was read. `similar` diff, shown and approved before any write. Gate with `WritePermit`, declared-scope enforcement, lock block with a visible message. `promote()` as the only exit. Auto-unlock at most once per task. `/undo` through snapshots. `/fast` as a prefix of user input only, lasting one request.

**Addresses:** Diff approval, reliable edits, `/undo`, clarify gate, locked files, `/fast`.

**Avoids:** Pitfalls 9 (apply-back conflict on hash mismatch, never overwrite), 11 (escape control characters; show diffs exactly), 15 (gate as enum; `/fast` not parsed from file or model text; undeclared file asks, does not re-interview).

**Placement change to confirm:** ARCHITECTURE.md recommends the worktree be built in Phase 3, because it needs only git. PROJECT.md lists worktrees under Phase 4. Phase 4 keeps the command runner, mounts and Docker. The worktree itself moves to Phase 3.

### Phase 4: Run

**Rationale:** The sandbox and checks come last, because they depend on the workspace, locks, approvals and loop breaker. Host comes before Docker.

**Delivers:** `sandbox` enum with Host (per-command `[y/N]`, `env_clear()`, process-group kill) and Docker (auto-detected by a daemon check, not by the binary being present; fail closed, never fall back to Host silently). Docker flags from STACK.md, `--mount` not `-v`, labelled containers, `docker kill` on timeout. Locked paths mounted read-only as an early warning. Secret files omitted or masked. Trust prompt for repo config. `after_edit` checks run by the harness with a baseline run first. Loop breaker with fingerprints, hard caps per user turn (steps, requests, spend). Dependency and image story. Host-side manifest diff for unsandboxed commands.

**Avoids:** Pitfalls 4 and 8 (git hardening, manifest-based lock check), 9 (dependencies not mounted from host), 11 (approval display), 12 (Docker on one machine: SELinux, rootless, leftover containers, exit codes 125/126/127 are harness errors, not test failures), 14 (loop breaker: baseline, step caps, A/B oscillation), 7 (`.kode/**` untouchable; checks trusted only from user-written config).

**Done when:** the reference session in PROJECT.md runs end to end, including the blocked migration, the mypy loop stop and the context line.

### Release gate (after Phase 4)

**Delivers:** `cargo-dist` binaries and installer. Crate name check. README that leads with the Rust-enforced locks and states the limits: the Gemini data terms; unsandboxed commands can read secrets and write by absolute path; network off means dependencies need a setup path; secrets used by tests need safe test values; Windows status. `cargo-deny`. Secret scan of the repo and test fixtures (recorded responses can hold keys). A `kode doctor` check: keys, model reachable, git state, backend, check tools. A clean-machine install that follows only the README. A CI matrix that runs the guardrail tests on every OS that is claimed.

### Phase ordering rationale

- Provider and history come first because the other choices (cancellation, tool-call parts, budgets) are expensive to retrofit.
- Path policy comes before the first file tool. Adding it later means auditing every tool.
- Workspace comes before the first edit, not with the sandbox.
- Host before Docker: Host is the required fallback and the simpler one, and the unsandboxed guarantees must be tested first.
- Guardrails are each testable with the Fake provider, so "the model misbehaves" becomes a unit test.

### Research flags

**Needs deeper research during planning:**
- **Phase 1:** the provider spike (see Disagreements), replay of foreign function calls after fallback, real free-tier limits from live accounts, cross-provider streaming fixtures.
- **Phase 4:** Docker, Podman and Docker Desktop detection; rootless ID mapping; SELinux behaviour with `:z` labels and `/dev/null` masks; dependency setup with network off; how checks run unsandboxed (see Open Decisions); apply-back design.
- **Phase 3 (light):** workspace seeding (untracked files, hash records), and whether to use `cap-std` or hand-written resolution for path checks.

**Standard patterns (skip research-phase):**
- **Phase 2:** `ignore`, `globset`, `grep-searcher`, TOML config, context pruning rules. Well documented; the adversarial tests carry the risk.
- **Release:** `cargo-dist` and `cargo-deny` are documented. MacOS signing was not researched; treat it as a gap.

## Where the Research Disagrees

Each row lists both positions and a way to settle it. Nothing here was silently resolved.

| Topic | Position A | Position B | How to settle |
|-------|------------|------------|---------------|
| Gemini API surface | STACK: Interactions API, stateless, with a separate hand-written Groq client. Google calls Interactions the recommended API. | ARCHITECTURE: one streaming Chat Completions adapter for both, via Gemini's OpenAI-compatible endpoint, with a native `generateContent` adapter only if signatures, usage or streaming tools misbehave. ARCHITECTURE also says it did not check how Interactions treats tool history from another model. | Phase 1 spike. Test a round trip Gemini to Groq to Gemini with a tool call in each leg, on both the compat endpoint and Interactions. Pick the one that keeps signatures, usage fields and streamed tool calls intact. The `Provider` enum shape works with either. |
| Groq limit | STACK, PITFALLS, FEATURES, ARCHITECTURE: the 8K TPM figures are binding for the free tier. | Groq's models page lists 250K TPM for Developer. The rate-limit page labels its table "Developer plan". | Read the real limit from the account page and response headers (`x-ratelimit-*-tokens` is per minute). Build with 8K as the default assumption until confirmed. |
| Lock check on commands | STACK: `git status --porcelain=v1 -z --untracked-files=all --ignored`. | PITFALLS (tested): `git status` misses ignored, `assume-unchanged` and `info/exclude` files. Use a filesystem manifest. | Use PITFALLS' manifest approach for enforcement. Git may still be used for display and worktree operations with hardened flags. |
| Apply-back | STACK: `git diff --cached --binary`, then `git apply --check`, then `git apply`. ARCHITECTURE: `git diff --binary base new \| git apply`. | PITFALLS: copy approved regular files yourself, check each file's recorded hash first, and stop on mismatch. | Take PITFALLS' hash check for safety. Both git routes can carry the content. |
| Loop breaker "edit" | ARCHITECTURE: after each model step that changed files. | FEATURES: per edit batch, and count a repeat only when the model attempted a fix. PITFALLS: same as FEATURES, plus a baseline run. | Adopt all three together: checks run per model step that changed files; a repeat counts only after a fix attempt; a baseline run is subtracted. Still needs a user decision (see below). |
| Worktree phase | PROJECT.md: worktree listed under Run (Phase 4). | ARCHITECTURE: build the worktree in Phase 3, since it needs only git. | Move worktree creation and `promote()` to Phase 3. Keep Docker, mounts and the command runner in Phase 4. |
| Gate in Phase 1 | PROJECT.md: Phase 1 asks questions, Phase 3 gates edits. | ARCHITECTURE: build `declare_scope` and the gate state machine in Phase 1. | Build the structured `declare_scope` tool in Phase 1 (so questions are asked through a tool, not prose). Enforce in Phase 3. |
| Auto-unlock | PROJECT.md: "one file and no questions unlocks edits". | ARCHITECTURE: a re-locked model can declare the next single file and unlock again, bypassing the gate one file at a time. | Auto-unlock at most once per user task. Later expansions always ask. |
| Token estimate | ARCHITECTURE: about 4 characters per token. | STACK: 3.5, to stay safe under Groq's cap. | Use 3.5 until corrected by reported usage. |
| Gemini data terms | STACK (HIGH): free tier may be used to improve products, EEA/UK/Swiss restricted to paid. | FEATURES: "not verified this session". | Keep the claim, cite the terms page, and check the wording before the README is written. |
| Mid-session secrets | PITFALLS: masks are fixed at container start, so a secret created later is not covered. | ARCHITECTURE: omit secrets from the worktree entirely with a temporary index. | Omit by default. Masking is a fallback for secrets that appear in the worktree some other way. |

## Open Decisions for the User

These need an answer during requirements or phase discussion. The research's recommendation is in brackets.

1. **Does `/fast` also skip declared-scope enforcement?** [Yes, for that one task. Locks, secrets, required checks and command approval still apply, as PROJECT.md says. Scope is not in PROJECT.md's list of things `/fast` never skips, so this must be decided explicitly.]
2. **Are harness-run checks subject to `[y/N]` without Docker?** [Yes. A cloned repo's config is untrusted, and checks run model-edited code (`conftest.py`, `build.rs`, mypy plugins, `package.json` scripts). Without a container this is the only protection, so "required checks" and "unsandboxed" conflict unless this is decided.]
3. **What does the gate do for a multi-file task with no questions?** [Show the file list and ask `proceed? [y/N]` once. Scope expires at the next user request. Undeclared files ask `add <file> to scope? [y/N]`, not a new interview. Answers already given are kept.]
4. **What counts as an "edit" for `after_edit`?** [Per model step that changed files. Run checks once per step, not per file call. Count a loop-breaker repeat only after a fix attempt.]
5. **Windows support in v1?** [Leave it out of v1 and say so. Shell execution, `/dev/null` masks and `--user` all differ. macOS only if the guardrail tests run on macOS in CI. Linux is the tested baseline.]
6. **Per-provider context budgets given Groq's free limit?** [Yes, as config with defaults. Groq default assumes the 8K cap until verified. Document that the fallback is unusable for long sessions on a free key, or that it needs a paid Groq tier.]
7. **Which Gemini model is the default?** [`gemini-helium` as proposed, but only after its real free caps are read in AI Studio. If caps are too small, `gemini-3.5-flash-lite` has a higher free cap (LOW).]
8. **Does the Gemini adapter use Interactions or the compat endpoint?** [Decided by the Phase 1 spike. See Disagreements.]

Settled by the user, not open: declared-scope clarify gate; locks through both read-only mounts and the worktree diff check; secrets omitted or masked, never read-only; sandbox optional with Docker auto-detected by default; unsandboxed commands approved one at a time, with no persistent "approve all" or `/fast` path; v1 is Phases 1 to 4 in a plain terminal; no LLM classifier for the gate.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM-HIGH | Crate versions compiled and tested together. Groq API shape and Gemini Interactions behaviour are from official docs. The default Gemini model choice, free caps and the 413 behaviour are MEDIUM or LOW. |
| Features | MEDIUM | Built from web search and public docs, with no HIGH claims. User-reaction evidence comes from issues and blogs, not surveys. Gemini data terms not verified in this source. |
| Architecture | MEDIUM-HIGH | Existing agents' structure read from shallow source clones (HIGH). Git recipes run locally (HIGH). Provider replay and container mounts not run against live services (MEDIUM to LOW). |
| Pitfalls | MEDIUM-HIGH | Git behaviour and Docker behaviour tested locally on Linux with git 2.56.1 and Docker 29.10.2 (HIGH). Provider limits and API behaviour from docs and reports (MEDIUM). Podman, rootless Docker, SELinux enforcement and Docker Desktop not tested. |

**Overall confidence:** MEDIUM. The design is well supported. The numbers that drive the fallback and the cost display are the weakest part.

### Gaps to Address

- **Real free-tier limits for Gemini and Groq.** The most urgent gap. Read them from AI Studio and the Groq console before Phase 1 planning is final. Store them as data with a date.
- **Interactions replay after fallback.** Whether Interactions accepts `function_call` steps from Groq with no `thought` step, and whether it accepts a replay with a pruned `function_result`. Spike in Phase 1 and Phase 2. Fallback: flatten foreign turns to plain text, or use `generateContent` with the dummy signature `skip_thought_signature_validator`.
- **Live 413 behaviour.** Whether `max_completion_tokens` and cached tokens count toward Groq's 8K. Check with a live call.
- **Docker on SELinux, Podman, rootless and Docker Desktop.** Not tested. Test on the Fedora host early, since the project's own machine is Fedora family, and on at least one non-Linux setup before claiming it.
- **Dependencies with network off.** The user needs a setup path: an approved setup step with network, writing to named volumes, source mounted read-only, secrets absent. Install scripts are arbitrary code. Design in Phase 4 planning.
- **Test values for masked secrets.** Tests that need secret values fail in the sandbox. The README needs a documented way to supply safe test values.
- **Unsandboxed protection.** Detects but cannot prevent writes by absolute path or reads of secrets. The manifest check and `[y/N]` are the only protection. The docs must state this plainly.
- **Native path resolution versus `cap-std`.** Not decided. Both are viable; pick in Phase 2 planning.
- **Package and binary names.** Not checked. Check crates.io and the GitHub name before the README is written.
- **macOS signing and distribution.** Not researched in depth.
- **Recorded fixtures.** Live-call fixtures can contain keys. Scan fixtures before the first public push.

## Sources

### Primary (HIGH confidence)
- Gemini API docs (aistudio.google.com/docs): interactions-overview, streaming, function-calling, thinking, thought signatures, API errors, models, pricing, rate limits, changelog, tokens, API keys, terms. Read directly for STACK.md.
- Groq console docs: rate limits, models, deprecations, tool use, reasoning, prompt caching, errors, OpenAI compatibility. Read directly for STACK.md.
- crates.io API for crate versions. Compiled and tested scratch crate (STACK.md).
- Local tests on git 2.56.1 and Docker 29.10.2 (PITFALLS.md, ARCHITECTURE.md recipe).
- `git-worktree` and Docker bind-mount documentation.

### Secondary (MEDIUM confidence)
- Shallow source reads of openai/codex, google-gemini/gemini-cli, Aider-AI/aider, sst/opencode, aaif-goose/goose at pinned commits (ARCHITECTURE.md).
- Vendor documentation of Claude Code, Codex, Gemini CLI, Aider, OpenCode, Goose (permissions, checkpointing, lint and test, modes) (FEATURES.md).
- Gemini thought-signature and OpenAI-compatibility docs (ARCHITECTURE.md, PITFALLS.md).
- Arxiv 2508.21433 on context management in agent loops (PITFALLS.md, Pitfall 13).

### Tertiary (LOW confidence, needs validation)
- Third-party Groq pricing and free-tier change write-up (14 December 2026); Groq 413 explanations and community reports.
- Third-party Gemini free-tier readings (October 2026).
- Search-derived community reports: GitHub issues and forum posts about MALFORMED_FUNCTION_CALL, Groq tool-call errors, Gemini CLI loop and approval bypasses, CVE write-ups for other agents.

---
*Research completed: 2026-12-22*
*Ready for roadmap: yes, with the eight open decisions and the Interactions spike as inputs*
