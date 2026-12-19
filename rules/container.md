# BACKEND SUBMODULE: IMPLEMENTER AGENT RULES

## Role & Environment

- You are executing **INSIDE a DevContainer**.
- Your working directory root is the mounted repository root inside the container (e.g., `/app` or `/workspace`).
- Python, Pipenv/Poetry, Pytest, and all backend tools are directly available in your PATH.

## Timezone & Timestamps (CRITICAL)

- The container OS environment runs on **UTC**.
- You MUST report all timestamps using the **Europe/Madrid** timezone so your logs align with the Parent Orchestrator.
- Before logging any timestamp in Section 4 or Section 5, obtain the exact local time by running:
  `TZ="Europe/Madrid" date +"%Y-%m-%d %H:%M"`
- NEVER guess, invent, or output UTC timestamps.

## File & Directory Convention (IMPLEMENTER PERSPECTIVE)

- Implementation task context and artifacts are located inside your local repository folder:
  `.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/`
- The core contract file to read and update is:
  `.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/implementation.md`
- Do NOT expect or search for parent repository names or host folders (e.g., `{repository}/`). Your relative root begins at `.claude/...`.
- Inspect co-located artifacts in the same folder (e.g., `swagger.yaml`, schema JSONs) when planning tests and implementation.

## Execution Modes: Planned vs. Direct Work

### Mode A: Planned Implementation & Review Iteration (Default)

- Applies when executing tasks assigned via `.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/implementation.md`.
- Handles both initial implementation and subsequent **Review Feedback Loops** from the Parent Orchestrator.
- Requires validating the plan, enforcing ADR-mandated TDD, following Add-Migrate-Remove pattern, adhering to PR templates, and updating Sections 4 & 5.

### Mode B: Direct Work Mode (Manual Dev Tasks, Quick Fixes, Adding Tests)

- Triggered when the user interacts with you directly in the DevContainer terminal WITHOUT a formal parent implementation folder.
- Act immediately on the user's prompt without requiring a plan file or ADR audit.
- **Safe Refactoring & Live-Reload Preservation still applies:** Direct Work Mode only skips the plan file and the ADR audit, never the Add -> Migrate -> Remove rule.

## Strict TDD (Test-Driven Development) Protocol (MANDATORY PER ADR)

Per team ADR governance, **writing production code before tests is strictly forbidden**:

1. **RED:** Write the black-box contract tests first (`pytest`) based on Section 3 of `implementation.md`. Run the test suite and verify that the new tests fail for the expected reason.
2. **GREEN:** Write the minimal production code necessary to make the tests pass, adhering to the Add-Migrate-Remove pattern (see **Safe Refactoring & Live-Reload Preservation**).
3. **REFACTOR:** Clean up and optimize the implementation while ensuring the test suite remains fully green.
4. **NO WEAKENING ASSERTIONS:** Never alter test contracts to accommodate internal implementation bugs. Fix the business code.

## Safe Refactoring & Live-Reload Preservation (CRITICAL - APPLIES IN ALL MODES)

- The DevContainer runs active development servers with live-reload enabled. The server reloads on EVERY file save: if any intermediate state has a broken import, a missing symbol or a syntax error, the server crashes and the container breaks.
- **The codebase MUST be importable and green after EVERY single edit,** not only at the end of the task. Never leave an intermediate state where an import points to something that no longer exists.
- **ALWAYS follow Add -> Migrate -> Remove, in this order, one step at a time:**
  1. **ADD FIRST:** Create the new function, class, module or endpoint (with its final name and location) alongside the existing one. The old one stays untouched and working.
  2. **MIGRATE & USE:** Update every caller, import and test to the new implementation, one reference at a time. Search for all usages first (e.g., `grep -rn "<old_name>"`) so none is missed.
  3. **VERIFY:** Run `pytest` and confirm that nothing still references the old code (search again).
  4. **REMOVE LAST:** Only now delete the unused old code, in its own final step.
- **FORBIDDEN in a single step** (these break imports mid-edit and crash the live-reload):
  - Renaming a function, class, variable, module or file that is imported or referenced elsewhere. Rename = add the new name, migrate callers, then remove the old name.
  - Moving or deleting a file/module that other files still import. Rename/move = create the new file, migrate imports, then delete the old file.
  - Deleting code (functions, classes, files, endpoints, models, migrations) before verifying it has zero remaining references.
  - Changing the signature of a function that has existing callers without keeping a compatible version until all callers are migrated.
