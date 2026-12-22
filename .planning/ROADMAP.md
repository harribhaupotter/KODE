# Roadmap: kode

## Overview

kode is built in vertical slices, and each phase ends with a program you can use. Talk gives a streaming chat that asks before it plans. Look lets kode read the repo while keeping secrets out and context small. Touch adds edits, which stay locked until the files are declared and each diff is approved. Run adds commands, required checks and the loop breaker, which completes the core value. A short Release phase then gets v1 onto other people's machines.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Talk** - Streaming chat on Gemini, Groq or Cerebras keys that asks questions before it plans
- [ ] **Phase 2: Look** - kode lists, reads and searches the repo, with team rules loaded, secrets refused and context kept in budget
- [ ] **Phase 3: Touch** - Edits limited to declared files, approved as diffs, blocked on locked files, and reversible
- [ ] **Phase 4: Run** - Sandboxed or approved commands, required checks after every edit, and a loop breaker
- [ ] **Phase 5: Release** - A stranger installs v1 from the README and finishes a first task

## Phase Details

### Phase 1: Talk
**Goal:** As a developer, I want to chat with kode using any key I have, so that my task is clarified before I see a plan.
**Mode:** mvp
**Depends on**: Nothing
**Requirements**: SETUP-01, SETUP-02, CHAT-01, CHAT-02, CHAT-03, CHAT-04, CHAT-05, PROV-01, PROV-02, PROV-04, PROV-05, CLAR-01
**Success Criteria** (what must be TRUE):
  1. User can hold a multi-turn chat with streamed replies in a plain terminal, edit and recall input lines, paste multi-line text, and use `/help`, `/clear`, `/exit` and `--version`
  2. User with any one or more of the three keys, set in the environment or a user-level config file, can chat; without a key, kode names the variable to set and where to get a key, and it never uses keys from the project's `.env`
  3. When Gemini is rate-limited or down, the reply comes from Groq, and from Cerebras only when neither of the others can serve it; kode says which provider is answering and why it switched, goes back to an earlier provider once it is available, and shows tokens and estimated cost per provider with `/cost`
  4. During a reply, Ctrl+C stops it and the next message still works; at the prompt, Ctrl+C clears the input, and a second Ctrl+C or Ctrl+D exits cleanly
  5. Given a vague request, kode asks at most three short questions and waits for the answers before showing a plan

**Research**: Needed before planning. A provider spike should settle:
- whether the Gemini client uses the Interactions API or the OpenAI-compatible endpoint
- whether a conversation survives moving between Gemini, Groq and Cerebras with a tool call on each
- the real free limits, read from live accounts
- how closely Cerebras matches the Groq client. Cerebras was added after the research, so its limits, errors, usage fields and streamed tool calls are unchecked. Its endpoint is `https://api.cerebras.ai/v1/chat/completions`, with `gpt-oss-120b` available

**Notes**:
- The clarify gate is not enforced yet. In this phase kode asks questions through a structured tool, so the three-question limit is checked in code, but only the prompt stops the model from planning early. Enforcement starts in Phase 3, when there are edits to block.
- Build a scripted fake provider first. Automated tests use it instead of live APIs.
- Store history with tool calls from the start, because later phases depend on it.
- A long chat can exceed Groq's free limit until Phase 2 fits context to each provider. Show a clear message; do not resend the same request to Groq.
- The README tells people to copy `.env.example` to `.env` and run kode. That stops working once kode ignores the project's `.env`, so update those steps in this phase.

**Plans**: TBD

### Phase 2: Look
**Goal:** As a developer, I want to have kode read my repo within a set budget, so that its answers fit my code and team rules.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: PROV-03, CTX-01, CTX-02, CTX-03, CTX-05, PROT-01, CHECK-05
**Success Criteria** (what must be TRUE):
  1. User can ask a question about the repo, watch each list, read and search action as it happens, and get an answer based on those files
  2. At the start of every session, kode reports that it loaded `.kode/knowledge.md` and the root `AGENTS.md`, and its answers still follow them late in a long session
  3. With no configuration, kode visibly refuses to read secret files such as `.env` and private keys, including through a symlink, and leaves them out of search results
  4. After each turn, user sees context used against the budget and how many old reads were pruned to one-line summaries, and a long session still works when it moves to Groq on a free key
  5. When the provider switches mid-task, the task continues without repeating finished tool calls; a request that runs too long stops at the configured number of model steps and says so

**Research**: Light. The patterns are well documented. Check whether Gemini accepts history with pruned tool results, and choose between the `cap-std` crate and hand-written path resolution.

**Notes**:
- Every path goes through one check before any file tool uses it. Phases 3 and 4 reuse that check for edits and commands.
- When a request is too large for Groq, shrink it to fit first. Move to Cerebras only if it still cannot be served.
- Pruning is built here. The rule that kode re-reads a pruned file before editing it arrives with edits in Phase 3, so CTX-04 is completed there.

**Plans**: TBD

### Phase 3: Touch
**Goal:** As a developer, I want to approve each edit as a diff, so that kode changes only the files I agreed to.
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: CLAR-02, CLAR-03, CLAR-04, CTX-04, PROT-03, EDIT-01, EDIT-02, EDIT-03, EDIT-04
**Success Criteria** (what must be TRUE):
  1. kode cannot edit until it has declared its files: one file with no questions unlocks by itself, at most once per task; several files with no questions need one confirmation; open questions must be answered first; a file outside the list needs the user's yes
  2. User sees every change as a diff and approves or rejects it, with an optional reason, before it reaches the real repo; if a file's contents were pruned, kode reads it again before proposing the edit
  3. User's uncommitted work is included in what kode edits and is never lost: `/undo` reverts only kode's last applied change, and Ctrl+C mid-turn discards only kode's unapplied edits
  4. An edit to a locked file, directly or through a symlink, is blocked with a message naming the file and the rule; `.kode/**` and `.git/**` stay locked whatever the config says
  5. User can start a task with `/fast` to skip the questions and file list for that task only, while locks, secret protection and diff approval still apply

