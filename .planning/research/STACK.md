# Stack Research

**Domain:** Terminal AI coding agent in Rust (Gemini primary, GroqCloud fallback)
**Researched:** 2026-12-22
**Confidence:** HIGH for crates and API shapes, LOW for free-tier quotas and cross-provider replay

**What the confidence levels mean here**
- **HIGH:** read directly from the primary source (crates.io API, Google or Groq docs), or compiled and tested.
- **MEDIUM:** primary source that is ambiguous, or well-established practice not re-checked today.
- **LOW:** third-party blogs, inference, or untested. Verify before relying on it.

The GSD `classify-confidence` seam rates every web fetch as LOW. The levels below are assigned by the evidence rules above instead.

## Read first: four findings that affect the roadmap

| # | Finding | Effect | Confidence |
|---|---------|--------|------------|
| 1 | Groq free plan allows **8,000 tokens per minute** for `gpt-oss-120b`, `gpt-oss-20b` and `qwen3.8-27b`, plus 10 requests/min and 100 requests/day. A single request over 8K is rejected (413). | "Fall back to Groq" does not work on a free key once context passes about 6K input tokens. The reference session shows 11.2k of 24k. kode needs a **per-provider context budget** and must compact history before falling back, or tell the user Groq needs the paid Developer tier. | HIGH for limits, MEDIUM for the 413 behaviour |
| 2 | Gemini's free tier lets Google **use prompts and replies to improve products, with human review**. The terms also say API clients offered to users in the EEA, UK or Switzerland may use **only Paid Services**. | A public coding agent sends source code. The README must say both things plainly. | HIGH |
| 3 | Gemini free-tier request caps are small and no longer published. One October 2026 reading: 3.8 Flash 5 requests/min and **20/day**; 3.5 Flash-Lite 15/min and 500/day. | An agent loop makes many requests per task. Fallback may fire constantly. Model IDs must be configurable. | LOW |
| 4 | Paid list price for the free-tier-eligible flagship models is $1.50 input and $7.50 output per 1M tokens. | One 11K-token request costs about 1.7 cents at list price. The reference session's "fraction of a cent" is unlikely unless the run is on the free tier (actual charge zero) or mostly Groq. Label `/cost` as "estimate at list price". | HIGH for prices |

Finding 1 does not reopen the "Gemini then Groq" decision. It changes how the fallback has to be built.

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

This exact set was compiled and tested together in a scratch crate on Rust 1.100.

```bash
# Phase 1
cargo add tokio@1.55 -F rt-multi-thread,macros,process,signal,sync,time,fs,io-util
cargo add reqwest@0.13 --no-default-features -F rustls,http2,system-proxy,json,stream
cargo add sse-stream@0.3 futures-util@0.3 tokio-util@0.7
cargo add serde@1 -F derive
cargo add serde_json@1 anyhow@1 thiserror@2 secrecy@0.10 etcetera@0.11
cargo add tracing@0.1
cargo add tracing-subscriber@0.3 -F env-filter
cargo add clap@4.6 -F derive
cargo add rustyline@19 anstream@1 anstyle@1

# Phase 2
cargo add ignore@0.4 globset@0.4 grep-searcher@0.1 grep-regex@0.1 toml@1.2

# Phase 3
cargo add similar@3

# Dev
cargo add --dev wiremock@0.6 insta@1 assert_cmd@2 predicates@3 tempfile@3
```

Commit `Cargo.lock`. `rustls` here uses `aws-lc-rs`, so building from source needs a C compiler. Say so next to `cargo install` in the README.

## Gemini API

### Which API: Interactions, with `store: false`

Google calls the **Interactions API** the recommended interface (GA June 2026) and `generateContent` legacy but still supported. Use Interactions, stateless. kode must own the history anyway, because it prunes old file reads and replays turns to Groq. `store: false` also stops Google retaining the interaction. **HIGH**

| Item | Value |
|------|-------|
| Endpoint | `POST https://generativelanguage.googleapis.com/v1beta/interactions?alt=sse` |
| Auth | header `x-goog-api-key` (never the `?key=` query form, which leaks into logs) |
| Schema pin | header `Api-Revision: 2026-05-20`, as in the official REST samples (MEDIUM) |
| Body | `model`, `input` (array of steps), `system_instruction`, `tools`, `generation_config`, `stream: true`, `store: false` |
| Tool format | `{"type":"function","name","description","parameters"}` |
| Tool result | `{"type":"function_result","name","call_id","result":[{"type":"text","text"}]}` |

