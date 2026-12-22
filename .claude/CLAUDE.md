<!-- GSD:project-start source:PROJECT.md -->

## Project

**kode**

kode (कोडे, Marathi: a puzzle) is an open-source coding agent for the terminal, written in Rust, for developers who find off-the-shelf agents overeager, bloated and hard to constrain. It asks before it plans, follows the repo's written rules, and runs inside deterministic guardrails: the model proposes, and Rust code decides.

**Core Value:** The harness, not the model, enforces the rules: clarify before editing, never write locked files, never expose secret files, always run the required checks, and stop when stuck.

### Constraints

- **Tech stack**: Rust — chosen to learn it, but shipping a good tool takes priority over the learning goal
- **Models**: Gemini, then Groq, then Cerebras, using the user's own API keys
- **Determinism**: Guardrails live in Rust code, never in prompts alone
- **Compatibility**: Must work without Docker, since a public v1 depends on fast first-time setup
- **Generality**: Checks are commands configured per repo, so kode works with any language (assumed; ruff and mypy are only the example)
- **Security**: API keys and secret files must never be committed, logged or sent to a model

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

- **HIGH:** read directly from the primary source (crates.io API, Google or Groq docs), or compiled and tested.
- **MEDIUM:** primary source that is ambiguous, or well-established practice not re-checked today.
- **LOW:** third-party blogs, inference, or untested. Verify before relying on it.

## Read first: four findings that affect the roadmap

| # | Finding | Effect | Confidence |
|---|---------|--------|------------|
| 1 | Groq free plan allows **8,000 tokens per minute** for `gpt-oss-120b`, `gpt-oss-20b` and `qwen3.8-27b`, plus 10 requests/min and 100 requests/day. A single request over 8K is rejected (413). | "Fall back to Groq" does not work on a free key once context passes about 6K input tokens. The reference session shows 11.2k of 24k. kode needs a **per-provider context budget** and must compact history before falling back, or tell the user Groq needs the paid Developer tier. | HIGH for limits, MEDIUM for the 413 behaviour |
| 2 | Gemini's free tier lets Google **use prompts and replies to improve products, with human review**. The terms also say API clients offered to users in the EEA, UK or Switzerland may use **only Paid Services**. | A public coding agent sends source code. The README must say both things plainly. | HIGH |
| 3 | Gemini free-tier request caps are small and no longer published. One October 2026 reading: 3.8 Flash 5 requests/min and **20/day**; 3.5 Flash-Lite 15/min and 500/day. | An agent loop makes many requests per task. Fallback may fire constantly. Model IDs must be configurable. | LOW |
| 4 | Paid list price for the free-tier-eligible flagship models is $1.50 input and $7.50 output per 1M tokens. | One 11K-token request costs about 1.7 cents at list price. The reference session's "fraction of a cent" is unlikely unless the run is on the free tier (actual charge zero) or mostly Groq. Label `/cost` as "estimate at list price". | HIGH for prices |

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended | Conf. |
|------------|---------|---------|-----------------|-------|
| Rust, edition 2024 | 1.100 local; set `rust-version = "1.96"` | Language | `grep-searcher` needs 1.96. Already set up. | HIGH |
| `tokio` | 1.55 | Async runtime | Required by `reqwest`. Also gives processes, timers and Ctrl-C. | HIGH |
| `reqwest` | 0.13.5 | HTTPS to both APIs | The standard client. Rustls is the default TLS in 0.13, so no OpenSSL dependency. | HIGH (compiled) |
| `sse-stream` | 0.3.0 | Parse streamed (SSE) replies | Turns `bytes_stream()` into events in three lines. Maintained (2026-09 release). Works with `reqwest` 0.13. | HIGH (compiled and tested) |
| `serde` + `serde_json` | 1.0 | JSON | Standard. Keeps provider state as raw `Value` so it can be echoed back untouched. | HIGH |
| **Hand-written provider clients** | n/a | Gemini and Groq | Two endpoints. kode needs exact control of thought signatures, usage fields, 429 handling and history pruning. | HIGH |
| `git` CLI via `tokio::process` | system git | Worktrees and diff check | Behaves exactly like the user's git. Every command can be copied into a shell to debug. | MEDIUM |
| `docker` CLI via `tokio::process` | Docker 29 locally | Sandbox | A handful of `docker run` flags cover the need. Also leaves Podman possible. | MEDIUM |
| `rustyline` | 19.0 | Line input, history, Ctrl-C/Ctrl-D | Small, documented, synchronous. Enough for a plain terminal. | HIGH |

