# Requirements: kode

**Defined:** 2026-12-22
**Core Value:** The harness, not the model, enforces the rules: clarify before editing, never write locked files, never expose secret files, always run the required checks, and stop when stuck.

## v1 Requirements

### Setup

- [ ] **SETUP-01**: User can supply API keys through environment variables or a user-level config file, and kode never loads keys from the `.env` of the project it is working on
- [ ] **SETUP-02**: User without a usable key sees which variable to set and where to get a key; kode works with any one or any combination of Gemini, Groq and Cerebras keys, skipping providers without a key
- [ ] **SETUP-03**: User can configure locks, secrets, checks, container image, model names and context budgets in config files, with a commented example
- [ ] **SETUP-04**: User on Linux or macOS can install kode from the README without cloning the repo and complete a first task
- [ ] **SETUP-05**: User can read in the README what free keys allow, how providers may use their code, and what is not protected without Docker

### Chat

- [ ] **CHAT-01**: User can hold a multi-turn chat with streamed replies in a plain terminal
- [ ] **CHAT-02**: User can edit input lines, recall history and paste multi-line text
- [ ] **CHAT-03**: User can use `/help`, `/clear`, `/exit` and `--version`
- [ ] **CHAT-04**: At the prompt, Ctrl+C clears the input; a second Ctrl+C or Ctrl+D exits cleanly
- [ ] **CHAT-05**: During a reply, Ctrl+C aborts the request and returns to the prompt with the conversation still usable

### Providers

- [ ] **PROV-01**: User's requests go to Gemini first and move to Groq when Gemini is rate-limited or unavailable
- [ ] **PROV-02**: User's requests go to Cerebras only when neither Gemini nor Groq can serve them or has a key
- [ ] **PROV-03**: User sees which provider is answering and why it switched, and the task continues without repeating completed tool calls
- [ ] **PROV-04**: User can see tokens and estimated cost per provider with `/cost`
- [ ] **PROV-05**: User's requests return to an earlier provider in the order once it is available again

### Clarify

- [ ] **CLAR-01**: User is asked at most three short questions at a time, before kode shows a plan
- [ ] **CLAR-02**: User's files cannot be edited until the model has declared the files it will change; one file with no questions unlocks automatically, at most once per task
- [ ] **CLAR-03**: User sees the file list and confirms once when a task covers several files but has no questions
- [ ] **CLAR-04**: User is asked before kode changes any file outside the declared list
- [ ] **CLAR-05**: User can start a task with `/fast` to skip the questions and file list for that task only; locks, secrets, diffs, checks and command approval still apply

### Context

- [ ] **CTX-01**: User can have kode list, read and search files in the repo, with each action shown
- [ ] **CTX-02**: User's `.kode/knowledge.md` and root `AGENTS.md` are loaded every session, reported at start, and never pruned
- [ ] **CTX-03**: User sees context use against the budget after each turn
- [ ] **CTX-04**: User's old file reads are pruned to one-line summaries, and kode must re-read a pruned file before editing it
- [ ] **CTX-05**: User's context is fitted to each provider's own limit before a request is sent, including Groq's free limit

### Protection

- [ ] **PROT-01**: User's secret files are refused by every file tool and left out of search results, with common secret patterns covered by default
- [ ] **PROT-02**: User's locked files cannot be changed by any route kode controls, including symlinks, renames and shell commands; the block names the file and rule
- [ ] **PROT-03**: User's `.kode/**` and `.git/**` are always locked and cannot be unlocked through config
- [ ] **PROT-04**: User's API keys never appear in logs, model requests or the environment of commands kode runs

### Editing

- [ ] **EDIT-01**: User sees every change as a diff and approves or rejects it, with an optional reason, before it reaches the real repo
- [ ] **EDIT-02**: User's uncommitted work is included in the worktree and never overwritten or discarded
- [ ] **EDIT-03**: User can revert kode's last applied change with `/undo`
- [ ] **EDIT-04**: User who presses Ctrl+C mid-turn has that turn's unapplied worktree edits discarded

### Running

- [ ] **RUN-01**: User's commands run in a Docker container when Docker is available, with network off by default
- [ ] **RUN-02**: User without a container approves every command separately with `[y/N]`, with no way to approve all
- [ ] **RUN-03**: User's container has locked paths mounted read-only and secret files omitted or masked
- [ ] **RUN-04**: User's file changes made by commands pass the same lock, scope and diff checks as edits
- [ ] **RUN-05**: User who presses Ctrl+C stops the running command, its child processes and its container
- [ ] **RUN-06**: User can provide dependencies and safe test values so checks work with network off and secrets masked