`system_instruction`, `tools` and `generation_config` go on every request.

### Streaming events

`interaction.created`, then per step `step.start` → `step.delta` → `step.stop`, then `interaction.completed` (carries `usage`), then `data: [DONE]`. An `error` event can arrive mid-stream. **HIGH**

- Text: `delta.type == "text"`.
- Tool call: `step.start` gives `id` and `name`; `arguments_delta` strings are concatenated per step `index` and parsed only at `step.stop`.
- Thinking: a `thought` step whose signature arrives as a `thought_signature` delta.
- Ignore unknown event and delta types instead of failing.
- Handle statuses `requires_action`, `completed`, `incomplete` (hit max tokens), `failed` and `requires_continuation`.

### State that must be echoed back

In stateless mode, resend **every model step exactly as received**, `thought` steps and their `signature` included. The docs require this; a 400 on omission is confirmed for `generateContent` and expected here (MEDIUM). Store them as `serde_json::Value` and never edit them. Parallel calls need one `function_result` per `function_call`. **HIGH**

With streaming you must rebuild each step from its deltas. Test this rebuild against recorded real responses.

If `generateContent` is ever used instead: each `functionCall` part carries `thoughtSignature` (only the first one when calls are parallel), it is mandatory for Gemini 3 and 4, and history from another model can use the documented dummy value `"skip_thought_signature_validator"`.

### Models and prices (per 1M tokens, standard paid tier)

| Model ID | Free tier | Input / output / cached | Use |
|----------|-----------|-------------------------|-----|
| `gemini-helium` | Yes | $1.50 / $7.50 / $0.075 | **Proposed default.** GA 2026-12-18, newest free model, 1M context |
| `gemini-4-hydrogen` | Yes | $1.50 / $7.50 / $0.075 | Superseded by Helium |
| `gemini-3.8-flash` | Yes | $0.75 / $3.75 until 2026-12-31, then $1.50 / $7.50 | Older, steadier alternative |
| `gemini-3.5-flash-lite` | Yes | $0.30 / $2.50 / $0.03 | Cheap option, higher free cap (LOW) |
| `gemini-4-neon`, `gemini-4-carbon` | **No** | $3 / $15 and $4 / $20 | Paid users only |

Prices and availability: **HIGH**. Choice of default: **MEDIUM**. Helium is four days old and its free cap is unknown. Read your own limits at `aistudio.google.com/rate-limit` before fixing the default.

- `generation_config.thinking_level`: `minimal`, `low`, `medium`, `high` (Helium default), `xhigh`. Thought tokens are billed as output. Start at `medium`.
- Do not send `temperature`, `top_p` or `top_k`. `top_k` returns 400 and the others are ignored.
- Do not copy `gemini-2.5-*` or `gemini-2.0-*` from tutorials. They are deprecated, rerouted or shut down.

### Usage fields

`total_input_tokens`, `total_cached_tokens` (part of input), `total_output_tokens`, `total_thought_tokens` (**not** included in output), `total_tokens`.

`cost = (input - cached) * in_price + cached * cache_price + (output + thought) * out_price`

Keep the price table in one file with a "valid as of" date. 3.8 Flash doubles on 2027-01-01, and Gemini 4 cache writes start costing 1.25x input on 2027-01-12.

### Errors and rate limits

Interactions errors are `{"error":{"code":"...","message":"..."}}`.

| HTTP | `code` | kode should |
|------|--------|-------------|
| 429 | `rate_limit_exceeded`, `too_many_requests` | Fall back to Groq, retry Gemini after a cooldown |
| 429 | `quota_exceeded` (daily) | Fall back and stay there. Daily quota resets at midnight Pacific. |
| 503 / 500 / 504 | `service_unavailable`, `api_error`, `deadline_exceeded` | One retry, then fall back |
| 400 | `invalid_request` | Bug. Show it, do not retry. |
| 401 / 403 / 402 / 404 | auth, permission, billing, model | Show a clear setup message, do not retry |

No `Retry-After` or retry delay is documented for Interactions 429s (MEDIUM). Use your own cooldown: 60 s, doubling, capped at 1 hour. Honour `retry-after` if present. Limits are per project, not per key.