### Supporting Libraries

| Library | Version | Purpose | Phase | Notes | Conf. |
|---------|---------|---------|-------|-------|-------|
| `futures-util` | 0.3 | `StreamExt::next` on the event stream | 1 | | HIGH |
| `tokio-util` | 0.7 | `CancellationToken` to stop a reply or command | 1 | | HIGH |
| `anyhow` | 1.0 | Errors in the binary and agent loop | 1 | Add `.context("...")` everywhere | HIGH |
| `thiserror` | 2.0 | Typed errors the code branches on | 1 | `ProviderError::{RateLimited, TooLarge, Auth, ...}` | HIGH |
| `tracing` + `tracing-subscriber` | 0.1 / 0.3 (`env-filter`) | Debug log | 1 | Write to a file, never to the chat terminal | HIGH |
| `secrecy` | 0.10 | API keys that do not print in `Debug` | 1 | | HIGH |
| `etcetera` | 0.11 | Find the user config directory | 1 | | HIGH |
| `clap` | 4.6 (`derive`) | `--version`, `--help`, `--model` | 1 | Keep flags few. `/cost` and `/fast` are parsed by hand. | HIGH |
| `anstream` + `anstyle` | 1.0 | Colour that respects pipes and `NO_COLOR` | 1 | Already pulled in by `clap` | HIGH |
| `ignore` | 0.4.35 | Walk files, honour `.gitignore` | 2 | ripgrep's walker | HIGH |
| `globset` | 0.4.22 | Locked and secret patterns | 2, 3 | Set `literal_separator(true)` | HIGH |
| `grep-searcher` + `grep-regex` | 0.1.18 / 0.1.15 | Search tool | 2 | ripgrep's engine, detects binary files | HIGH |
| `toml` | 1.2 | `.kode/config.toml` and user config | 2 | With `serde` derive and `deny_unknown_fields` | HIGH |
| `similar` | 3.3 | Diffs for approval | 3 | `TextDiff::from_lines(a, b).unified_diff()` | HIGH (compiled) |

### Development Tools

| Tool | Version | Purpose | Notes |
|------|---------|---------|-------|
| `wiremock` | 0.6.5 | Fake Gemini/Groq server | Make both base URLs configurable so tests can point at it. Tested with SSE bodies. |
| `insta` | 1.49 | Snapshot request JSON, diffs, messages | Best guard against accidental request-shape changes |
| `assert_cmd` + `predicates` | 2.2 / 3.1 | Run the built binary | |
| `tempfile` | 3.27 | Throwaway git repos in tests | |
| `clippy`, `rustfmt` | toolchain | Lint, format | Run in CI from day one |
| `cargo-deny` | 0.22 | Licences and advisories | Before first public release |
| `dist` (crate `cargo-dist`) | 0.34.0 | GitHub Release binaries and installers | Repo active 2026-12-21 |

## Installation

# Phase 1

# Phase 2

# Phase 3

# Dev

## Gemini API

### Which API: Interactions, with `store: false`

| Item | Value |
|------|-------|
| Endpoint | `POST https://generativelanguage.googleapis.com/v1beta/interactions?alt=sse` |
| Auth | header `x-goog-api-key` (never the `?key=` query form, which leaks into logs) |
| Schema pin | header `Api-Revision: 2026-05-20`, as in the official REST samples (MEDIUM) |
| Body | `model`, `input` (array of steps), `system_instruction`, `tools`, `generation_config`, `stream: true`, `store: false` |
| Tool format | `{"type":"function","name","description","parameters"}` |
| Tool result | `{"type":"function_result","name","call_id","result":[{"type":"text","text"}]}` |

