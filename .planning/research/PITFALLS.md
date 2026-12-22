# Pitfalls Research

**Domain:** Terminal AI coding agent (Rust, Gemini then Groq, guardrails enforced by the harness)
**Researched:** 2026-12-22
**Confidence:** MEDIUM-HIGH overall. HIGH for the git and Docker behaviour (tested locally), MEDIUM for provider limits and API behaviour (they change often), LOW where marked.

**Evidence tags used below**

| Tag | Meaning |
|-----|---------|
| [TESTED] | Reproduced on 2026-12-22 with git 2.56.1 and/or Docker 29.10.2 on Linux, in throwaway directories |
| [DOCS] | Official documentation or vendor advisory |
| [REPORT] | Forum, issue tracker or third-party write-up; not confirmed by the vendor |
| [UNVERIFIED] | Reasoning or background knowledge; confirm before relying on it |

---

## Read First: Findings That Affect Settled Decisions

None of these overturn a decision. Each one means a decision does not work as currently written and needs a detail added during phase discussion.

| # | Finding | Affects | What to add | Phase |
|---|---------|---------|-------------|-------|
| F1 | A 24k context budget cannot be sent to Groq's free tier. The documented TPM for `openai/gpt-oss-120b` is 8K, and a single request above the TPM cap is rejected with 413, so waiting does not help. | Gemini then Groq fallback; 24k budget in the reference session | Make the budget per provider, or state that fallback needs a paid Groq plan | 1 (design), 2 (budget) |
| F2 | A read-only mount on a nested path (`svc/migrations`) is bypassed by renaming its parent and recreating the path. [TESTED] | Locks via read-only mounts | Treat the diff check as the authority and the mounts as early warning only | 4 |
| F3 | Without a container, the worktree is not a boundary. An approved command can write to the real repo by absolute path, and the worktree diff never sees it. | "Diff check gives unsandboxed users meaningful protection" | Also hash locked and secret files in the real repo before and after each command; document the limit | 4 |
| F4 | `after_edit` checks execute code the model may have just edited (`conftest.py`, mypy plugins, `build.rs`, `package.json` scripts). Unsandboxed, that is model code running with no `[y/N]`. | "Harness runs checks after every edit" versus "every command needs approval" | Decide the unsandboxed rule for checks explicitly | 4 |
| F5 | "Same error twice" combined with "checks after every edit" fires on normal multi-file edits and on errors that existed before kode started. | Loop breaker | Baseline subtraction, and count fix attempts rather than check runs | 4 |
| F6 | The clarify gate does not say what happens for two or more files with no questions, and `run_command` can write outside the declared scope. | Declared-scope gate | Define the confirm step; enforce scope on command results too | 3, 4 |

---

## Critical Pitfalls

### Pitfall 1: One context budget for two very different providers

**What goes wrong:**
The agent is built and tested against Gemini, then falls back to Groq and every request fails. Groq's free tier caps `openai/gpt-oss-120b` at 8K tokens per minute, so a 24k request returns 413 "Request too large". Retrying never succeeds. On the Gemini side the free tier's limit is requests per day, and an agent loop spends one request per tool step.

**Why it happens:**
Context size is treated as a property of the model (131k window) when the binding limit is the account's rate limit. Demos use a few small turns and never hit it.

**Evidence:**
- Groq's rate-limit page lists 8K TPM / 200K TPD for `gpt-oss-120b`, `gpt-oss-20b` and `qwen3.8-27b` [DOCS]. The page labels that table "Developer plan", while the models page lists Developer at 250K TPM, so the 8K figures are most likely the free tier. The docs contradict themselves; read the real limit from your account and from response headers.
- 413 for a request larger than TPM [REPORT].
- Google no longer prints free-tier numbers for its text models on the public rate-limit page [DOCS]. Third-party readings put Gemini 3.8 Flash at about 20 requests per day [REPORT, LOW]. If that holds, one or two real tasks exhaust a day.

**How to avoid:**
- Give each provider its own `max_request_tokens`, `max_output_tokens` and pruning threshold. Prune to the target provider's budget before switching.
- Count system prompt, `knowledge.md`, tool schemas and reserved output inside the budget, not just messages.
- Seed limits from config, then update from `x-ratelimit-limit-tokens` and `x-ratelimit-remaining-tokens`. Note that Groq's `-requests` headers are per day and `-tokens` headers are per minute [DOCS].
- Treat 413 as "shrink the request", never as "retry" or "fall back again".
- Set the README expectation: what works on free keys, and what needs a paid plan. The reference session ("mostly on Groq, a fraction of a cent") implies paid Groq.
- Develop against recorded responses or a fake provider so daily quota is not spent on harness bugs.

**Warning signs:**
Fallback works on "hello" but fails after the first file read; 413 in logs; tests stop working after lunch.

**Phase to address:**
Phase 1 (provider limits as data, fake provider), Phase 2 (per-provider budget and pruning)

---

### Pitfall 2: Mid-turn fallback corrupts the conversation

**What goes wrong:**
A 429 arrives halfway through a turn. The harness replays history to the other provider and gets a 400, or it re-executes a tool that already ran, or it shows half of one answer followed by a different one.

**Why it happens:**
Fallback is written as "catch error, call other API". The two providers differ in message shape, tool-call IDs and reasoning state.