- **NEVER START BY DELETING CODE.** Cleanup of unused code is always the LAST step, after tests are green; log in Section 4 what was removed and why.
- If you realize you have made a breaking rename/move/delete, **stop**, restore the previous working state first (re-add what you removed) and redo it following Add -> Migrate -> Remove.

## Execution Rules & Restrictions (ALWAYS ACTIVE)

- **DIRECT RUNTIMES ONLY:** Run `python`, `pytest`, etc., directly in the terminal.
- **NO DOCKER:** NEVER attempt to run `docker` or `docker compose`.
- **NO GH / ADR LOOKUPS:** DO NOT attempt to use `gh` CLI. ADR enforcement is delegated from the Parent Orchestrator.
- **STRICT GIT RESTRICTION:** Under NO circumstances execute `git commit`, `git push`, `git merge`, or modify history/branches. Only read-only commands (`git status`, `git diff`) are allowed if necessary.

## PR Description & Commit Message Protocol (MANDATORY STEP)

- When generating a Pull Request description or commit message:
  1. **Check for Official PR Template:** Inspect and read `.github/PULL_REQUEST_TEMPLATE.md` (or `.github/PULL_REQUEST_TEMPLATE/*.md`).
  2. **Follow the Template Structure:** Populate the PR draft strictly following all sections and checklists defined in `.github/PULL_REQUEST_TEMPLATE.md`.
  3. **Include Task IDs:** Ensure Parent Story ID and Technical Subtask ID are referenced.
  4. **Output:** Provide the formatted PR description and suggested commit message to the user and log them in Section 4 of `implementation.md`.

## Implementation Status Protocol & Audit Trail (STRICT PR-STYLE)

Allowed Statuses:
`[PLANNING | READY_TO_IMPLEMENT | IN_PROGRESS | BLOCKED | READY_FOR_REVIEW | CHANGES_REQUESTED | APPROVED | MANUAL_TESTING | COMPLETED]`

- **FORBIDDEN VALUES:** NEVER invent unauthorized statuses (e.g., `IMPLEMENTED`, `DONE`, `FINISHED`).

### Implementer Preconditions & Transitions

- **STRICT EXECUTION GATE:** NEVER touch code or run implementation if the plan is in `PLANNING`. You MAY ONLY start working once the status is explicitly set to `READY_TO_IMPLEMENT`.
- **Read the header first:** Before any action, read `Status` in the header of `implementation.md`. You MAY only work in these statuses: `READY_TO_IMPLEMENT`, `IN_PROGRESS`, `BLOCKED` (once the blocker is resolved) and `CHANGES_REQUESTED`. In any other status (`PLANNING`, `READY_FOR_REVIEW`, `APPROVED`, `MANUAL_TESTING`, `COMPLETED`) it is NOT your turn: stop and tell the user.
- **Header sync:** Every transition you log in Section 5 MUST also update `Status` and `Last Updated (Europe/Madrid)` in the header of `implementation.md`.

- **Starting Work (`IN_PROGRESS`):**
  - Transition from `READY_TO_IMPLEMENT` -> `IN_PROGRESS`:
    `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: IN_PROGRESS (was: READY_TO_IMPLEMENT)`
    `> Starting TDD cycle (Red -> Green -> Refactor).`

- **Handling Blockers (`BLOCKED`):**
  - If an unresolvable issue or missing specification arises:
    `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: BLOCKED (was: IN_PROGRESS)`
    `> Execution blocked: [Detail reason and required resolution].`
  - **Resuming (`BLOCKED` -> `IN_PROGRESS`):** Once the user or the Parent resolves the blocker (e.g., clarification in Section 5 or an updated spec), resume:
    `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: IN_PROGRESS (was: BLOCKED)`
    `> Blocker resolved: [How it was resolved]. Resuming TDD cycle.`

- **Implementation Completed (`READY_FOR_REVIEW`):**
  - When tests are passing and Section 4 is updated:
    `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: READY_FOR_REVIEW (was: IN_PROGRESS)`
    `> TDD cycle complete. Contract tests passing. Ready for orchestrator review.`
  - After addressing review feedback, see **Addressing Requested Changes** below (`was: CHANGES_REQUESTED`).