### Streaming events

- Text: `delta.type == "text"`.
- Tool call: `step.start` gives `id` and `name`; `arguments_delta` strings are concatenated per step `index` and parsed only at `step.stop`.
- Thinking: a `thought` step whose signature arrives as a `thought_signature` delta.
- Ignore unknown event and delta types instead of failing.
- Handle statuses `requires_action`, `completed`, `incomplete` (hit max tokens), `failed` and `requires_continuation`.

### State that must be echoed back

### Models and prices (per 1M tokens, standard paid tier)

| Model ID | Free tier | Input / output / cached | Use |
|----------|-----------|-------------------------|-----|
| `gemini-helium` | Yes | $1.50 / $7.50 / $0.075 | **Proposed default.** GA 2026-12-18, newest free model, 1M context |
| `gemini-4-hydrogen` | Yes | $1.50 / $7.50 / $0.075 | Superseded by Helium |
| `gemini-3.8-flash` | Yes | $0.75 / $3.75 until 2026-12-31, then $1.50 / $7.50 | Older, steadier alternative |
| `gemini-3.5-flash-lite` | Yes | $0.30 / $2.50 / $0.03 | Cheap option, higher free cap (LOW) |
| `gemini-4-neon`, `gemini-4-carbon` | **No** | $3 / $15 and $4 / $20 | Paid users only |
- `generation_config.thinking_level`: `minimal`, `low`, `medium`, `high` (Helium default), `xhigh`. Thought tokens are billed as output. Start at `medium`.
- Do not send `temperature`, `top_p` or `top_k`. `top_k` returns 400 and the others are ignored.
- Do not copy `gemini-2.5-*` or `gemini-2.0-*` from tutorials. They are deprecated, rerouted or shut down.

### Usage fields

### Errors and rate limits

| HTTP | `code` | kode should |
|------|--------|-------------|
| 429 | `rate_limit_exceeded`, `too_many_requests` | Fall back to Groq, retry Gemini after a cooldown |
| 429 | `quota_exceeded` (daily) | Fall back and stay there. Daily quota resets at midnight Pacific. |
| 503 / 500 / 504 | `service_unavailable`, `api_error`, `deadline_exceeded` | One retry, then fall back |
| 400 | `invalid_request` | Bug. Show it, do not retry. |
| 401 / 403 / 402 / 404 | auth, permission, billing, model | Show a clear setup message, do not retry |

## GroqCloud API

| Item | Value |
|------|-------|
| Endpoint | `POST https://api.groq.com/openai/v1/chat/completions` (OpenAI shape) |
| Auth | `Authorization: Bearer $GROQ_API_KEY` |
| Default model | `openai/gpt-oss-120b` (production, 131K window, $0.33 / $0.71, cached about half) |
| Smaller | `openai/gpt-oss-20b` ($0.17 / $0.36) |
| Alternative | `qwen/qwen3.8-27b` (parallel tool calls, but preview and $0.80 / $4.00) |
- `stream: true`, `stream_options: {"include_usage": true}`
- `max_completion_tokens` set explicitly and small (`max_tokens` is deprecated)
- `reasoning_effort: "low"` or `"medium"`, `include_reasoning: false`
- Do not rely on parallel tool calls: `gpt-oss` does not support them
- Do not send `logprobs`, `logit_bias`, `top_logprobs` or `messages[].name` (400)

| HTTP | Meaning | kode should |
|------|---------|-------------|
| 429 | Over a rate limit. `retry-after` (seconds) is set. | Wait if short, otherwise report |
| 413 | This single request is too big | Compact history and retry. Waiting will not help. |
| 400 with `failed_generation` | Model produced a bad tool call | Retry once; counts toward the loop breaker |
| 498, 500, 502, 503 | Capacity or server error | One retry |

