# 🤖 Agent Workflows Framework

A lightweight, portable architecture for orchestrating **AI Coding Agents (Claude Code / Cursor)** in multi-repository setups.

This framework decouples high-level architectural planning on the host machine from isolated, runtime-bound execution inside **DevContainers**.

---

## 🏛️ Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ HOST MACHINE (ad-parent Workspace)                                      │
│                                                                         │
│  [ Parent Orchestrator Agent ]                                          │
│   ├── Reads global architecture & domain context                        │
│   ├── Inspects company ADRs via `gh` CLI                                │
│   ├── Publishes accepted plans to Jira (Parent User Story & Subtasks)   │
│   ├── Generates task directories & contracts for child modules          │
│   └── Reviews the child's work (read-only on source code)               │
└────────────────────┬────────────────────────────────────────────────────┘
                     │ Writes `implementation.md` & contracts
                     ▲ Reads Sections 4 & 5 (log + review thread)
                     ▼ `.claude/implementations/<SUBTASK-ID>-<keyword>/`
┌─────────────────────────────────────────────────────────────────────────┐
│ DEVCONTAINER (e.g., ad-backend-quotation Submodule)                     │
│                                                                         │
│  [ Child Execution Agent ]                                              │
│   ├── Runs inside Docker / DevContainer runtime (Python, Pytest, etc.)  │
│   ├── Operates in Planned (default) or Direct mode                      │
│   ├── Reads `implementation.md` & co-located specs (Swagger, JSONs)     │
│   ├── Follows Add -> Migrate -> Remove refactoring pattern              │
│   ├── Follows strict TDD (Red -> Green -> Refactor)                     │
│   ├── Answers parent review feedback in Section 5                       │
│   └── Validates Black-Box Test Contracts (No tailored assertions)       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```text
agent-workflows/
├── README.md                           # Framework documentation
├── setup.sh                            # Workspace initialization script
├── templates/
│   └── implementation.md               # Task contract & execution log template
└── rules/
    ├── orchestrator.md                 # Rules for the Host / Parent Orchestrator
    └── container.md                    # Rules for DevContainer / Child Agents
```

---

## ⚡ Setup & Installation

The `setup.sh` script initializes target workspace directories by copying the appropriate parent and child agent rules and preparing task workspace folders.

### 1. Clone your personal workflows repository

```bash
git clone git@github.com:your-username/agent-workflows.git ~/agent-workflows
```

### 2. Configure target submodules in `setup.sh`

Open `setup.sh` and update the `CHILD_MODULES` array with your workspace submodules:

```bash
CHILD_MODULES=(
  "ad-backend"
  "ad-backend-quotation"
  "ad-openai-poc"
  "qida_videocalls"
)
```

### 3. Run the setup script targeting your workspace

The argument is the **name** of the workspace directory (default: `ad-parent`), which must be a **sibling** of this repository (the script resolves it as `../<name>`):

```bash
# Run from inside agent-workflows; the workspace lives at ../ad-parent
cd ~/agent-workflows
./setup.sh ad-parent
```

The script will:

- Copy `rules/orchestrator.md` to `.claude/rules.md` in the root workspace.
- Copy `templates/implementation.md` to `.claude/implementation_template.md` in the root workspace (the orchestrator reads it from there before generating any plan).
- Iterate over each directory in `CHILD_MODULES` to create `.claude/implementations/` and copy `rules/container.md` into `.claude/rules.md`. Missing submodules are skipped with a warning.

Re-run the script whenever the rules or the template change to propagate them to all child repositories.

---

## 📌 Reminder: Git Ignore Configuration

The `setup.sh` script **does not alter your Git configuration or edit repository files**.

To prevent local agent rules, temporary workspace files, and implementation logs from being accidentally committed to company repositories, manually add the following entries to `.git/info/exclude` (for local-only ignores) or the respective `.gitignore` files:

### In Root Workspace (`ad-parent`)

```gitignore
.claude/rules.md
.claude/implementation_template.md
```

### In Each Submodule Directory (`ad-backend-quotation`, etc.)

```gitignore
.claude/rules.md
.claude/implementations/
```

---

## 🔄 Daily Workflows

### 1. Standard Mode (Complex Features & Migrations)