API keys: Google now issues "auth keys" and rejects unrestricted standard keys. Treat the key as an opaque string.

## GroqCloud API

| Item | Value |
|------|-------|
| Endpoint | `POST https://api.groq.com/openai/v1/chat/completions` (OpenAI shape) |
| Auth | `Authorization: Bearer $GROQ_API_KEY` |
| Default model | `openai/gpt-oss-120b` (production, 131K window, $0.33 / $0.71, cached about half) |
| Smaller | `openai/gpt-oss-20b` ($0.17 / $0.36) |
| Alternative | `qwen/qwen3.8-27b` (parallel tool calls, but preview and $0.80 / $4.00) |

**Request settings**
- `stream: true`, `stream_options: {"include_usage": true}`
- `max_completion_tokens` set explicitly and small (`max_tokens` is deprecated)
- `reasoning_effort: "low"` or `"medium"`, `include_reasoning: false`
- Do not rely on parallel tool calls: `gpt-oss` does not support them
- Do not send `logprobs`, `logit_bias`, `top_logprobs` or `messages[].name` (400)

**Streaming.** Standard OpenAI chunks ending in `[DONE]`. Accumulate `delta.tool_calls[].function.arguments` by `index`. Read usage from `usage` or `x_groq.usage`, whichever is present (MEDIUM). Fields: `prompt_tokens`, `completion_tokens`, `prompt_tokens_details.cached_tokens`.

**State to echo.** The assistant message with its `tool_calls`, then one `{"role":"tool","tool_call_id",...}` per call. No signatures. Whether replaying `reasoning` helps `gpt-oss` is not documented by Groq (LOW); leave it out.

**Errors.** Body is `{"error":{"message","type"}}`.

| HTTP | Meaning | kode should |
|------|---------|-------------|
| 429 | Over a rate limit. `retry-after` (seconds) is set. | Wait if short, otherwise report |
| 413 | This single request is too big | Compact history and retry. Waiting will not help. |
| 400 with `failed_generation` | Model produced a bad tool call | Retry once; counts toward the loop breaker |
| 498, 500, 502, 503 | Capacity or server error | One retry |

Rate headers on every response: `x-ratelimit-limit-requests` and `-remaining-requests` refer to the **day**; `-limit-tokens` and `-remaining-tokens` to the **minute**. Reset values look like `2m59.56s` or `7.66s`. Cached tokens do not count toward limits. Limits are per organisation. **HIGH**

Groq retires models often: `llama-3.3-70b-versatile`, `llama-3.1-8b-instant`, `qwen3-32b`, `qwen3.6-27b`, `llama-4-scout` and `compound` all left the free and developer tiers in 2026. Make the model ID a config value and turn `model_not_found` / `model_decommissioned` into a readable message. **HIGH**

## How to put the two providers together

Use an `enum Provider { Gemini, Groq, Fake }` rather than `dyn Trait`. It avoids the async-trait complications and is easier for a Rust beginner.

Store each turn twice:

```rust
struct ModelTurn {
    provider: ProviderId,
    text: String,
    calls: Vec<ToolCall>,        // neutral form: id, name, arguments
    raw: Vec<serde_json::Value>, // exactly what that provider sent
}
```

Replaying to the same provider uses `raw`. Replaying to the other one is rebuilt from `text` and `calls`. Pruning edits only tool **results**, which kode writes itself.

**Untested, needs a spike at the start of Phase 2 (LOW):**
1. Does Interactions accept `function_call` steps that came from Groq and have no `thought` step? If not, flatten those earlier turns to plain text, or use `generateContent` with the dummy signature.
2. Does Interactions accept a replay where an old `function_result` was shortened by pruning?

Rules that avoid most trouble: fall back only before any output or tool execution from that request; discard partial replies after a mid-stream error; after falling back, return to Gemini at the next user message, not in the middle of a tool loop.

## Local components

### Terminal

- `rustyline` for the prompt **and** the `[y/N]` approvals, so only one thing owns stdin. Its call blocks; that is fine between turns.
- `tokio::signal::ctrl_c()` to cancel a streaming reply or a running command.
- Strip control characters (except `\n` and `\t`) from model text, file contents and command output before printing. Otherwise escape codes can rewrite an approval prompt.
- Print model Markdown as plain text in v1.