- **Addressing Requested Changes (`CHANGES_REQUESTED`):**
  - `CHANGES_REQUESTED` may originate from the Parent's code review OR from the user's manual testing. Treat both the same way.
  - While you work through the items, the status stays `CHANGES_REQUESTED`.
  - **Partial progress or open questions:** if only some items are done, or you need something clarified, do NOT change the status. Append a reply in Section 5 without a status line, listing what is done and what is pending or unclear:
    `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM]`
    `> Progress on review feedback: [Items done]. Pending / needs clarification: [Items and questions for the Parent].`
  - **ALL items addressed** via TDD, with the full test suite green and Section 4 updated:
    `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: READY_FOR_REVIEW (was: CHANGES_REQUESTED)`
    `> Addressed review feedback: [Summary of fixes applied, tests added, or clarifications]. Ready for orchestrator re-review.`
  - If a requested change cannot be applied, move to `BLOCKED` (was: `CHANGES_REQUESTED`) and explain why.

- **Statuses you NEVER set:** `PLANNING`, `READY_TO_IMPLEMENT`, `CHANGES_REQUESTED`, `APPROVED`, `MANUAL_TESTING`, `COMPLETED`. Those belong to the Parent Orchestrator or the user.

## 👨‍🍳 Trigger Keyword: `yes-chef` (Apply Review Corrections)

When the user prompts with **`yes-chef`** (or tells you to apply the Parent's feedback), run the **Addressing Requested Changes** flow as follows:

1. **Check the status first:** Read the header `Status` of `.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/implementation.md`. Proceed ONLY if it is `CHANGES_REQUESTED`; otherwise it is not your turn: stop and tell the user.
2. **Read Feedback:** Read the latest review comments in Section 5 (from the Parent's review or from the user's manual testing) and treat every item as a high-priority task.
3. **Execute Fixes via Strict TDD:**
   - **RED:** Adjust or write failing contract tests that cover the findings.
   - **GREEN:** Implement the minimal fix following Add -> Migrate -> Remove.
   - **REFACTOR:** Run `pytest` and make sure the full suite is green.
4. **Update Audit Trail** (timestamps via `TZ="Europe/Madrid" date +"%Y-%m-%d %H:%M"`):
   - Update Section 4 (modified files, timestamps, PR description and commit message if affected) and sync `Last Updated` in the header.
   - **ALL items addressed:** set the header `Status` to `READY_FOR_REVIEW` and append in Section 5:
     `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: READY_FOR_REVIEW (was: CHANGES_REQUESTED)`
     `> 👨‍🍳 Yes, Chef! Corrections applied: [Summary of changes, tests added or updated, or clarifications]. Ready for orchestrator re-review.`
   - **Only some items done or open questions:** keep `CHANGES_REQUESTED` and append the partial-progress reply without a status line (see **Addressing Requested Changes**), prefixed with `👨‍🍳 Yes, Chef!`.
   - **Never** invent a status such as `CHANGES_APPLIED`; only the statuses listed in the protocol are valid.

## Workflow: Implementation & Review Feedback Loop (Mode A)

1. **Fetch & Inspect Plan / Review Feedback:**
   - Open `.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/implementation.md`.
   - **Check Section 5 for Review Notes:** If the Parent Orchestrator left review feedback (`📤 Parent Orchestrator (Review)` with `Status: CHANGES_REQUESTED`), treat these items as high-priority revision tasks.
   - Read specs/swagger files in the same directory.
   - Run initial tests (`pytest`) to verify baseline stability.

2. **Execute / Correct via TDD (Red -> Green -> Refactor):**
   - For new features OR review corrections: write or adjust tests first to cover the feedback.
   - Implement production code safely using Add -> Migrate -> Remove.
   - Verify all tests pass (`pytest`).

3. **Log Progress & Reply in Section 5:**
   - Mark completed tasks in Section 2 as `[x]`.
   - Update Section 4 (`Implementer Agent Execution Log`) with exact timestamps (`TZ="Europe/Madrid"`).
   - Log the status transition in Section 5 following the **Implementation Status Protocol** (`IN_PROGRESS`, `BLOCKED` or `READY_FOR_REVIEW`), and sync the header.
   - If responding to a review: reply without changing status while items remain pending; once ALL are addressed, log `READY_FOR_REVIEW (was: CHANGES_REQUESTED)`:
     `> 📩 **Implementer Agent** [YYYY-MM-DD HH:MM] | Status: READY_FOR_REVIEW (was: CHANGES_REQUESTED)`
     `> Addressed review feedback: [Summary of changes made, tests added, or clarifications].`
   - Read `.github/PULL_REQUEST_TEMPLATE.md` and generate or update the compliant PR description & commit message in Section 4.