1. **Design & Iterate (`PLANNING`):** Collaborate with the **Parent Agent** in `ad-parent`. It checks global ADRs via `gh` CLI and drafts the plan under the Parent User Story. While you iterate, `implementation.md` stays in `PLANNING`.
2. **Accept Plan (`READY_TO_IMPLEMENT`):** Only upon your explicit acceptance, the Parent Agent:
   - **Posts the master design** as a comment on the Parent User Story (`<JIRA-PARENT-ID>`).
   - **Reads the template** at `ad-parent/.claude/implementation_template.md` and creates `{repository}/.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/` with `implementation.md` (all 5 sections) plus supporting specs (e.g., `swagger.yaml`).
   - **Moves the status to `READY_TO_IMPLEMENT`**, which is the gate the Child waits for.
3. **Child Execution (`IN_PROGRESS`):** You open the target submodule's DevContainer and ask the **Child Agent** to execute the plan (Mode A). It moves to `IN_PROGRESS`, works via TDD and logs progress in Sections 2, 4 and 5. If it hits an impediment it moves to `BLOCKED` and returns to `IN_PROGRESS` once resolved. With tests green and the PR draft ready it moves to `READY_FOR_REVIEW`.
4. **Review Loop:** Ask the Parent to review. It reads Sections 4 & 5, inspects the modified files and audits them against the black-box contracts and ADRs.
   - **Issues found:** `CHANGES_REQUESTED`, with actionable findings in Section 5. The Child fixes them via TDD. If only some items are done or it needs a clarification, it replies in Section 5 and the status stays `CHANGES_REQUESTED`; once **all** items are addressed it moves back to `READY_FOR_REVIEW` and the Parent re-reviews. Repeat until approved.
   - **Approved:** `APPROVED` (architecture-level quality gate passed).
5. **Manual Testing (`MANUAL_TESTING`):** You validate the change live. If you find failures, the status goes back to `CHANGES_REQUESTED`.
6. **Closure (`COMPLETED`):** The Parent posts the completed log (Sections 2, 4 and 5) as a closing comment on the Technical Subtask, syncs progress to the Parent User Story and sets `COMPLETED`.

> The Parent never runs `docker`, so the hand-off to the Child is always triggered by you.

### 2. Fast-Track Mode (Quick Tasks, Minor Fixes, Test-Only Updates)

- Triggered for simple tasks that do not need global orchestration.
- The Parent skips global design files and ADR checks and may create a short plan directly.

### 3. Direct Work Mode (Manual Tasks & Pair Programming)

- Work directly inside the **DevContainer terminal** (e.g., `ad-backend-quotation`).
- Bypasses the Parent Agent and formal `implementation.md` plans entirely.
- The Child Agent acts as a direct pair programmer for quick bug fixes, refactoring, or writing unit tests, without plan files or ADR audits.

---

## 📄 The `implementation.md` Contract

Every planned task is a folder, `.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/`, whose `implementation.md` follows the template structure strictly, starting with a header that carries the current `Status` and `Last Updated (Europe/Madrid)`:

| Section | Owner | Content |
| --- | --- | --- |
| 1. Context & Scope | Parent | Story, subtask, branch and folder references |
| 2. Technical Requirements & Tasks | Parent writes, Child ticks `[x]` | Task checklist |
| 3. Black-Box Use Cases, Test Contracts & Artifacts | Parent | Inputs/outputs, co-located specs, applicable ADRs |
| 4. Implementer Agent Execution Log | Child | Execution summary, modified files, step log, PR description & commit message |
| 5. Inter-Agent Communication Thread | Both | Status-change audit trail, review feedback and replies, one entry per message |

Paths inside the plan are always repository-relative (Implementer perspective); the Parent uses the `{repository}/` prefix only on the host.

### Status Lifecycle

The `Status` in the `implementation.md` header is the single source of truth for who acts next. Only the statuses below are allowed; agents must never invent others (`DONE`, `IMPLEMENTED`, ...).

```text
[PLANNING]  Parent drafts / you review the strategy
   │
   ▼
[READY_TO_IMPLEMENT]  You approve the plan
   │
   ▼
[IN_PROGRESS]  Child starts the TDD cycle
   │   ▲
   ▼   │
[BLOCKED]  Child / external impediment
   │
   ▼
[READY_FOR_REVIEW]  Child: tests green, PR draft ready  ◄──┐
   │                                                         │
   ▼                                                         │
[CHANGES_REQUESTED]  Parent or you: discrepancies or bugs ───┘
   │                 (Child fixes ALL items ──► READY_FOR_REVIEW)
   ▼ (when the Parent approves from READY_FOR_REVIEW)
[APPROVED]  Parent: architecture quality gate passed
   │
   ▼
[MANUAL_TESTING]  You: live validation ──► failures: [CHANGES_REQUESTED]
   │
   ▼
[COMPLETED]  Synced and closed in Jira
```