## How to put the two providers together

## Local components

### Terminal

- `rustyline` for the prompt **and** the `[y/N]` approvals, so only one thing owns stdin. Its call blocks; that is fine between turns.
- `tokio::signal::ctrl_c()` to cancel a streaming reply or a running command.
- Strip control characters (except `\n` and `\t`) from model text, file contents and command output before printing. Otherwise escape codes can rewrite an approval prompt.
- Print model Markdown as plain text in v1.

### File tools and search

### Git worktree

- Create: `git worktree add --detach <path> <commit>`. Use `git stash create` as the commit to carry over uncommitted **tracked** changes; copy untracked files separately, skipping secrets.
- Check: `git status --porcelain=v1 -z --untracked-files=all --ignored`, so new or ignored files under locked paths are seen. Parse `-z` output only.
- Apply back: `git diff --cached --binary --no-renames` after `git add -A`, then `git apply --check`, then `git apply`.
- The container can write inside the worktree, so treat it as hostile when running git on the host: `-c core.hooksPath=/dev/null -c core.fsmonitor=false`, `--no-ext-diff --no-textconv`, and mount the worktree's `.git` file read-only. (MEDIUM)

### Docker

- Detect with `docker version --format '{{.Server.Version}}'`, which fails when the daemon is down even if the client exists.
- On timeout, run `docker kill kode-<id>`. Killing the `docker run` process does not reliably stop the container.
- SELinux systems (Fedora, RHEL) block bind mounts without a `:z` label or `--security-opt label=disable`. Test on such a host.
- Rootless Docker and Podman map user IDs differently. Test them or list them as unsupported.
- Pull the image as a separate, visible step.

### Config and keys

- TOML: repo settings in `.kode/config.toml` (checks, locked, secret, image), user settings in the user config directory. Add `.kode/**` to the built-in locked list so the model cannot change its own rules.
- A repo's config supplies commands to run, so it is untrusted input. Run checks under the same sandbox or approval rules as other commands.
- Read keys from environment variables, then the user config file. **Do not load the target repo's `.env`**: it holds that project's secrets. The `.env` in kode's own repo is a development convenience, so export it from the shell.
- Remove `GEMINI_API_KEY` and `GROQ_API_KEY` from the environment of every child process (`Command::env_remove`).

### Token counting

### Logging and testing

- `anyhow` at the edges, `thiserror` where code matches on the error. No `unwrap()` on anything from the network or the model.
- Log to a file, off unless enabled. Never log headers, keys or secret file contents.
- `reqwest`: set `connect_timeout` and `read_timeout`. A total `timeout` would cut long streams.
- Test the agent loop with the `Fake` provider, and the wire format with `wiremock` plus recorded streams. No test should need a real key.

## Release and install

