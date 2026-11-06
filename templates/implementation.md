# IMPLEMENTATION PLAN: [<JIRA-SUBTASK-ID>] <Feature Keyword>

> **Status:** [PLANNING | READY_TO_IMPLEMENT | IN_PROGRESS | BLOCKED | READY_FOR_REVIEW | CHANGES_REQUESTED | APPROVED | MANUAL_TESTING | COMPLETED]
> **Target Module:** `{repository}`
> **Parent Story:** `<JIRA-PARENT-ID>`
> **Subtask ID:** `<JIRA-SUBTASK-ID>`
> **Last Updated (Europe/Madrid):** YYYY-MM-DD HH:MM

---

## 1. Context & Scope

*Contextual summary written by the orchestrator outlining what needs to be implemented in this module.*

- **Parent User Story:** `<JIRA-PARENT-ID>`
- **Technical Subtask:** `<JIRA-SUBTASK-ID>`
- **Git Branch Reference:** `feature/<JIRA-SUBTASK-ID>-<keyword>`
- **Implementation Folder (Local to Repo Root):** `.claude/implementations/<JIRA-SUBTASK-ID>-<keyword>/`

---

## 2. Technical Requirements & Tasks

*High-level task checklist. The container agent marks items as completed.*

- [ ] Task 1: Write failing contract/integration tests (TDD - Red Phase)
- [ ] Task 2: Implement data model / migration / business logic (TDD - Green Phase)
- [ ] Task 3: Refactor and ensure all tests pass (`pytest`)

---

## 3. Black-Box Use Cases, Test Contracts & Associated Artifacts

*Explicit definition of inputs, outputs, required use cases, governing ADRs, and co-located files.*

### Co-located Specifications & Artifacts

- **Swagger / OpenAPI Spec:** [e.g., `swagger.yaml` in this folder]
- **Schema Definitions:** [e.g., `request-schema.json` in this folder]

### Applicable ADRs & Governance

*Filled by the orchestrator after consulting the global ADR repo. Keep this exact format (the Child relies on it; it does not look up ADRs itself).*

## Global ADRs reviewed (repo qida-tech-adr @ <commit>, <date>)
Apply:
- ADR-0012 · <title> · Current — <decision and concrete constraint for this task>
Reviewed, do not apply:
- ADR-0007 · <title> · Current — <one-line reason>

- **Exceptions / Deviations:** [e.g., None]

### Use Case 1: [Happy Path Scenario Name]

- **Trigger / Route:** POST /api/v2/example
- **Input / Payload:**
  {
    "example_id": "UUID",
    "value": 100
  }
- **Expected Output:** Status 201 Created
  {
    "id": "UUID",
    "status": "active"
  }

---

## 4. Container Agent Execution Log

*Reserved for the execution log updated by the agent inside the DevContainer.*

### Last Execution Summary

- **Execution Date (Europe/Madrid):** YYYY-MM-DD HH:MM
- **Tests Passing:** [YES | NO | N/A]
- **Modified Files:**
  - path/to/modified_file1.py

### Step-by-Step Log

1. *TDD Red: Created failing test in tests/...*
2. *TDD Green: Implemented logic in src/...*
3. *TDD Refactor: Executed pytest - All tests passed.*

---

## 5. Inter-Agent Communication Thread

> 📤 **Parent Orchestrator** `[YYYY-MM-DD HH:MM]` | `Status: PLANNING`
> Plan drafted and under review. Execution will begin once moved to `READY_TO_IMPLEMENT`.

> 📩 **Child Container** `[YYYY-MM-DD HH:MM]`
> *Awaiting `READY_TO_IMPLEMENT`. The child agent logs its status transitions here...*
