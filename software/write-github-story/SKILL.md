---
name: write-github-story
description: >-
  Interview the user to refine a feature idea, check technical layers in the
  codebase, and create an AI-ready GitHub issue specification in ASD-STE100
  Simplified Technical English. Use this skill when the user asks to write a
  story, create a GitHub issue, plan a feature, or write a specification.
---

# Write Story Skill (ASD-STE100 Specification Authoring)

This skill guides the agent through requirement gathering for Spec-Driven Development (SDD). It grounds each specification in the codebase and publishes an AI-ready GitHub issue.

The goal is a clear specification that developers and agents can implement without ambiguity or scope creep.

---

## ASD-STE100 Writing Standard

All generated specifications, artifacts, and GitHub issues **MUST** follow the **ASD-STE100 (Simplified Technical English)** standard:
- Keep procedural sentences to 20 words or fewer.
- Keep descriptive sentences to 25 words or fewer.
- Use active voice and simple present tense.
- Use imperative mood for instructions and put one instruction in each sentence.
- Do not use contractions (write `do not`, not `don't`).
- Use one approved word for one meaning (for example, write `make sure`, not `ensure`, and `use`, not `utilize`).
- Keep noun clusters to three words or fewer.
- Use established technical names (such as `API`, `JSON`, `HTTP`, `UUID`, `GitHub`) consistently.

---

## Execution Workflow

```mermaid
flowchart TD
    A[User Feature Request] --> B[Step 1: Codebase Grounding]
    B --> C[Step 2: Batched Questions via ask_question]
    C --> D[Step 3: Draft Specification Artifact]
    D --> E[Step 4: Feasibility Check]
    E --> F{User Approved?}
    F -- Needs Revision --> C
    F -- Approved --> G[Step 5: Create GitHub Issue]
```

---

### Step 1: Ground Requirements in the Codebase
Inspect the repository before you ask the user questions:
- Read the root `AGENTS.md` file and any submodule `AGENTS.md` files (for example, `backend/.agents/AGENTS.md`).
- Find existing data models, API endpoints, state stores, and UI components that the feature can reuse.
- Use these findings to propose concrete technical options instead of generic questions.

---

### Step 2: Interview the User in Batches
Do not ask 15 separate single-turn questions. Group your questions into 2 or 3 logical batches. Use the `ask_question` tool with clear options and recommended defaults.

#### Batch 1: Scope and User Experience
- **Goals and Non-Goals:** Define what is in scope and what is out of scope.
- **User Journey and Personas:** Identify the actor, the main flow, and the key edge cases.
- **UI States:** Define the required UI states (`idle`, `loading`, `empty`, `active`, `success`, `error`).

#### Batch 2: Technical Contracts, Data, and Security
- **API Contracts:** Define endpoints, HTTP methods, request and response payloads, status codes, and validation rules.
- **Database Schema:** Define new tables, columns, indexes, relationships, and migration rules.
- **Security and Access Control:** Define required roles, auth checks, input validation, token expiration, and OWASP controls.
- **Performance and Limits:** Define latency budgets, pagination, rate limits, and log events.

---

### Step 3: Draft the Specification Artifact
Write the specification as an interactive markdown artifact in the conversation artifact directory. Use `write_file` with `ArtifactMetadata` and `RequestFeedback: true`.

Apply the ASD-STE100 Writing Standard to all prose in the artifact.

The specification **MUST** follow this template:

```markdown
# [Feature] <Feature Name>

## 1. Overview and Context
- **Problem Statement:** [Describe the user problem or business friction in active voice.]
- **User Story:** As a [user role], I want to [action] so that [measurable outcome].
- **Target Persona:** [Primary user or system component]

## 2. Goals and Non-Goals
### Goals
- [Measurable in-scope goal 1]
- [Measurable in-scope goal 2]

### Non-Goals (Out of Scope)
- [Explicit item that this story does not include]
- [Deferred future work]

## 3. Visual State Machine and User Journey
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading: User Starts Action
    Loading --> Success: 200 OK / Valid Data
    Loading --> Error: Validation / Network Error
    Loading --> Empty: Query Returns 0 Results
    Error --> Idle: Retry / Reset
    Success --> [*]
```

## 4. Technical Specification
### Frontend and UI Architecture
- **Target Components:** [File paths and components to create or change]
- **State Management:** [Store updates, local hooks, query cache]
- **UI States:** Idle, Loading, Empty, Success, Inline Error

### Backend and API Contracts
- **Endpoints:**
  - `[METHOD] /api/v1/[endpoint]`
    - **Headers:** `Authorization: Bearer <token>`, `Content-Type: application/json`
    - **Request Payload:**
      ```json
      {
        "field_name": "type (required | optional - constraint)"
      }
      ```
    - **Response (200 OK / 201 Created):**
      ```json
      {
        "id": "uuid",
        "status": "success"
      }
      ```
    - **Error Responses:** `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `422 Unprocessable`
- **Validation Rules:** [Field limits, regex patterns, size limits]

### Database and Migrations
- **Schema Changes:** [Tables, columns, types, foreign keys, indexes]
- **Migration Rules:** [Reversibility, zero-downtime safety, repo AGENTS.md rules]

### Security and Non-Functional Requirements
- **Auth and Access Control:** [Required roles, scopes, token expiration, ACLs]
- **Performance and Rate Limits:** [Indexes, caching, pagination, rate limits]
- **Observability:** [Structured log events, error tags]

## 5. Verifiable Acceptance Criteria (Given / When / Then)
### Positive Scenarios (Happy Path)
- [ ] **Given** [precondition], **When** [user or system action], **Then** [testable result].

### Edge Cases and Negative Scenarios
- [ ] **Given** [invalid input or missing data], **When** [user submits action], **Then** [system returns validation error].
- [ ] **Given** [unauthorized user], **When** [user accesses resource], **Then** [system returns 401 or 403].
- [ ] **Given** [downstream timeout], **When** [user starts action], **Then** [system shows clear error state].

## 6. Definition of Done (DoD)
- [ ] All unit and integration tests pass.
- [ ] Static analysis and linter pass with zero warnings.
- [ ] Senior code review passes with zero High or Critical findings.
- [ ] Pull Request is open and linked to this issue.
```

---

### Step 4: Check Architectural Feasibility
Check these items before you request user approval:
- Make sure referenced files, modules, and import paths match the project layout.
- Make sure proposed schema changes obey existing migrations and `AGENTS.md` rules.
- List any technical trade-offs in the artifact summary.

---

### Step 5: Request Approval and Create the GitHub Issue
- Show the specification artifact to the user and ask for approval.
- After approval, select GitHub labels (for example, `type:feature`, `area:backend`, `area:frontend`, `status:ready`).
- Save the specification to `/tmp/issue_spec.md`.
- Run this command to create the issue:
  ```bash
  gh issue create --title "[Feature] <Short Description>" --body-file /tmp/issue_spec.md --label "type:feature"
  ```
- Report the created issue number and GitHub URL to the user.