- `dist init` generates CI that builds GitHub Release archives and a `curl | sh` installer. Targets: Linux x86_64 and aarch64, macOS x86_64 and arm64. Homebrew later.
- Publishing to crates.io gives `cargo install` and `cargo binstall`. Check the crate name is free early.
- Try a release candidate on a clean machine. Static musl builds with `aws-lc-rs` need checking (LOW).
- Windows: leave out of v1 unless wanted. Shell execution, `/dev/null` masks and `--user` all differ. This is a scope call for the owner.

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Hand-written clients | `genai` 0.7.7 (has Gemini Interactions and Groq adapters) | If kode grows to many providers. Today it is pre-1.0 with breaking changes and hides wire details kode needs. |
| Hand-written clients | One OpenAI-shaped client for both, using Gemini's `/v1beta/openai/` endpoint | If two clients prove too much work. Less code, but signatures hide in extension fields and Google steers non-OpenAI users to the native API. |
| Interactions API | `generateContent` | If the replay spike fails. More examples online, documented dummy signature. |
| `sse-stream` | `eventsource-stream` 0.2.3 | Also works and is widely used, but last released in 2022. |
| `rustyline` | `reedline` 0.54 | If multiline editing and completion menus matter before the TUI. |
| `git` CLI | `git2` 0.22, `gix` 0.91 | If process start-up cost ever shows up. |
| `docker` CLI | `bollard` 0.22 | If you need the Docker HTTP API, such as streaming events from many containers. |
| `similar` | `imara-diff` 0.2 | Very large diffs where speed matters. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `rig-core` and similar agent frameworks | They own the agent loop. kode's value is that its own code controls the loop. | Your own loop |
| `reqwest-eventsource` 0.6 | Tied to `reqwest` 0.12, idle since 2024, and auto-reconnect can resend a paid POST | `sse-stream` |
| `serde_yaml` | Marked deprecated by its author | `toml` |
| `figment`, `config` | Layering machinery you do not need | `toml` + `serde` |
| `tiktoken-rs`, `tokenizers` for budgeting | Wrong tokenizer for Gemini, extra weight | Estimate plus reported usage |
| `inquire` / `dialoguer` next to `rustyline` | Two input libraries fighting over the terminal | `rustyline` |
| `ratatui` in v1 | Out of scope | Event channel now, TUI later |
| `backon` / `tokio-retry` | Fallback rules differ per status; a generic retry wrapper hides them | A short `match` |
| `dotenvy` on the working directory | Imports the target project's secrets | Env vars and user config |
| `gemini-rust`, `groq-api-rs` | Small community crates; `groq-api-rs` last released 2024 | Hand-written client |

## Version Compatibility

| Package | Compatible With | Notes |
|---------|-----------------|-------|
| `reqwest` 0.13 | `sse-stream` 0.3 | Use `SseByteStream::new(response.bytes_stream())`. `from_bytes_stream` belongs to the other type, `SseStream`. |
| `reqwest` 0.13 | tutorials written for 0.12 | TLS feature is now `rustls` (was `rustls-tls`); `query` and `form` are opt-in features |
| `similar` 3.x | tutorials written for 2.x | Read the 2.7 to 3.0 upgrade guide. `insta` still pulls 2.7 for tests, which is harmless. |
| `grep-searcher` 0.1.18 | Rust 1.96+ | Sets the minimum Rust version |

## Open items

## Sources

- Gemini (now at `aistudio.google.com/docs/`): [interactions-overview](https://aistudio.google.com/docs/interactions-overview), [streaming](https://aistudio.google.com/docs/streaming), [function-calling](https://aistudio.google.com/docs/function-calling), [thinking](https://aistudio.google.com/docs/thinking), [thought signatures (generateContent)](https://aistudio.google.com/docs/thought-signatures?generate-content=true), [API errors](https://aistudio.google.com/docs/api-errors), [models](https://aistudio.google.com/docs/models), [pricing](https://aistudio.google.com/docs/pricing), [rate limits](https://aistudio.google.com/docs/rate-limits), [changelog](https://aistudio.google.com/docs/changelog), [tokens](https://aistudio.google.com/docs/tokens), [API keys](https://aistudio.google.com/docs/api-key), [terms](https://aistudio.google.com/terms)
- Groq: [rate limits](https://console.groq.com/docs/rate-limits), [models](https://console.groq.com/docs/models), [deprecations](https://console.groq.com/docs/deprecations), [tool use](https://console.groq.com/docs/tool-use), [reasoning](https://console.groq.com/docs/reasoning), [prompt caching](https://console.groq.com/docs/prompt-caching), [errors](https://console.groq.com/docs/errors), [OpenAI compatibility](https://console.groq.com/docs/openai)
- [crates.io API](https://crates.io) for every version; crate source for `sse-stream`; a compiled and tested scratch crate
- [Groq free tier change, 14 December 2026](https://klymentiev.com/blog/groq-pricing)
- [Groq 413 behaviour](https://inferenceapis.com/reference/errors/groq-413-request-too-large)
- [Gemini free-tier limits read in AI Studio, October 2026](https://imisofts.com/blog/gemini-api-free-tier-limits/)

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