**Keeping the Ratatui TUI possible** costs one rule: the agent core never calls `println!` or reads stdin. It sends `AgentEvent` values over a channel and asks for approval through a small `Ui` interface. Ratatui 0.30.2 with `crossterm` 0.29 can then be added as a second front end.

### File tools and search

Use `ignore` to walk, `grep-searcher` to search. The secret check is a separate step applied to **every** tool: resolve the path with `canonicalize` (so symlinks cannot get around it), confirm it is inside the repo, then match the `globset`. Never rely on `.gitignore` or hidden-file defaults for protection.

### Git worktree

- Create: `git worktree add --detach <path> <commit>`. Use `git stash create` as the commit to carry over uncommitted **tracked** changes; copy untracked files separately, skipping secrets.
- Check: `git status --porcelain=v1 -z --untracked-files=all --ignored`, so new or ignored files under locked paths are seen. Parse `-z` output only.
- Apply back: `git diff --cached --binary --no-renames` after `git add -A`, then `git apply --check`, then `git apply`.
- The container can write inside the worktree, so treat it as hostile when running git on the host: `-c core.hooksPath=/dev/null -c core.fsmonitor=false`, `--no-ext-diff --no-textconv`, and mount the worktree's `.git` file read-only. (MEDIUM)

### Docker

```bash
docker run --rm --init --name kode-<id> \
  --network none --cap-drop ALL --security-opt no-new-privileges --pids-limit 512 \
  --user "$(id -u):$(id -g)" \
  -v "$WT:/work" -v "$WT/migrations:/work/migrations:ro" \
  --mount type=bind,src=/dev/null,dst=/work/.env,readonly \
  -w /work <image> sh -c "<cmd>"
```

(MEDIUM, not run today)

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

No local tokenizer. Estimate about 4 characters per token (Google's rule of thumb; use 3.5 to stay safe under Groq's cap), then correct with the real `usage` from each response. Gemini has a `countTokens` endpoint, but calling it for a live budget display adds a request every turn.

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

1. Real free-tier limits for `gemini-helium` (read in AI Studio).
2. The two replay spikes above.
3. A live 413 from Groq: confirm whether `max_completion_tokens` and cached tokens count toward the 8K.
4. Whether `v1` (not `v1beta`) Interactions covers everything needed.

## Sources

Official, read directly on 2026-12-22 (HIGH):
- Gemini (now at `aistudio.google.com/docs/`): [interactions-overview](https://aistudio.google.com/docs/interactions-overview), [streaming](https://aistudio.google.com/docs/streaming), [function-calling](https://aistudio.google.com/docs/function-calling), [thinking](https://aistudio.google.com/docs/thinking), [thought signatures (generateContent)](https://aistudio.google.com/docs/thought-signatures?generate-content=true), [API errors](https://aistudio.google.com/docs/api-errors), [models](https://aistudio.google.com/docs/models), [pricing](https://aistudio.google.com/docs/pricing), [rate limits](https://aistudio.google.com/docs/rate-limits), [changelog](https://aistudio.google.com/docs/changelog), [tokens](https://aistudio.google.com/docs/tokens), [API keys](https://aistudio.google.com/docs/api-key), [terms](https://aistudio.google.com/terms)
- Groq: [rate limits](https://console.groq.com/docs/rate-limits), [models](https://console.groq.com/docs/models), [deprecations](https://console.groq.com/docs/deprecations), [tool use](https://console.groq.com/docs/tool-use), [reasoning](https://console.groq.com/docs/reasoning), [prompt caching](https://console.groq.com/docs/prompt-caching), [errors](https://console.groq.com/docs/errors), [OpenAI compatibility](https://console.groq.com/docs/openai)
- [crates.io API](https://crates.io) for every version; crate source for `sse-stream`; a compiled and tested scratch crate

Note on Groq's limits page: its text calls the table "Developer plan" limits, but the models page gives Developer as 250K tokens/min. The small table is taken to be the free plan.

Third party (LOW):
- [Groq free tier change, 14 December 2026](https://klymentiev.com/blog/groq-pricing)
- [Groq 413 behaviour](https://inferenceapis.com/reference/errors/groq-413-request-too-large)
- [Gemini free-tier limits read in AI Studio, October 2026](https://imisofts.com/blog/gemini-api-free-tier-limits/)

---
*Stack research for: terminal AI coding agent in Rust*
*Researched: 2026-12-22*