### Checks

- [ ] **CHECK-01**: User's `after_edit` checks run after every model step that changed files, and the model cannot skip them
- [ ] **CHECK-02**: User without a container approves each check with `[y/N]`; a declined check shows as "not run", never as passed
- [ ] **CHECK-03**: User approves a repo's check commands once before first use, and again if they change
- [ ] **CHECK-04**: User sees kode stop when the same error survives a fix attempt twice in a row, with its location and what was tried
- [ ] **CHECK-05**: User's request stops at a configurable maximum number of model steps

## v2 Requirements

- **FACE-01**: User can work in a full Ratatui interface with a context side panel
- **SAND-01**: User can run commands in a microVM
- **SAND-02**: User can restrict network access through a host-side proxy
- **SESS-01**: User can save and resume sessions
- **AGNT-01**: User can delegate work to sub-agents
- **AGNT-02**: kode can edit itself
- **AUTO-01**: User can run one prompt from a script with `kode -p`

## Out of Scope

| Feature | Reason |
|---------|--------|
| "Approve all" or "don't ask again" for unsandboxed commands | Removes the only protection those users have |
| LLM classifier for the clarify gate or loop breaker | Adds cost and latency, and is not deterministic |
| Windows in v1 | Shell, masking and user handling all differ; Linux is the baseline, macOS supported |
| MCP, plugins and hooks in v1 | Third-party tools could bypass locks and secret protection |
| Web fetch or search tool | Prompt injection and data leaving the machine |
| Automatic commits | Writes to the user's git history unasked; `/undo` covers recovery |

## Traceability

Each requirement is mapped to the phase where it becomes fully true. ROADMAP.md lists the ones that start in an earlier phase.

| Requirement | Phase | Status |
|-------------|-------|--------|
| SETUP-01 | Phase 1 | Pending |
| SETUP-02 | Phase 1 | Pending |
| SETUP-03 | Phase 4 | Pending |
| SETUP-04 | Phase 5 | Pending |
| SETUP-05 | Phase 5 | Pending |
| CHAT-01 | Phase 1 | Pending |
| CHAT-02 | Phase 1 | Pending |
| CHAT-03 | Phase 1 | Pending |
| CHAT-04 | Phase 1 | Pending |
| CHAT-05 | Phase 1 | Pending |
| PROV-01 | Phase 1 | Pending |
| PROV-02 | Phase 1 | Pending |
| PROV-03 | Phase 2 | Pending |
| PROV-04 | Phase 1 | Pending |
| PROV-05 | Phase 1 | Pending |
| CLAR-01 | Phase 1 | Pending |
| CLAR-02 | Phase 3 | Pending |
| CLAR-03 | Phase 3 | Pending |
| CLAR-04 | Phase 3 | Pending |
| CLAR-05 | Phase 4 | Pending |
| CTX-01 | Phase 2 | Pending |
| CTX-02 | Phase 2 | Pending |
| CTX-03 | Phase 2 | Pending |
| CTX-04 | Phase 3 | Pending |
| CTX-05 | Phase 2 | Pending |
| PROT-01 | Phase 2 | Pending |
| PROT-02 | Phase 4 | Pending |
| PROT-03 | Phase 3 | Pending |
| PROT-04 | Phase 4 | Pending |
| EDIT-01 | Phase 3 | Pending |
| EDIT-02 | Phase 3 | Pending |
| EDIT-03 | Phase 3 | Pending |
| EDIT-04 | Phase 3 | Pending |
| RUN-01 | Phase 4 | Pending |
| RUN-02 | Phase 4 | Pending |
| RUN-03 | Phase 4 | Pending |
| RUN-04 | Phase 4 | Pending |
| RUN-05 | Phase 4 | Pending |
| RUN-06 | Phase 4 | Pending |
| CHECK-01 | Phase 4 | Pending |
| CHECK-02 | Phase 4 | Pending |
| CHECK-03 | Phase 4 | Pending |
| CHECK-04 | Phase 4 | Pending |
| CHECK-05 | Phase 2 | Pending |

**Coverage:**
- v1 requirements: 44 total
- Mapped to phases: 44
- Unmapped: 0

---
*Requirements defined: 2026-12-22*
*Last updated: 2026-12-22 after roadmap creation*
