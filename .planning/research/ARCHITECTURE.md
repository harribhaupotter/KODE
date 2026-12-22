# Architecture Research

**Domain:** Terminal AI coding agent (Rust, single binary, user's own API keys)
**Researched:** 2026-12-22
**Confidence:** MEDIUM-HIGH. Existing-agent structure and the git recipe are HIGH (source read, recipe run locally). Provider behaviour is MEDIUM (official docs, no live API calls). Sandbox mount edge cases are MEDIUM to LOW (no containers run).

## Flags for the Roadmap (read first)

Nothing in PROJECT.md is unworkable. These points need a decision or a plan item.

| # | Flag | Why it matters | Suggested handling |
|---|------|----------------|--------------------|
| F1 | Groq's free plan lists 8K tokens per minute for `openai/gpt-oss-120b` and `qwen/qwen3.8-27b`. The reference session uses a 24k context budget. A request above the limit is reported to fail with 413. | The fallback cannot carry a Gemini-sized history on the free tier. | Budget is per provider. Prune harder when sending to Groq. Document that the fallback is slow or unusable on the free plan. |
| F2 | The Phase 1 clarify requirement needs tool calling. Code can gate a structured call, not prose. | A plan written as plain chat text cannot be blocked deterministically. | Build tool-call streaming and the `declare_scope` tool in Phase 1, not Phase 2. |
| F3 | "One file and no questions unlocks edits" can be replayed: after a re-lock the model declares the next single file and unlocks again. | This bypasses the gate one file at a time. | Auto-unlock at most once per user task. Every later scope expansion asks the user. |
| F4 | `run_command` can write files with no file tool (`sed -i`, a script). | A gate that only guards edit tools is bypassed. | One `promote()` function is the only writer to the real repo and applies scope and lock rules to every changed path. |
| F5 | A fresh worktree has no gitignored files: no `.venv`, `node_modules` or `target`. | With network off, `ruff`, `mypy` or tests fail in the sandbox for reasons unrelated to the edit. | Phase 4 needs a configured image plus a way to provide dependencies (setup step or read-only mounts). Research before planning Phase 4. |
| F6 | Without Docker, a command can write to the real repo by absolute path. The worktree diff check does not see that. | The unsandboxed lock protection is narrower than it reads. | Also snapshot the real repo before and after each host command and report changes. This detects and does not prevent. Say so in the docs. |
| F7 | Child processes inherit environment variables, including `GEMINI_API_KEY`. | `printenv` puts the key into model context. | `env_clear()` on every child process, pass an allowlist. Required by the Security constraint. |

Open questions for requirements (my recommendation in brackets):

- Does `/fast` also skip scope enforcement? [Yes, for that one task. Locks, secrets, checks and approvals still apply.]
- Are harness-run checks "commands" that need `[y/N]` without Docker? [Yes. A cloned repo's config is untrusted.]
- Is "after every edit" per edit call or per model step? [Per model step that changed files. Fewer runs and fewer false loop-breaker trips.]

## Standard Architecture

### How existing agents are structured

| Agent | Shape | What to copy | What to skip |
|-------|-------|--------------|--------------|
| Codex CLI (Rust) | Large workspace. `core` engine, `protocol` crate with `Op` (in) and `EventMsg` (out), separate `tui`, `exec`, `sandboxing`, `linux-sandbox`. Tool calls go through an orchestrator for approval and sandbox choice. | Event boundary between core and UI. Single approval/sandbox path. History normalizer that keeps call/output pairs. Mask paths with `/dev/null`, expand deny globs to existing files. Protect `.git` and agent config dirs. | Workspace size, app server, multi-platform sandbox code. |
| Gemini CLI (TS) | `cli` and `core` packages. Policy engine, scheduler with confirmation, loop detection, tool-output masking, shadow git repo for checkpoints, worktree service. | Policy outside the model. Masking with a protected window and a minimum batch. Hashed tool-call loop detection. | LLM-based loop detection (not deterministic). |
| Aider (Python) | One `Coder` class drives the loop. Edits are parsed from text. Lint then test after edits, errors fed back, capped at 3 reflections. History summarizer and repo map. | Harness-run lint/test after edits, with a hard cap. | Repo map, many edit formats. |
| OpenCode (TS) | Client/server packages: `core`, `ai`, `tui`, `server`, `protocol`. Stored provider metadata is replayed only to the model that produced it. Tool history is normalized before sending. | Exactly that metadata rule and normalizer. | Client/server split, database. |
| Goose (Rust) | Workspace of crates. `Provider` trait, extensions over MCP, a chain of `ToolInspector`s returning Allow / Deny / RequireApproval, a repetition inspector. | The three-way verdict as an enum. Repetition backstop. | Extension system, MCP, trait-object plumbing. |

The common shape is: UI, then agent loop, then provider adapter and tool dispatcher, with a policy step between the model's request and any side effect.

### System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│  UI            ui::plain (stdin/stdout)        later: ui::tui        │
├─────────────────────────── Frontend trait ───────────────────────────┤
│  CORE                                                                │
│   ┌────────────────────────── agent loop ────────────────────────┐   │
│   └──┬─────────────┬──────────────┬──────────────┬───────────────┘   │
│      │             │              │              │                   │
│   context        provider        gate          breaker               │
│   (history,     (Gemini/Groq,   (clarify      (error                 │
│    budget)       fallback)       state)        fingerprints)         │
│                                   │                                  │
│                                 tools  (parse, classify, dispatch)   │
│                                   │                                  │
│                                 policy (paths: ok / locked / secret) │
├───────────────────────────────────┼──────────────────────────────────┤
│  EFFECTS                          │                                  │
│        workspace ─────────────────┴────────── sandbox                │
│   (snapshot, worktree,                   (Docker | Host)             │
│    diff, promote)                              │                     │
│          │                                  checks                   │
└──────────┼───────────────────────────────────┼───────────────────────┘
       real repo  <── promote() only       worktree (commands run here)
```

### Component Responsibilities

| Component | Owns | Talks to | Must not |
|-----------|------|----------|----------|
| `ui` | Rendering events, reading input, parsing `/fast` and `/cost`, y/N prompts | `agent` via `Frontend` | Make policy decisions |
| `agent` | The turn loop, step cap, ordering | All core modules | Print, read stdin, touch files |
| `provider` | Wire formats, SSE parsing, retry and fallback, usage and cost | HTTP, canonical types | Store history |
| `context` | Append-only history, knowledge text, budget, pruning | `provider` (token limits) | Delete or reorder messages |
| `gate` | Clarify state machine, declared scope, minting `WritePermit` | `tools`, `ui` questions | Read model text to decide |
| `tools` | Tool schemas, argument parsing, effect classification, dispatch | `policy`, `gate`, `workspace`, `sandbox` | Open a path that policy has not checked |
| `policy` | Path canonicalization, locked and secret globs | Filesystem metadata only | Know about models or UI |
| `workspace` | Snapshot, worktree, diff, lock re-check, promote to real repo | `git` CLI, `policy`, `gate` | Let anything else write the real repo |
| `sandbox` | Running one command in Docker or on the host | `docker` CLI, processes | Decide whether a command is allowed |
| `checks` | Running configured `after_edit` commands | `sandbox` | Be optional or model-invoked |
| `breaker` | Fingerprinting failures, attempt log | `agent` | Ask the model whether it is stuck |

## Recommended Project Structure

One crate. Rust privacy is per module, so private fields give the construction guarantees below without a workspace. Add a second crate only if a concrete need appears.

```
src/
├── main.rs          # load config, pick UI, run
├── lib.rs           # module tree
├── config.rs        # .kode/config.toml, keys, knowledge.md
├── types.rs         # Message, Part, ToolCall, ToolResult, Usage
├── events.rs        # Event, Prompt, Reply, Frontend trait
├── agent.rs         # turn loop
├── gate.rs          # clarify state machine, WritePermit
├── policy.rs        # CheckedPath, locked/secret rules
├── context.rs       # history, budget, pruning
├── breaker.rs       # fingerprints
├── checks.rs        # after_edit
├── provider/
│   ├── mod.rs       # enum Provider, fallback
│   ├── chat.rs      # Chat Completions adapter (+ per-provider dialect)
│   └── fake.rs      # scripted responses for tests
├── tools/
│   ├── mod.rs       # enum ToolRequest, schemas, dispatch
│   ├── read.rs      # read / list / search
│   ├── edit.rs
│   └── run.rs
├── workspace.rs     # git snapshot, worktree, promote
├── sandbox.rs       # enum Backend { Docker, Host }
└── ui/
    └── plain.rs
```

## Architectural Patterns

### Pattern 1: Gate as a state machine with capability tokens

**What:** The gate is a Rust enum with private state. A write needs a value that only the gate can create. The model communicates with it through one tool, `declare_scope { files, open_questions }`.

| From | Trigger | To |
|------|---------|----|
| any | new user task | ReadOnly |
| ReadOnly | declare: 1 file, no questions, first declaration of the task | Unlocked{that file} |
| ReadOnly | declare: questions, or more than 1 file, or not the first declaration | Clarifying |
| Clarifying | user answers or confirms | Unlocked{declared files} |
| Clarifying | user declines | ReadOnly |
| Unlocked | write to an undeclared file | ReadOnly (re-locked, reason kept) |
| ReadOnly | `/fast` typed by the user | Unlocked{Any} for this task |

"Re-locked" is `ReadOnly` with a remembered reason, not a fourth code path. With more than one file and no questions, the "answer" is a scope confirmation.

```rust
pub struct Gate { state: State, declarations: u32 }        // fields private
enum State { ReadOnly, Clarifying(Proposal), Unlocked(Scope) }
enum Scope { Files(BTreeSet<RepoPath>), Any }

/// Only gate.rs can construct this. Not Clone. Consumed by the write.
pub struct WritePermit { path: CheckedPath }

impl Gate {
    pub fn permit_write(&mut self, p: CheckedPath) -> Result<WritePermit, Refusal>;
}
// workspace.rs
pub fn write(&self, permit: WritePermit, bytes: &[u8]) -> io::Result<()>;
```

Rules that make this hard to bypass:

- Enforce at dispatch. Do not rely on hiding tools. Keep the tool list identical in every state so the prompt prefix stays cacheable, and return a refusal as the tool result.
- `ToolRequest` is an enum, and `fn effect(&self) -> Effect` is an exhaustive `match` with no `_` arm. A new tool does not compile until it is classified.
- `/fast` is a field set only by the UI input parser. Model text and file content never pass through that parser.
- Scope entries are concrete canonical paths. Reject globs and directories.
- Check `policy` before `gate`: a locked file stays locked when unlocked.
- Use `clippy.toml` `disallowed-methods` to ban `std::fs::write`, `File::create` and similar outside `workspace`.

**Trade-offs:** The tokens stop accidental bypass inside the codebase. They do not stop a command from writing files, which is why Pattern 5 exists. The known limit in PROJECT.md (self-reported questions) remains.

**Phase 1 note:** before file tools exist, the same gate covers planning: the plan is accepted only as a structured result after `declare_scope` has passed. Stray plan prose can only be discouraged by the prompt.

### Pattern 2: One path policy checkpoint

**What:** Every path from the model becomes a `CheckedPath` or a refusal. No tool accepts a `PathBuf` from the model directly.

Algorithm, for `check(root, raw, access)`:

1. Reject empty paths and NUL bytes. Join to the root and normalize `.` and `..` lexically. Outside the root is refused.
2. Walk the components with `symlink_metadata`. Canonicalize the longest existing prefix, then append the missing components.
3. A dangling symlink must count as a symlink, not as a missing file. `canonicalize` fails on it, and a naive "new file" write would follow it outside the root.
4. The resolved target must still be inside the root. For writes, refuse any symlink in the path (simplest safe rule for v1).
5. Match globs against **both** the requested repo-relative path and the resolved one. Either match applies the rule.
6. Secret beats locked beats normal. Secret refuses read and write. Locked refuses write.

- Globs are string matches, so `migrations/**` already covers files that do not exist yet. Use `globset` with `literal_separator(true)` so `*` does not cross `/`.
- Match secret and locked rules case-insensitively. macOS filesystems are usually case-insensitive, and over-matching is the safe direction.
- Built-in locks that config cannot remove: `.git/**`, `.kode/**`. Built-in secret defaults: `.env*` (not `.env.example`), `*.pem`, `*.key`, `id_*`.
- Search and list must filter through the same function. A content search over a secret file is a read.
- Read lock and check config once, from the real repo, at session start. A sandboxed command must not be able to change the rules.
- Hard links cannot be detected by path. The worktree contains no links to secrets, which covers the normal case.
- Run tool calls one at a time, so nothing changes a path between check and use. Kill the whole process group after host commands.

### Pattern 3: Canonical history, wire formats only at the edge

**What:** kode owns the message types. Adapters translate on every request. History is never stored in a provider's format, so switching provider means only rendering differently.

```rust
enum Part {
    Text(String),
    ToolCall { id: CallId, name: String, args: serde_json::Value, meta: Option<ProviderMeta> },
    ToolResult { call_id: CallId, content: String, is_error: bool },
}
/// Opaque. Replayed only when provider AND model match the producer.
struct ProviderMeta { provider: ProviderId, model: String, data: serde_json::Value }

enum Provider { Gemini(ChatClient), Groq(ChatClient), Fake(Script) }
```

Use an enum with `match`, not `Box<dyn Provider>`. Async trait methods are awkward behind `dyn`, and there are only two real providers.

**Recommended adapter:** one streaming Chat Completions adapter for both, using Gemini's OpenAI-compatible endpoint, with small per-provider differences. This removes most of the format mismatch and halves the parsing code. Spike it in Phase 1. If signatures, cached-token usage or streaming tool calls misbehave, add a native `generateContent` adapter behind the same enum. Google now recommends its Interactions API for new projects and calls `generateContent` legacy but fully supported. I did not verify how Interactions treats tool history produced by another model.

**Switching rules:**

| Concern | Rule |
|---------|------|
| Gemini thought signatures | Gemini 3 and later return 400 if the first call of a step in the current turn lacks its signature. Keep it in `meta` and return it unchanged. |
| Groq history sent to Gemini | No signature exists. Send Google's documented dummy value `skip_thought_signature_validator`. Google calls this a last resort that degrades quality. |
| Gemini history sent to Groq | Drop signatures and reasoning. |
| Parallel calls | Send all calls, then all results, in order. Interleaving returns 400 on Gemini. |
| Call IDs | Keep a kode-side ID on every call and map it per provider. |
| Tool schemas | One flat JSON Schema subset (objects, strings, arrays, `required`). No `$ref` or `oneOf`. |
| When to switch | Only between model steps. If a stream fails partway, discard the partial message and resend to the other provider. Execute tool calls only after the message is complete. |
| Flapping | On 429 honour `retry-after` and stay on the fallback until the cooldown ends. |
| Groq `400 failed_generation` | A malformed tool call. Retry the model. It is not a provider outage. |

### Pattern 4: Context store with monotonic pruning

**What:** History is append-only. Pruning sets a flag on an old tool result, and rendering substitutes a one-line summary. The message, its call, its ID and its signature remain, so pairing cannot break.

```
[pruned] read_file src/export.py, lines 1-212. Read it again if needed.
```

- The summary is built in Rust from the call arguments. No model call.
- Cap tool output when it arrives (for example 4k tokens) so one file cannot fill the budget.
- Prune in batches with two thresholds, not a little on every turn. Every change to old content breaks the cached prefix from that point. Suggested start: trigger at 80% of budget, prune down to 60%, protect the newest results. These numbers are a proposal to tune. Gemini CLI uses the same idea with a protected window (50k tokens) and a minimum batch (30k).
- Once pruned, stay pruned.
- Request order: system prompt, tool definitions, knowledge.md, then history. Nothing volatile (time, gate state) near the front. Groq caches exact prefixes only.
- Prune results from earlier turns first. If the current turn must be pruned, confirm in a spike that Gemini still accepts its signatures.
- Effective budget = min(configured budget, limit of the provider being called). See F1. A tighter Groq render should not permanently prune the history.
- If history still does not fit, stop and say so. Do not silently drop messages.
- Estimate new text at about 4 characters per token and correct with the provider's reported usage.

### Pattern 5: Worktree as the only workspace, `promote()` as the only exit

**Answer to "should Phase 3 edits use the worktree": yes.** It needs only git, not Docker. Phase 4 then adds an exec backend and mounts, with no change to the edit flow. Writing the real repo directly in Phase 3 would force a rewrite of edit, diff approval and lock checking.

**Lifecycle:**

| Moment | Action |
|--------|--------|
| Session start | Require a git repo. Snapshot, then `git worktree add --detach` under the user cache directory (outside the repo). |
| Each user task | Snapshot the real repo again. If it changed, reset the worktree to the new tree. Ignored build output survives. |
| File edit | Build new content in memory, show the diff, on approval write it to the worktree. |
| Command | Runs with the worktree as its directory. |
| After edit or command | `promote()`, after checks have run. |
| Session end | `git worktree remove --force`. On next start, `git worktree prune`. |

**Snapshot including uncommitted changes** (run locally with git 2.56; captures staged, unstaged and untracked, leaves the user's index and files untouched):

```bash
cp "$(git rev-parse --git-path index)" "$TMP"
GIT_INDEX_FILE=$TMP git add -A                     # respects .gitignore
GIT_INDEX_FILE=$TMP git rm -q --cached --ignore-unmatch -- <secret paths>
tree=$(GIT_INDEX_FILE=$TMP git write-tree)
commit=$(git commit-tree "$tree" -p HEAD -m kode-snapshot)   # omit -p if no commit yet
```

`git stash create` is not enough because it leaves out untracked files. Removing secrets from the temporary index means tracked secrets are omitted too, and they do not show up later as deletions. Exclude them from `git add` where possible so their blobs are not even written. This gives "omit" for free, so `/dev/null` masking is only needed for secret files that appear in the worktree some other way.

**Promote:**

1. Snapshot the worktree to a tree. `base` is the last synced tree.
2. `git diff --raw -z --no-renames base new` gives every changed path and mode.
3. Run each path through `policy`. Refuse the whole change set if any path is locked or secret. Refuse new symlinks and submodules (mode `120000`, `160000`).
4. Run each path through `gate`. Command-made changes outside the declared scope re-lock. Changes made by configured checks (formatters) are shown for approval and do not re-lock.
5. Show any diff the user has not already approved and ask.
6. `git diff --binary --no-renames base new | git apply --binary`. It applies all or nothing. If the user edited the same lines meanwhile it fails, and kode reports that without overwriting.
7. On refusal or rejection, reset the worktree to `base`. Otherwise `base = new`.

What is checked is exactly what is applied. A command that edits `.gitignore` can hide a file from the diff, and that file then never reaches the real repo.

**Host git safety.** The worktree contains a `.git` file that a sandboxed command can rewrite. Never run git "inside" the worktree and trust it. Record the admin directory at creation and always pass `--git-dir` and `--work-tree`, plus `-c core.hooksPath=/dev/null -c core.fsmonitor=false`, and `--no-ext-diff --no-textconv` on diffs.

### Pattern 6: Sandbox as an enum, approval as a value

```rust
enum Backend { Docker { image: String }, Host }

/// Created only by the y/N prompt. Not Clone. Bound to one command string.
pub struct Approval { command: String }

fn run_host(approval: Approval, cwd: &Path) -> Result<Output>;
```

Because `run_host` consumes the approval, there is no way to express "approve all" without changing the type. `/fast` has no path to it.

Docker backend: shell out to the `docker` CLI with one `docker run --rm` per command. No daemon API, no long-lived container state.

```
docker run --rm --name kode-<id> --network none --user <uid>:<gid>
  --mount type=bind,src=<worktree>,dst=/workspace
  --mount type=bind,src=<worktree>/migrations,dst=/workspace/migrations,readonly
  -w /workspace <image> sh -c <command>
```

- Expand locked globs to existing files and directories and mount those read-only. New files are caught by the diff check. A command might also rename a parent of a mounted directory. The diff check covers that too.
- Do not mount the real `.git`. Git commands will not work in the container. Document it.
- `-v` creates a missing source directory on the host, `--mount` fails instead. Use `--mount`.
- On timeout, `docker kill kode-<id>`. Killing the CLI process is not sufficient to rely on.
- "Auto-detected" should mean the daemon answers, not that the binary exists. If Docker is chosen but fails, do not silently fall back to Host.
- SELinux hosts (Fedora family) may deny bind-mount access. Test this early. Not verified here.
- The image must contain the project's toolchain, so it has to be configurable (F5).

### Pattern 7: Checks and loop breaker

The harness runs `after_edit` commands, never the model. Append their output to the tool result of the step that edited. This keeps call/result pairing and needs no invented user message.

**"Same error" definition:** a fingerprint per check.

1. Strip ANSI codes. Replace the worktree and temp paths with fixed tokens.
2. Keep diagnostic-looking lines (`path:line: error ...`, `error[E...]`, `FAILED ...`). If none match, keep the whole output.
3. Remove line and column numbers, durations, timestamps, addresses.
4. The fingerprint is the check name plus the sorted set of remaining lines.

Trip when, on the next run of the same check, a diagnostic from the previous failure is still present **and** the diagnostic count did not go down. A pass clears the record. This survives line shifts and unrelated new errors, and does not stop a model that is fixing errors one by one. A two-file change can still trip it if the second edit does not address the first error. Accept that in v1, since stopping early costs one sentence from the user.

The same breaker takes tool failures (name plus normalized message), for example an edit whose search text is not found twice. Add two backstops from the first agent loop: a maximum number of model steps per task (about 25) and a stop on an identical tool call repeated 3 times with no file change in between.

The stop report is assembled by Rust from an attempt log (files changed, command, fingerprint), not written by the model.

### Pattern 8: Core talks to the UI through events

```rust
pub trait Frontend {
    fn emit(&mut self, event: Event);             // TextDelta, ToolStarted, Blocked, Usage, ...
    async fn ask(&mut self, prompt: Prompt) -> Reply;  // Clarify, ApproveDiff, ApproveCommand
}
pub struct Agent<F: Frontend> { /* ... */ }
```

- A generic parameter avoids `dyn` and channel setup now. A Ratatui frontend later implements the same trait by sending over channels.
- Events carry data (path, rule, diff, token counts), not preformatted or coloured strings.
- Deny `clippy::print_stdout` and `clippy::print_stderr` outside `ui`.
- Give the loop a cancellation path early, so Ctrl-C stops a stream or command without leaving history unpaired (append a "cancelled" result for each open call).

## Data Flow

### One task

```
user line ──> ui (parse /fast) ──> agent ──> context.render(budget, provider)
                                                   │
                                                   v
                             provider.stream ──> Event::TextDelta ──> ui
                                                   │ complete message
                                                   v
                                        context.append(assistant)
                                                   │ for each tool call, in order
                                                   v
          tools.parse ──> policy.check ──> gate.permit ──> effect
                              │               │              │ read: workspace
                              │               │              │ edit: diff ─> ui.ask ─> worktree write
                              │               │              │ run:  (Host: ui.ask) ─> sandbox
                              v               v              v
                           refusal ────────────────> ToolResult
                                                   │ if files changed
                                                   v
                                   checks ──> breaker ──> promote ──> real repo
                                                   │
                                                   v
                              context.append(result) ──> next step, or stop
```

Every call gets exactly one result, including refusals, errors and cancellations.

### State and where it lives

| State | Owner | Lifetime |
|-------|-------|----------|
| History, prune flags | `context` | Session (memory only in v1) |
| Gate state, scope | `gate` | One user task |
| Base tree hash, worktree path | `workspace` | Session |
| Failure fingerprints, attempts | `breaker` | One user task |
| Provider cooldown, cost | `provider` | Session |
| Rules and check config | `config` | Read once at start |

## Suggested Build Order

```
types + events ─> provider ─> agent loop ─> gate
                                  │
config ─> policy ─> tools(read) ─> context
              │
              └─> workspace ─> tools(edit) ─> sandbox ─> checks ─> breaker
```

| Phase | Build, in order | Testable result | Do not skip |
|-------|-----------------|-----------------|-------------|
| 1 Talk | `types` (with tool-call parts from day one), `Frontend` + plain UI, `Fake` provider, Chat adapter with streaming and tool calls, fallback and cost, `gate` with `declare_scope` | Chat; questions before plan; switch providers | Signature round-trip and cross-provider spike |
| 2 Look | `config`, `policy` (secret **and** locked), tool registry, read/list/search, knowledge loading, `context` with pruning, step cap | Agent answers questions about a repo; `.env` refused | Adversarial path tests; per-provider budget |
| 3 Touch | `workspace` (snapshot, worktree, promote), edit tool, diff approval, gate scope enforcement, lock block, `/fast` | Edits reach the real repo only through promote | Tests with a scripted model that tries to cheat |
| 4 Run | `sandbox` (Host first, then Docker), `run_command`, mounts, `checks`, `breaker` | Full reference session | Dependency and image story (F5); child env scrubbing (F7) |

Ordering reasons:

- `policy` comes before the first file tool. Adding it later means auditing every tool.
- `workspace` comes before the first edit, not with the sandbox.
- Host backend before Docker: it is the required fallback and the simpler one.
- The `Fake` provider comes first in Phase 1. It makes every guardrail testable without API calls or rate limits, and "the model misbehaves" becomes a unit test.

Research flags: Phase 1 (provider spike) and Phase 4 (containers, dependencies, mounts) need phase research. Phase 2 and most of Phase 3 are standard.

## Scaling Considerations

A local single-user tool scales with repo and session size, not users.

| Concern | Small repo, short session | Large repo or long session |
|---------|---------------------------|----------------------------|
| Snapshot | Instant | Copying the index keeps `git add -A` fast. Large untracked files are slow: warn or skip above a size. |
| Search | Walk every time | Use the `ignore` crate and cap results. No index in v1. |
| Context | No pruning | Pruning, output caps, per-provider budget |
| Worktree disk and builds | Negligible | Reuse the worktree per repo so build caches survive |

First bottleneck: provider rate limits, especially on the fallback. Second: sandbox builds without a dependency cache.

## Anti-Patterns

| What people do | Why it is wrong | Do this instead |
|----------------|-----------------|-----------------|
| Put guardrails in the system prompt | The model can ignore them | Enforce at dispatch and at promote |
| Check locks only in the edit tool | Commands write files too | Re-check every changed path in `promote()` |
| Check the path string the model sent | `..` and symlinks bypass it | Resolve, then match both forms |
| Store history as provider JSON | Switching provider becomes a rewrite | Canonical types plus adapters |
| Drop old messages to save tokens | Orphan calls or results cause API errors | Replace result content only |
| Load kode's keys from the target repo's `.env` | That is the user's app secret file | Environment or a kode config file in the home directory |
| `println!` inside the core | Blocks the TUI later | Emit events |
| Multiple crates, plugin traits, `dyn` everywhere at the start | Lifetime and trait friction for a new Rust author | One crate, enums, owned values (clone before fighting the borrow checker) |

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Gemini API | HTTPS + SSE | Thought signatures; model and tier specific |
| Groq API | HTTPS + SSE, OpenAI format | Free-plan token limits; caching only on some models (docs list the `gpt-oss` family) |
| git | CLI subprocess | Hardened flags. Prefer it to a git library for worktree and apply behaviour. |
| Docker | CLI subprocess | Optional. Detect at start. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| `ui` ↔ `agent` | `Frontend` trait | Only boundary the TUI touches |
| `agent` ↔ `provider` | Canonical messages in, event stream out | Adapters are pure translation and easy to test with recorded streams |
| `tools` ↔ `policy`/`gate` | `CheckedPath`, `WritePermit` | Type-enforced |
| `workspace` ↔ real repo | `promote()` | The single write path |
| `checks` ↔ `sandbox` | Same exec call as `run_command` | Same network, mounts and approval rules |

## Unverified Items

- No Gemini or Groq API calls were made. Spike: compat-endpoint signatures, dummy signature through that endpoint, cached-token fields, signature behaviour after pruning.
- No containers were run. Verify read-only nested mounts, SELinux behaviour and `--user` file ownership.
- The 413 behaviour on Groq comes from community reports. The 8K figure comes from data embedded in Groq's rate-limit page, whose text rendering is labelled "Developer plan" while the page data separately lists 250K for the Developer plan. Check the account limits page.
- OpenCode's 40k/20k prune thresholds appear only in community write-ups of an older version, so they are not used above.
- On Linux, an unsandboxed command running as the same user may also read the parent process environment through `/proc`. Treat as part of the documented unsandboxed limit.
- `--git-dir`/`--work-tree` hardening is standard practice from general knowledge. Test with a hostile `.git` file.

## Sources

Source read directly from shallow clones (HIGH for behaviour at that commit):

- [openai/codex](https://github.com/openai/codex) `8e4a263`: `codex-rs/protocol/src/protocol.rs`, `core/src/tools/orchestrator.rs`, `core/src/context_manager/normalize.rs`, `linux-sandbox/src/bwrap.rs`
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) `153967b`: `services/loopDetectionService.ts`, `context/toolOutputMaskingService.ts`, `core/geminiChat.ts`, `utils/historyHardening.ts`, `services/gitService.ts`, `services/worktreeService.ts`, `policy/`
- [Aider-AI/aider](https://github.com/Aider-AI/aider) `5dc9490`: `aider/coders/base_coder.py`
- [sst/opencode](https://github.com/sst/opencode) `1744699f`: `packages/core/src/session/runner/to-llm-message.ts`, `packages/ai/src/tool-history.ts`
- [aaif-goose/goose](https://github.com/aaif-goose/goose) `5e5728c`: `crates/goose/src/tool_inspection.rs`, `tool_monitor.rs`

Official documentation (MEDIUM):

- [Gemini thought signatures (generateContent and OpenAI compatibility)](https://aistudio.google.com/docs/thought-signatures?generate-content=true)
- [Google Cloud: thought signatures](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/thought-signatures)
- [Gemini Interactions API](https://aistudio.google.com/docs/interactions-overview)
- [Gemini OpenAI compatibility](https://aistudio.google.com/docs/openai)
- [Groq rate limits](https://console.groq.com/docs/rate-limits), [models](https://console.groq.com/docs/models), [prompt caching](https://console.groq.com/docs/prompt-caching), [tool use](https://console.groq.com/docs/tool-use/local-tool-calling)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [git worktree](https://git-scm.com/docs/git-worktree)

Community (LOW):

- [Groq community: 413 on free tier](https://community.groq.com/t/gpt-oss-20b-free-tier-getting-413-errors/1411)

---
*Architecture research for: terminal AI coding agent*
*Researched: 2026-12-22*