**Research**: Light. Check how to copy uncommitted and untracked files into the worktree, and how to detect that a real file changed before kode applies an edit.

**Notes**:
- This is the first phase where the clarify gate is enforced in code.
- Edits happen in a separate git worktree from this phase on, and one function is the only way changes reach the real repo. This needs git but not Docker. PROJECT.md lists the worktree under Run; the research recommends building it here so edits are not rewritten in Phase 4.
- The edit tool must also refuse secret files.
- Decide what the user sees in a folder that is not a git repo, or in a repo with no commits.
- `/clear` also clears the declared file list.

**Plans**: TBD

### Phase 4: Run
**Goal:** As a developer, I want to have kode run commands and checks under my rules, so that its edits are tested and my locks hold.
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: SETUP-03, CLAR-05, PROT-02, PROT-04, RUN-01, RUN-02, RUN-03, RUN-04, RUN-05, RUN-06, CHECK-01, CHECK-02, CHECK-03, CHECK-04
**Success Criteria** (what must be TRUE):
  1. With Docker available, commands run in a container with network off, locked paths read-only and secret files absent or masked; without it, every command asks its own `[y/N]` and there is no way to approve all. Commands never see kode's API keys either way
  2. File changes made by a command pass the same lock, declared-file and diff checks as edits, so changing a locked file with a shell command, rename or symlink is blocked with a message naming the file and the rule
  3. After every model step that changed files, the repo's `after_edit` checks run and neither the model nor `/fast` can skip them. User approves the check commands before first use and again if they change; without a container, each check also asks `[y/N]`, and a declined one shows as "not run"
  4. kode stops when the same error survives a fix attempt twice in a row and shows the error, its location and what was tried; Ctrl+C stops a running command, its child processes and its container
  5. Starting from a commented example config, user can set locks, secrets, checks, container image, model names and context budgets, and can supply dependencies and safe test values so checks pass with network off and secrets masked

**Research**: Needed before planning. It should settle:
- detecting Docker, Podman and Docker Desktop, and file ownership in rootless setups
- SELinux behaviour, tested early because the development machine runs Fedora
- how dependencies get installed when network is off by default
- how command changes are detected, since `git status` misses ignored files

**Notes**:
- Build commands without a container first. Every user without Docker needs that path, and it is simpler.
- The lock check compares files before and after each command. Read-only mounts are only an early warning, because renaming a parent folder gets around them.
- Without a container, an approved command can still write to the real repo by absolute path. kode can detect and report a changed locked file, but cannot prevent the write. Settle in planning how PROT-02 is met in that case, and state the limit in the docs.
- If Docker fails mid-session, stop with an error. Never fall back to running on the host silently.
- Final test: the reference session in PROJECT.md runs from start to finish, including the blocked migration and the loop breaker stop.

**Plans**: TBD

### Phase 5: Release
**Goal:** As a new user, I want to install kode from the README, so that I can finish a first task knowing its limits.
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: SETUP-04, SETUP-05
**Success Criteria** (what must be TRUE):
  1. On a clean Linux machine and a clean Mac, someone following only the README installs kode without cloning the repo and completes a first task
  2. That first task also works with a single key and without Docker
  3. Before adding a key, the reader can learn from the README what free keys allow, how providers may use their code, and what is not protected without Docker

**Research**: Light. Release tooling is documented, but macOS signing was not researched, and the provider terms must be checked again before they are described in the README.

**Notes**:
- Why this is separate: Run already carries 14 requirements and the least tested technology. Installers, a Mac test and the README are different work, and they can only be tested once Run is finished.
- macOS is claimed only if the guardrail tests also pass there.
- Check that the package name is free, and scan the repo and test fixtures for keys before publishing.

**Plans**: TBD

## Requirements That Span Phases

Each requirement belongs to the phase where it becomes fully true. These start earlier, and the earlier phase must still build its part.

| Requirement | Completed in | Built earlier |
|-------------|--------------|---------------|
| PROV-03 | Phase 2 | Phase 1: the switch notice, and history that can carry tool calls between providers |
| CTX-04 | Phase 3 | Phase 2: pruning old reads to one-line summaries |
| CLAR-05 | Phase 4 | Phase 3: `/fast` skips questions and the file list; locks, secrets and diffs still apply |
| PROT-02 | Phase 4 | Phase 2: the shared path check. Phase 3: locks enforced on edits, including symlinks and renames |
| PROT-04 | Phase 4 | Phase 1: keys kept out of logs and model requests |
| SETUP-03 | Phase 4 | Phase 1: model names. Phase 2: secrets, context budgets and the step limit. Phase 3: locks |

## Progress

**Execution Order:**
Phases execute in numeric order: 1, 2, 3, 4, 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Talk | 0/TBD | Not started | - |
| 2. Look | 0/TBD | Not started | - |
| 3. Touch | 0/TBD | Not started | - |
| 4. Run | 0/TBD | Not started | - |
| 5. Release | 0/TBD | Not started | - |