| Status | Set by | Meaning |
| --- | --- | --- |
| `PLANNING` | Parent | Plan being drafted or iterated; the Child must not touch code |
| `READY_TO_IMPLEMENT` | Parent (on your approval) | Plan approved; the Child may start |
| `IN_PROGRESS` | Child | TDD cycle running |
| `BLOCKED` | Child | Unresolvable issue or missing spec; reason logged in Section 5 |
| `READY_FOR_REVIEW` | Child | Tests passing, Section 4 and PR draft updated; also used after ALL review feedback is addressed |
| `CHANGES_REQUESTED` | Parent (or you after manual testing) | Review findings listed in Section 5 |
| `APPROVED` | Parent | Architecture and contract tests verified |
| `MANUAL_TESTING` | You | Live validation |
| `COMPLETED` | Parent | Manual testing passed; closed in Jira |

**Turn-taking rules:** each agent reads the header `Status` before acting. The Child works only in `READY_TO_IMPLEMENT`, `IN_PROGRESS`, `BLOCKED` (once resolved) and `CHANGES_REQUESTED`; the Parent reviews only from `READY_FOR_REVIEW`. While feedback is only partially addressed, the status stays `CHANGES_REQUESTED` and the Child replies in Section 5 (e.g., to ask the Parent for a clarification). `MANUAL_TESTING` and its outcomes (`CHANGES_REQUESTED` or `COMPLETED`) are only logged by the Parent when you tell it so. Questions from the Child while it is in `CHANGES_REQUESTED` or `BLOCKED` are answered by the Parent with a Section 5 entry that does **not** change the status. Every transition updates the header (`Status`, `Last Updated`) and adds the Section 5 entry.

**Audit trail:** every status change is recorded in Section 5 as a PR-style entry, with the previous status:

```text
> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: READY_FOR_REVIEW (was: IN_PROGRESS)
> TDD cycle complete. Contract tests passing. Ready for orchestrator review.
```

### Timestamps

Timestamps are never guessed. The Parent uses the host clock (`date +"%Y-%m-%d %H:%M"`); the Child runs on UTC and must use `TZ="Europe/Madrid" date +"%Y-%m-%d %H:%M"`, so both logs share the same timezone.

---

## 🛡️ Core Rules & Safety Guarantees

### File Ownership

- **The Parent is Architect & Reviewer, not Implementer.** It does not write implementation code nor run it locally (`python`, `pytest`, `npm`, `docker` are forbidden on the host).
- **Parent allowed files:** the implementation folder and `implementation.md`, static contract data inside that folder (`swagger.yaml`, JSON schemas, mocks), and files under `ad-parent/`.
- **Parent forbidden files:** source code, tests, migrations, configuration and dependency files in the child repository; PR descriptions and commit messages. Corrections are logged as review feedback in Section 5, never fixed by the Parent.
- **Forbidden paths:** plans or drafts are never written in `.djkit/`, `.git/`, `.vscode/` or root framework directories.

### Execution Safety

- **Status Gate:** The Child never touches code while the plan is in `PLANNING`; it starts only once the status is `READY_TO_IMPLEMENT`. See [Status Lifecycle](#status-lifecycle).
- **Strict TDD:** Production code is never written before tests (Red -> Green -> Refactor), as mandated by ADR.
- **Live-Reload Preservation:** Refactoring strictly follows **Add -> Migrate -> Remove** in every mode, one step at a time, so the code is importable after every edit. Renaming, moving or deleting something that is still imported or referenced is forbidden in a single step (it breaks the live-reload server and the container): the Child adds the new version, migrates all usages, verifies, and only then removes the unused code.
- **Contract Integrity:** Tests validate observable input/output contracts defined in `implementation.md` or `swagger.yaml`. Agents are forbidden from altering test assertions to force passing builds.
- **Git Restrictions:** Child Agents are strictly forbidden from `git commit`, `git push`, `git merge` or modifying branches/history (only `git status` / `git diff` allowed).
- **PR Protocol:** The Child drafts PR descriptions and commit messages following the repository's `.github/PULL_REQUEST_TEMPLATE.md`, referencing the Parent Story and Subtask IDs, and logs them in Section 4.
- **Tool Separation:** `gh` CLI and global ADR lookups are reserved for the Host (Parent Orchestrator); the Child never uses `gh` nor `docker`.
- **Timestamp Integrity:** No invented or UTC timestamps; see [Timestamps](#timestamps).