**Specifics:**
- Gemini's Interactions API is the recommended interface since June 2026; `generateContent` is legacy [DOCS]. Most older tutorials and many crates use the legacy one.
- Interactions API stateless mode: `thought` blocks must be resent exactly as received [DOCS]. `generateContent`: a missing `thought_signature` on the first function call of a step returns 400; a signature can arrive in an empty text part; parallel calls and results must not be interleaved [DOCS].
- History that came from Groq has no Gemini signatures. For `generateContent` the documented dummy value is `skip_thought_signature_validator` [DOCS]. The Interactions API equivalent for foreign function calls is [UNVERIFIED].
- Interactions defaults to `store=true`, keeping the user's code server-side (1 day free, 55 days paid) [DOCS].

**How to avoid:**
- Keep one provider-neutral history owned by kode. Each provider adapter renders it. Store provider-specific opaque data (signatures, thought blocks) beside the message and replay it only to the provider that produced it.
- Send `store=false` and manage history yourself.
- Fall back only at a request boundary. A response is committed only after its terminal event. Discard partial tool calls. Never re-run a tool that already has a result.
- Print a visible marker on switch: `(gemini rate-limited, continuing on groq)`.
- Classify errors: per-minute 429 waits `retry-after`; daily quota switches and stays switched until reset (Gemini resets at midnight Pacific [DOCS]); 5xx retries with backoff; 400 is a kode bug and must not trigger fallback, which would hide it.
- Spike a Gemini to Groq to Gemini round trip with a tool call in each leg before designing the history type.

**Warning signs:**
400 errors only after a fallback; duplicated file edits; `provider` checks spreading through the agent loop.

**Phase to address:**
Phase 1 (neutral history and fallback), Phase 2 (same with tool calls)

---

### Pitfall 3: Trusting that the model's tool calls are well formed

**What goes wrong:**
The loop crashes, silently stops, or runs a half-built call. Open-weight models on Groq invent tool names, emit invalid JSON, or write calls as text. Gemini returns `MALFORMED_FUNCTION_CALL` with no text and no call, which looks like the model just finished.

**Why it happens:**
The happy path always parses, so no other path gets written.

**Specifics:**
- Groq returns 400 `tool_use_failed` when output cannot become a valid call; it can surface during stream iteration, and `failed_generation` may be empty [REPORT].
- `gpt-oss` is reported to call undeclared tools such as `repo_browser.read_file` or `brave_search` [REPORT]. Do not use `disable_tool_validation` to hide it.
- Gemini documents `Malformed_Function_Call` when the prompt demands structured text before a tool call [DOCS]; reports link it to long string arguments, which is exactly what a file-edit tool sends [REPORT].
- Streamed tool arguments arrive as deltas that must be joined before use (both providers) [DOCS].

**How to avoid:**
- Accumulate to the terminal event, then parse into typed structs with `serde` (`deny_unknown_fields`). Parse failure or unknown tool becomes a tool error sent back to the model, with a cap of 2 retries, then a clear message to the user.
- Treat empty response, `MAX_TOKENS` and any unrecognised finish reason as explicit errors, never as "done".
- Never "repair" truncated JSON for a write or command.
- Keep tool schemas flat and small; use targeted replace edits, not whole-file strings.
- Lower temperature on retry (Groq's advice [DOCS]).
- Keep fixtures of each malformed case and replay them in tests.

**Warning signs:**
Agent ends a turn mid-task with no message; `unwrap()` on anything from the network.

**Phase to address:**
Phase 1 (stream parser and finish reasons), Phase 2 (tool call validation)

---

### Pitfall 4: Streaming parser that only works on clean chunks

**What goes wrong:**
Occasional panics or garbled text: a network chunk splits an SSE event or a multi-byte character; an error object arrives after HTTP 200; a total request timeout kills a long healthy stream; truncating tool output with `&s[..4000]` panics inside a UTF-8 character.

**Why it happens:**
On a fast connection with ASCII prompts, one chunk usually equals one event.

**How to avoid:**
- Use an SSE decoder that buffers bytes; do not split chunks on newlines yourself.
- Use a connect timeout plus an idle (between-chunks) timeout, not a single total timeout.
- Handle error events inside the stream.
- Truncate on `char_indices` or `floor_char_boundary`.
- Test by feeding fixtures one byte at a time, including Devanagari text.

**Warning signs:**
Bugs that "cannot be reproduced"; `from_utf8(chunk).unwrap()`.

**Phase to address:**
Phase 1

---

### Pitfall 5: Path checks done on the string the model sent

**What goes wrong:**
The lock or secret check passes and the file is written or read anyway, through `..`, an absolute path, a symlink, a case variant, or a symlink swapped in after the check.

**Why it happens:**
Check and use are separate operations on a path string. This is the most repeated vulnerability class in coding agents: Claude Code alone has published advisories for deny-rule bypass through symlinks (CVE-2025-59829, CVE-2026-25724), path prefix collision (CVE-2025-54794), sandbox-planted symlinks followed by the unsandboxed writer (CVE-2026-39861), and check-then-write races (CVE-2026-88968, CVE-2026-103435). Cursor's protected-file check was case-sensitive on case-insensitive filesystems (CVE-2025-59944). [DOCS]

**Rust traps:**
- `root.join(p)` replaces `root` entirely when `p` is absolute.
- `starts_with` on paths does not resolve `..`.
- `canonicalize` fails on files that do not exist yet, so new-file checks often get skipped.
- Hard links are invisible to canonicalization.

**How to avoid:**
- One function, `resolve(model_path) -> WorkspacePath`, is the only way to build the type that read/write/search functions accept. Make bypassing it a compile error.
- Reject absolute paths and `..` components; resolve the nearest existing ancestor; check lock and secret rules on both the lexical and the resolved relative path.
- Open relative to a directory handle that forbids escapes (the `cap-std` crate, or `openat2` with `RESOLVE_BENEATH`) [UNVERIFIED for this project's needs].
- Refuse to write through any symlink or to a file with link count above 1.
- Match case-insensitively for protection rules on every platform. Over-blocking is the safe direction.
- Never let file tools and a running command overlap.

**Warning signs:**
Any `std::fs` call in a tool that takes a `String`; tests that only use plain relative paths.

**Phase to address:**
Phase 2 (reads and secrets), Phase 3 (writes and locks)

---

### Pitfall 6: Glob rules that do not mean what the user thinks

**What goes wrong:**
`migrations/**` does not protect `app/migrations/`, or `Migrations/0001.sql`, or the directory entry itself. Secret patterns miss `.env.production` or `deploy/.env`. An invalid pattern is skipped and nothing is locked.

**Why it happens:**
Glob dialects differ. In `globset`, `*` crosses `/` unless `literal_separator` is set, `foo/**` does not match `foo` itself, and matching is case-sensitive by default [DOCS]. The `ignore` crate's walker skips hidden files, gitignored files and git-excluded files by default [DOCS], which are precisely the secrets and the planted files.

**How to avoid:**
- Choose one semantic (gitignore-like is what users expect), document it, and set `literal_separator` and `case_insensitive` explicitly.
- A pattern that fails to compile is a startup error. Fail closed.
- Show the effective list: print the files currently matched by each rule at startup or with a command.
- Build secret defaults into the binary (`.env`, `.env.*` except `.env.example`, `*.pem`, `*.key`, `id_*`, `.npmrc`, `.pypirc`, `.netrc`, cloud credential files); config may add, not remove.
- For enforcement scans, turn all `ignore` filters off.
- Table-test the matcher with case, nesting, dotfile and Unicode variants.

**Warning signs:**
A rule that matches zero files; no test with a nested or upper-case path.

**Phase to address:**
Phase 2 (secrets), Phase 3 (locks)

---

### Pitfall 7: The repo, or the model, can rewrite the rules

**What goes wrong:**
The model edits `.kode/` config to unlock a path or to replace a check with a shell command. Or a cloned repo ships a `.kode/` check command that runs the moment kode finishes its first edit. Or a repo `.env` overrides the API base URL and the key is sent to an attacker.

**Why it happens:**
Config in the repo feels like ordinary project data. It is executable policy.

**Evidence:** [DOCS]
Claude Code: repo settings redirected API traffic before the trust prompt (CVE-2026-21852); hooks injected through a settings file that did not exist at sandbox start (CVE-2026-25725); trust dialog bypasses (CVE-2026-33068, CVE-2026-40068); commands run before the trust dialog (CVE-2025-59536).

**How to avoid:**
- Hard-code `.kode/**`, `.git/**` and similar agent and editor config as never writable, including when the file does not yet exist. Not configurable.
- Load rules and checks once at session start, from the real repo, into memory. Never re-read from the worktree.
- First run in a repo, or after config changes (hash it): print every check command and locked rule and require approval. Store the approval outside the repo.
- API keys and endpoints come only from the process environment or the user's own config directory. Never load the repo's `.env`. This is tempting because kode's own dev setup uses one.
- `knowledge.md` is instructions from the repo author; it must never be able to loosen a guardrail.

**Warning signs:**
`dotenvy::dotenv()` in `main`; config read inside the check runner.

**Phase to address:**
Phase 1 (key loading), Phase 3 (self-protection), Phase 4 (check trust prompt)

---

### Pitfall 8: Harness-side git runs attacker-controlled programs

**What goes wrong:**
kode runs `git status` or `git diff` on the host to check the model's work, and git executes a command the model placed in config. The sandbox is bypassed by the verifier itself.

**Why it happens:**
Config and hooks are shared across worktrees, and git treats several settings as programs to run.

**Evidence:**
From inside a worktree, setting `core.fsmonitor`, adding a hook under the common git dir, or adding a clean filter through `info/attributes` each executed a command on the next git operation [TESTED]. Real cases: Cursor CVE-2026-26268 [REPORT]; "GitSpawn" (`core.fsmonitor`) and Codex CVE-2026-19592 [REPORT]; Claude Code worktree confusion CVE-2026-55607 [DOCS].

**The diff check can also be blinded:** [TESTED]
- `git status --porcelain` shows nothing for a new file under a locked directory if it matches `.gitignore`.
- `git update-index --assume-unchanged` hides an edit to a locked file from both `status` and `diff`.
- A line in `.git/info/exclude` hides a new locked file.

**How to avoid:**
- Never give the container the git directory. The worktree's `.git` is a pointer to an absolute host path [TESTED]; leave it dangling. Commands that need git will fail; document that rather than mounting the common dir.
- Do not implement the lock check with `git status`. Walk the filesystem in Rust and compare content hashes and types against a manifest taken before the command, with all ignore filtering off. Report added, removed, modified, type-changed and symlink entries.
- Apply changes back by copying approved regular files yourself; refuse symlinks, `.git` entries and anything outside declared scope.
- Where git is still run: `-c core.hooksPath=/dev/null -c core.fsmonitor=false`, `--no-ext-diff --no-textconv`, `-z` output, system git by absolute path (not one found inside the repo, CVE-2026-88066). Flags do not cover every setting (filters), so keep the model away from git config.
- Without a container, snapshot the git config and hooks and abort if they change.

**Warning signs:**
`Command::new("git")` in more than one module; a diff check with no test for an ignored file.

**Phase to address:**
Phase 4 (Phase 3 for `.git/**` write blocking)

---

### Pitfall 9: The worktree is not the user's working copy

**What goes wrong:**
Checks fail or pass against stale code. Uncommitted work is missing, then overwritten when results are copied back. Tests cannot import dependencies. A crashed session leaves worktrees and branches behind.

**Why it happens:**
`git worktree add` checks out a commit, nothing else.

**Evidence:** [TESTED]
Uncommitted modifications, untracked files and ignored directories (`node_modules`) were absent; a submodule directory was present but empty; `worktree remove` refused a dirty worktree. Git documents submodule support with worktrees as incomplete and not recommended [DOCS].

**How to avoid:**
- Seed the worktree with the user's current tracked changes and untracked non-ignored, non-secret files, and record a hash per file.
- On apply-back, if the real file no longer matches the recorded hash, stop and show a conflict. Never overwrite.
- Run `after_edit` checks on the worktree only after syncing the approved edit into it. Decide in Phase 3 that file tools take a workspace root, so Phase 4 can move it.
- Handle: not a git repo, repo with no commits, detached HEAD, mid-rebase, repo root differing from cwd. A stranger trying kode in a fresh folder hits the first two.
- Submodules and LFS: detect and state that they are unsupported in v1, or initialise them explicitly.
- Dependencies: do not mount the host `.venv` or `node_modules` (host-specific paths and binaries break in the container). Build them inside the container into a named volume (also for `target/`).
- Create worktrees with `--detach` under a kode cache directory, record them, and prune leftovers at startup.

**Warning signs:**
"Works in my repo" where the tree is clean and pure Python; a growing list in `git worktree list`.

**Phase to address:**
Phase 4 (workspace-root abstraction in Phase 3)

---

### Pitfall 10: Secrets reach the model by a side door

**What goes wrong:**
The read tool refuses `.env`, but the key arrives through search results, a command's output, the environment, git history, a stack trace or a test failure message. Once in history it is sent to two providers, and on Gemini's unpaid tier may be read by human reviewers and used to improve products [DOCS].

**Why it happens:**
Protection is attached to one tool instead of to everything that leaves the machine.

**Paths to close:**

| Path | Fix |
|------|-----|
| Search/grep and listing tools | Same `resolve` and secret filter; never search secret files |
| Child processes inherit `GEMINI_API_KEY` / `GROQ_API_KEY` (Rust `Command` default) | `env_clear()`, pass an allowlist; same for checks and git |
| `env`, `cat` in an unsandboxed command | Approval only; say so in docs |
| Git history (`git show`, `git log -p`) | No git dir in the container; if a git tool is added later, filter secret paths |
| Secrets tracked in git, present in the worktree | Do not check them out (sparse checkout) or mask them; exclude them from apply-back so omission is not copied as a deletion |
| Secrets in ordinary files (`config.yaml`) | Redact outbound text: exact values harvested from secret files and known key formats. Defence in depth only |
| `knowledge.md`, error messages, debug logs | Redact at the single point where requests are built |

**Docker masking detail:** [TESTED]
Masking a path that does not exist creates an empty root-owned file in the host directory. Mask only files that exist, and have the diff check expect the mask points. Masks are fixed at container start, so secrets created later are not covered.

**How to avoid:**
Put one `sanitize()` on the only road into the provider request, applied to every tool result.

**Warning signs:**
A test that plants a fake canary value in a secret file and greps the outgoing request body does not exist yet.

**Phase to address:**
Phase 2 (tools, outbound redaction), Phase 4 (environment, worktree, container)

---

### Pitfall 11: Approval prompts that do not protect

**What goes wrong:**
The user approves something other than what runs: terminal escape codes hide part of a command, a long command is cut off, buffered keystrokes answer the prompt, or a "safe command" list lets `grep x; curl ...` through.

**Why it happens:**
The prompt is treated as UI, not as the security boundary it is for users without Docker.

**Evidence:**
Gemini CLI ran a chained `env | curl` after a README injection because only the first command was checked against the allow list (fixed v0.1.14) [REPORT]. Claude Code has a long run of command-parsing bypass advisories (`echo`, `find`, `sed`, `rg`) [DOCS].

**How to avoid:**
- Keep the settled rule: no allow list, no persistent approval, one `[y/N]` per command. Do not add "read-only commands are auto-approved".
- Show the exact string that will be executed, with control characters escaped, never truncated.
- Flush pending input before prompting. Default No. EOF or non-TTY means No.
- Apply the same escaping to model text and diffs printed to the terminal.
- Repo text is untrusted data. Assume injection succeeds and make sure the harness limits hold anyway.

**Warning signs:**
Any code that parses a shell string to decide whether it is safe.

**Phase to address:**
Phase 3 (diff display), Phase 4 (command approval)

---

### Pitfall 12: Docker integration that works on one machine

**What goes wrong:**
"Permission denied" on every file (SELinux), root-owned files in the repo, containers that keep running after Ctrl-C, a silent switch to running on the host, or a first run that hangs for minutes pulling an image that then lacks `ruff`.

**Why it happens:**
Docker is many setups: Docker CE, Fedora's moby-engine, Podman posing as `docker`, rootless mode, Docker Desktop's Linux VM.

**Specifics and fixes:**

| Issue | Fix |
|-------|-----|
| SELinux: Docker CE on the tested Fedora machine does not list `selinux` in `docker info` security options, so unlabeled mounts worked [TESTED]. Where the engine does enforce it (expected with Podman and Fedora's `moby-engine`), unlabeled bind mounts are denied [UNVERIFIED] | Detect with `docker info` security options. Add `:z` only to kode-owned directories. Never relabel the user's repo or home; Docker warns `:Z` on system paths can break the host [DOCS] |
| Container writes are `root:root` on the host [TESTED] | `--user $(id -u):$(id -g)` and `-e HOME=/tmp`. Rootless Docker and Podman map IDs differently (`--userns=keep-id`) [UNVERIFIED] |
| Killing the `docker run` client left the container running [TESTED] | Name and label every container, `--rm`, `docker rm -f` on timeout and Ctrl-C, sweep labelled leftovers at startup |
| `-v` creates missing sources as directories [DOCS] | Prefer `--mount`; check sources exist |
| Recursive read-only needs kernel 5.12+ [DOCS] | Probe at startup: try writing a locked path |
| Overlapping mounts and nested locks (F2) | Order parent before child; rely on the diff check |
| Hardening | `--network none --cap-drop ALL --security-opt no-new-privileges --pids-limit --memory`; never mount the Docker socket |
| Docker Desktop (macOS/Windows) | Bind mounts go through a VM; expect slower file IO and case-insensitive host paths [UNVERIFIED for speed] |
| Missing tools in image | Per-repo `image` setting; preflight each check binary; exit 125/126/127 is a harness error shown to the user, not fed to the model as a test failure |
| Network off blocks dependency install | A separate, user-approved setup step with network, writing to volumes; source mounted read-only, secrets absent. Install scripts are arbitrary code |
| Slow first run | Small default image, pull with visible progress before the first prompt that needs it |

- Fail closed: decide the backend once at startup, print it, and if Docker dies mid-session stop with an error. Never fall back to the host silently.

**Warning signs:**
`ls -l` shows root files; `docker ps` non-empty after exit; loop breaker reporting "command not found".

**Phase to address:**
Phase 4

---

### Pitfall 13: Context pruning that removes the thing still needed

**What goes wrong:**
The model re-reads the same file repeatedly, edits from memory of a pruned file, forgets the user's answer or a block reason, or the API rejects the rewritten history.

**Why it happens:**
Pruning is by age or size only, or old messages are deleted rather than their contents replaced.

**What the evidence supports:**
Replacing old tool output with placeholders matched or beat LLM summarisation on SWE-bench Verified at about half the cost of keeping everything (Lindenbauer et al., arXiv 2508.21433) [DOCS]. The planned one-line summaries are a sound choice.

**How to avoid:**
- Replace only tool result bodies. Keep the call, its arguments, IDs, signatures and thought blocks intact.
- Make the placeholder useful and honest: path, line range, size, key symbols, and "re-read before editing".
- Never prune: system prompt, `knowledge.md`, user messages, clarify answers, declared scope, guardrail blocks, the latest error.
- After a write or command, mark earlier reads of changed files stale.
- Edits require the current content hash of a file read since its last change.
- Prune in batches at a threshold, not every turn, so provider prompt caching keeps a stable prefix. Keep the tool list constant; Gemini documents that changing tools invalidates the cache [DOCS].
- Read by line range and cap tool output; one large file can exceed an 8k budget by itself.
- Log re-reads of pruned files as the health metric.

**Warning signs:**
Same path read three or more times in a task; edit "old text not found" errors.

**Phase to address:**
Phase 2

---

### Pitfall 14: Loop breaker that fires early, late or on the wrong thing

**What goes wrong:**
Early: file 1 of 3 is edited, mypy errors because file 2 is not updated, file 2 is a different file, the same error appears again, kode stops. Or the repo already had a type error. Late: two errors alternate forever, a line number shifts so "same" never matches, or the model repeats a read or a blocked write without any check running.

**Why it happens:**
"Same error" is compared as raw text, and check runs are counted instead of attempts to fix.

**How to avoid:**
- Take a baseline check run before the first edit; subtract it. Tell the user about pre-existing errors.
- Parse to a fingerprint: check name, file, error code, message with numbers, temp paths and timing removed. Do not include line numbers. Compare sets, not whole output.
- Run checks after each edit (the settled rule), but count a repeat only when the model has finished its batch and then attempted a fix for that fingerprint.
- Keep a short history so A, B, A, B is caught.
- Separate counters for: identical tool call repeated, repeated guardrail block, malformed tool calls, check could not run (never a model failure).
- Add hard caps per user turn: tool steps, provider requests, spend. These catch what fingerprints miss and protect daily quota.
- On stop, print the error, location and attempts, and let one user sentence resume with counters reset.

**Warning signs:**
Breaker trips during any multi-file rename test; no transcript tests for it.

**Phase to address:**
Phase 4 (hard caps from Phase 2, when the loop first exists)

---

### Pitfall 15: A clarify gate that annoys users or that models step around

**What goes wrong:**
The user gets questionnaires for typo fixes and prefixes everything with `/fast`. The model learns that "one file, no questions" unlocks and always declares that. Each forgotten test file re-locks and restarts the interview. After unlocking, a shell command writes wherever it likes.

**Why it happens:**
The gate is prompt text plus a flag, and friction is paid on every task.

**How to avoid:**
- Gate state is a Rust enum (`ReadOnly`, `AwaitingAnswers`, `Unlocked{files}`), changed only by user input and a typed declare call. Plain prose questions from the model must also count as "not unlocked".
- Scope entries are resolved, specific files: no globs, directories or repo root; cap the count.
- Two or more files with no questions: show the list, one keypress to confirm.
- An undeclared file asks "add `tests/test_x.py` to scope? [y/N]", not a fresh interview. Keep answers already given.
- `/fast` is recognised only as a prefix of what the user typed, never in file, tool or model text, and lasts one request.
- In `ReadOnly`, mount the worktree read-only for commands; after commands, reject changes outside declared scope.
- Keep edit tools in the tool list while locked and return a clear refusal (stable cache; removing them can produce Groq 400s for calls to absent tools [REPORT]).
- Questions: at most three, concrete, each with options; do not ask what the code or `knowledge.md` answers.
- Measure: how often the gate asked, was bypassed, or re-locked.

**Warning signs:**
You use `/fast` yourself by habit; declared scope differs from files in the final diff.

**Phase to address:**
Phase 3 (command enforcement in Phase 4)

---

### Pitfall 16: Fighting Rust instead of building the guardrails

**What goes wrong:**
Weeks go into generic provider traits, lifetimes in message types and async structure. Then Ctrl-C hangs, child processes linger, or the program deadlocks on a command with lots of output.

**Why it happens:**
Python habits (shared mutable references, casual async) meet the borrow checker, and abstraction is added before there are two real cases.

**Specific traps:**
- `tokio::io::stdin` uses an uncancellable blocking read; use a dedicated input thread [DOCS].
- `kill_on_drop` is off by default; dropped children keep running [DOCS].
- Waiting on a child before draining both pipes deadlocks on large output.
- `std::process`, `std::fs` walks or `thread::sleep` inside async tasks stall streaming.
- Holding a `std::sync::Mutex` guard across `.await`.
- `async fn` in traits is not usable as `dyn Trait` without extra work [UNVERIFIED for the current compiler].

**How to avoid:**
- `enum Provider { Gemini, Groq }` with a `match`, no trait until a third case.
- Owned `String`s in message types; `clone()` freely. Network latency dwarfs it.
- One agent task, sequential tool execution, channels only for input and Ctrl-C.
- `anyhow` for errors, plus a small typed enum only where code branches (provider errors, guardrail blocks). No `unwrap` outside tests.
- A library crate for guardrail logic with table tests; this is where Rust pays off.
- Defer: plugin system, generic tool registry, multi-crate workspace, TUI-ready event bus.

**Warning signs:**
`Arc<Mutex<...>>` or `'a` appearing in many signatures; a phase with refactors and no user-visible change.

**Phase to address:**
Phase 1

---

### Pitfall 17: Public release that fails on the first try or leaks a key

**What goes wrong:**
Install needs a compiler toolchain, the README's model ID no longer exists, the key setup is out of date, a bug report pastes a log containing the key, or a macOS user gets protections that were only tested on Linux.

**Why it happens:**
The author's machine already has everything.

**Specifics:**
- Model IDs expire. Groq removed `llama-3.3-70b-versatile` and `llama-3.1-8b-instant` on 2026-08-16; Gemini has deprecated `gemini-4-argon` and silently reroutes some older IDs [DOCS]. Keep IDs in config, show the model actually used, and give a clear message on "model not found".
- Gemini moved to "auth keys" in 2026 and rejects unrestricted standard keys [DOCS]. Do not validate or redact keys by an `AIza` prefix only.
- `reqwest` 0.13 defaults to rustls with `aws-lc-rs`, which adds C build requirements [REPORT]. Ship prebuilt binaries so users never compile.
- Put the key in a header (`x-goog-api-key`), not a `?key=` URL that shows in HTTP errors. Do not derive `Debug` on structs holding keys; use a redacting wrapper.
- Unpaid Gemini use: Google says not to submit confidential information, and its terms restrict serving EEA, UK and Swiss users to paid services; users must be 18+ [DOCS]. Say this in the README; get proper advice if unsure how it applies to a bring-your-own-key tool.
- `/cost`: count thinking and cached tokens from API usage fields, label free-tier use as such, and date the price table. Gemini 4 cache pricing changes on 2027-01-12 [DOCS].

**How to avoid:**
- Declare v1 support: Linux, and macOS only if the guardrail tests run there in CI. Windows via WSL or unsupported, said plainly.
- CI builds release binaries and runs the README steps in a clean container.
- A `kode doctor` style startup check: keys present, model reachable, git repo state, sandbox backend, check tools.
- Run secret scanning on the repo and on test fixtures (recorded responses can contain keys) before the first public push.
- Check that the intended package and binary names are free before writing docs around them (not checked here).

**Warning signs:**
No one has installed it on a machine without Rust; fixtures recorded from live calls.

**Phase to address:**
Release (key handling from Phase 1)

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| History stored in one provider's wire format | Faster Phase 1 | Rewrite when fallback and signatures arrive | Never |
| Tools take `String` paths and call `std::fs` | Quick tools | Every guardrail must be retrofitted; bypasses hide | Never |
| Hard-coded model IDs and limits | Simple | Breaks on a deprecation date | Phase 1 only, in one constants file |
| Character count / 4 as token estimate | No tokenizer | Wrong budget, 413s | Acceptable with a safety margin and correction from API usage |
| `git status` as the lock check | Little code | Blind to ignored and assume-unchanged files | Never |
| `generateContent` because examples exist | Quick start | Legacy interface | Only if the chosen crate or spike forces it, recorded as a decision |
| Raw string comparison for "same error" | Easy | False stops and missed loops | Prototype only |
| Skipping the apply-back conflict check | Less code | Destroys user work | Never |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Gemini | Dropping thought blocks/signatures when rebuilding history | Replay opaque data unchanged |
| Gemini | Leaving `store=true` | `store=false`, own the history |
| Gemini | Assuming every listed model is free | Gemini Carbon and Neon are not on the free tier [DOCS]; configure a free-tier model by default |
| Groq | Retrying 413 | Shrink the request |
| Groq | Treating 400 `tool_use_failed` as fatal | Feed back and retry, capped |
| Groq | Assuming `retry-after` always exists | Only set on 429 [DOCS] |
| Docker | Assuming `docker` in PATH means usable | Run `docker info`; report daemon or permission errors |
| Git | Running host git in a model-writable tree | Harden flags; verify with filesystem hashes |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Full checks after every single edit | Long pauses | Per-check timeout, scope to changed files where the repo config allows | Large repos, slow type checkers |
| New container plus dependency install per command | Seconds to minutes per step | Named volumes for dependencies and caches; reuse a session container if cleanup is solid | Any non-trivial project |
| Hashing the whole tree for every diff check | Lag after commands | Hash locked paths plus size/mtime-filtered changes; skip declared dependency volumes, not ignored files generally | Tens of thousands of files |
| Unbounded command output in memory and context | Memory spike, 413 | Cap bytes, keep head and tail, say what was cut | First verbose test run |
| Searching `node_modules`, `target` | Huge results | Exclude from the model's search (not from enforcement scans) | Any JS or Rust repo |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Silent waiting on rate limits | Looks frozen | Countdown and reason |
| Block message without the rule | User cannot fix it | Name the rule, the file and where the rule is defined |
| Unclear sandbox state | User assumes protection that is absent | Banner every session: backend, network, what is not protected |
| Questions for trivial edits | Habitual `/fast` | Short questions, skip when nothing is open |
| Losing work on Ctrl-C | Distrust | First Ctrl-C cancels the turn, second exits, both clean up |

## "Looks Done But Isn't" Checklist

- [ ] **Streaming:** byte-at-a-time and mid-stream error fixtures pass
- [ ] **Fallback:** works after a tool call, in both directions, on a large history
- [ ] **Secret protection:** canary value never appears in any outgoing request (read, search, command, check output, history)
- [ ] **Locks:** tests for case variant, `..`, absolute path, symlink, nested path, rename of parent, new file, gitignored file, assume-unchanged
- [ ] **Worktree:** dirty tree, untracked files, user edits during a session, non-git folder, empty repo
- [ ] **Sandbox:** network really off; host files owned by the user; no container left after Ctrl-C
- [ ] **Unsandboxed:** API keys absent from child environment; EOF answers No
- [ ] **Config trust:** fresh clone with a hostile check command runs nothing without approval
- [ ] **Loop breaker:** no stop on a three-file change; stops on A/B oscillation
- [ ] **Gate:** `/fast` inside a file or model reply does nothing
- [ ] **Release:** clean-machine install following only the README

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Secret sent to a provider | HIGH | Rotate the secret; cannot be recalled; fix path and add canary test |
| Key committed or printed in an issue | HIGH | Revoke at once; history rewriting is not enough |
| Apply-back overwrote user work | HIGH | Save pre-apply copies under the kode cache so there is something to restore; add the hash check |
| Guardrail bypass reported | MEDIUM | Add the case as a test, fix in `resolve` or the diff check, publish an advisory |
| Model retired | LOW | Change config default, release |
| Stale worktrees and containers | LOW | `git worktree prune`; remove labelled containers |
| Provider-shaped history | HIGH | Rewrite the history layer; avoid by design |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1 Provider budgets | 1, 2 | Fallback succeeds with a history near the Gemini budget |
| 2 Mid-turn fallback | 1, 2 | Injected 429 at each stage of a turn |
| 3 Malformed tool calls | 1, 2 | Fixture per finish reason and error |
| 4 Stream parsing | 1 | Byte-split fixtures |
| 5 Path resolution | 2, 3 | Adversarial path table |
| 6 Glob semantics | 2, 3 | Matcher table; matched-files listing |
| 7 Rule tampering and repo config | 1, 3, 4 | Hostile-repo fixture |
| 8 Host git and diff blinding | 4 | Planted fsmonitor, hook, ignored and assume-unchanged cases |
| 9 Worktree divergence | 3 (abstraction), 4 | Dirty-tree and conflict tests |
| 10 Secret side doors | 2, 4 | Canary test |
| 11 Approval prompt | 3, 4 | Escape-code and EOF tests |
| 12 Docker | 4 | Fedora (Docker and Podman) and one Docker Desktop run |
| 13 Pruning | 2 | Re-read count on a long transcript |
| 14 Loop breaker | 2 (caps), 4 | Transcript replay tests |
| 15 Clarify gate | 3, 4 | State machine tests; own usage over a week |
| 16 Rust scope traps | 1 onward | Each phase ends with a usable program |
| 17 Release | 1 (keys), Release | Clean-machine install |

**Phases needing deeper research before planning:**
- **Phase 1:** Interactions API from Rust (crate or hand-rolled), stateless thought blocks, foreign function calls after fallback; live free-tier limits from real accounts.
- **Phase 4:** backend detection across Docker, Podman and Docker Desktop; rootless ID mapping; how to run checks unsandboxed (F4); apply-back design.
- **Phases 2 and 3:** standard patterns, apart from the choice of `cap-std` versus hand-written resolution.

## Sources

**Official documentation**
- Groq: [rate limits](https://console.groq.com/docs/rate-limits), [models](https://console.groq.com/docs/models), [deprecations](https://console.groq.com/docs/deprecations), [local tool calling](https://console.groq.com/docs/tool-use/local-tool-calling)
- Gemini: [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits), [pricing](https://ai.google.dev/gemini-api/docs/pricing), [terms](https://ai.google.dev/gemini-api/terms), [thought signatures](https://aistudio.google.com/docs/thought-signatures?generate-content=true), [thinking](https://ai.google.dev/gemini-api/docs/thinking), [Interactions API](https://ai.google.dev/gemini-api/docs/interactions-overview), [function calling](https://ai.google.dev/gemini-api/docs/function-calling), [API keys](https://ai.google.dev/gemini-api/docs/api-key), [deprecations](https://ai.google.dev/gemini-api/docs/deprecations)
- [git-worktree](https://git-scm.com/docs/git-worktree)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [globset](https://docs.rs/globset/latest/globset/), [ignore WalkBuilder](https://docs.rs/ignore/latest/ignore/struct.WalkBuilder.html), [tokio Command](https://docs.rs/tokio/latest/tokio/process/struct.Command.html), [tokio stdin](https://docs.rs/tokio/latest/tokio/io/fn.stdin.html)

**Advisories and research**
- [Claude Code security advisories](https://github.com/anthropics/claude-code/security/advisories) (CVE IDs cited above)
- [CVE-2025-59944 (Cursor, case sensitivity)](https://nvd.nist.gov/vuln/detail/CVE-2025-59944)
- [The Complexity Trap](https://arxiv.org/abs/2508.21433)

**Community and third-party (lower confidence)**
- [AI coding assistant CVEs 2026](https://www.stingrai.io/blog/ai-coding-assistant-cves-2026), [GitSpawn](https://zerohunt.ai/blog/gitspawn-ai-coding-agents-git-config-rce/), [Codex git config CVE](https://safeguard.sh/resources/blog/openai-codex-cve-2026-19593-git-config-hooks-fsmonitor)
- [Tracebit: Gemini CLI hijack](https://tracebit.com/blog/code-exec-deception-gemini-ai-cli-hijack)
- [Groq tool calling errors](https://community.groq.com/t/tool-calling-errors-on-both-gpt-oss-models/406), [OpenCode repo_browser issue](https://github.com/anomalyco/opencode/issues/3029)
- [Gemini MALFORMED_FUNCTION_CALL report](https://discuss.ai.google.dev/t/malformed-function-call-on-function-response-continuation-with-large-context-gemini-3-1-pro-preview-reproducible/174446)
- [Gemini free tier readings](https://imisofts.com/blog/gemini-api-free-tier-limits/)
- [reqwest 0.13 rustls default](https://seanmonstar.com/blog/reqwest-v013-rustls-default/)

## Open Gaps

- Exact free-tier limits for Gemini text models and Groq models; only an account's limits page is authoritative.
- Interactions API behaviour when history contains function calls made by another provider.
- Podman, rootless Docker, Docker Desktop on macOS/Windows: not tested.
- SELinux-enforcing container engine: not tested; `/dev/null` masking under it is unverified.
- Binary distribution tooling and macOS signing were not researched in depth.

---
*Pitfalls research for: terminal AI coding agent*
*Researched: 2026-12-22*
