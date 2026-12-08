---
name: implement-github-story-interactive
description: >-
  Run an interactive, pair-programming feature implementation from a GitHub
  issue specification. Guide the user through issue selection, codebase
  research, plan approval, TDD, quality gates, Pull Request creation, and
  approved AGENTS.md updates in ASD-STE100 Simplified Technical English.
---

# Implement Story Skill (Interactive Edition)

This skill guides the agent through an interactive feature implementation driven by a formal GitHub specification (Spec-Driven Development / SDD).

The agent works closely with the user and asks for approval at key gates before it writes code or updates `AGENTS.md`.

---

## ASD-STE100 Writing Standard

All generated documents **MUST** follow the **ASD-STE100 (Simplified Technical English)** standard. This applies to the Implementation Plan, Pull Request description, `walkthrough.md`, and `AGENTS.md` updates:
- Keep procedural sentences to 20 words or fewer.
- Keep descriptive sentences to 25 words or fewer.
- Use active voice and simple present tense.
- Use imperative mood for instructions and put one instruction in each sentence.
- Do not use contractions (write `do not`, not `don't`).
- Use one approved word for one meaning (for example, write `make sure`, not `ensure`, and `use`, not `utilize`).
- Keep noun clusters to three words or fewer.
- Use established technical names (such as `GitHub`, `Pull Request`, `TDD`, `API`, `AGENTS.md`) consistently.

---

## Execution Workflow

```mermaid
flowchart TD
    A[Step 1: Read Rules and Select Issue] --> B[Step 2: Analyze Spec and Research Codebase]
    B --> C[Step 3: Write Implementation Plan Artifact]
    C --> D{User Approved Plan?}
    D -- Needs Changes --> C
    D -- Approved --> E[Step 4: Create Branch and Run TDD]
    E --> F[Step 5: Run Quality Gate and Code Review]
    F --> G[Step 6: Commit and Create Pull Request]
    G --> H[Step 7: Write Walkthrough and Propose Learnings]
    H --> I{User Approved Learnings?}
    I -- Yes --> J[Step 8: Update AGENTS.md]
    I -- No / Edit --> H
```

---

### Step 1: Read Workspace Rules and Select an Issue
- Read the root `.agents/AGENTS.md` (or `AGENTS.md`) file before you start any work.
- Read any submodule `AGENTS.md` files (for example, `backend/.agents/AGENTS.md`, `frontend/.agents/AGENTS.md`, `database/.agents/AGENTS.md`).
- Obey all project rules, test commands, lint commands, and restrictions. Do not run manual migrations or commit secrets.
- Make sure the GitHub CLI (`gh`) is installed and authenticated.
- Select the target issue:
  - If the user gave an issue number (for example, `/implement-github-story-interactive #42`), read that issue directly.
  - Otherwise, list open issues with `gh issue list --limit 10` and ask the user to choose one.
  - If no open issues exist, invoke the `write-github-story` skill to create a specification first.

---

### Step 2: Analyze the Specification and Research the Codebase
- Read the full GitHub issue with `gh issue view <issue-id>`.
- Analyze the specification:
  - Separate in-scope **Goals** from out-of-scope **Non-Goals** to prevent scope creep.
  - Extract every **Acceptance Criterion** and map each one to a test case in a **Traceability Matrix**.
  - Extract API contracts, database schema requirements, and non-functional requirements (NFRs).
- Delegate codebase exploration to a `research` subagent so the main context stays clean.
- Ask the `research` subagent to find:
  - Files to create or edit across frontend, backend, and database modules.
  - Existing patterns, shared services, and UI components to reuse.
  - Test frameworks, mock factories, fixtures, and helper utilities.
  - Submodule rules in local `.agents/AGENTS.md` files.

---

### Step 3: Write the Interactive Implementation Plan Artifact
Create an **Implementation Plan** artifact in the conversation artifact directory. Use `write_file` with `ArtifactMetadata` and `RequestFeedback: true`.

Write the plan in ASD-STE100 English. The plan **MUST** include:
1. **Summary and Scope:** Reference the issue, the in-scope goals, and the explicit non-goals.
2. **Spec Traceability Matrix:**
   | Acceptance Criterion | Implementation Task | Test File and Scenario |
   | --- | --- | --- |
   | [Given X, When Y, Then Z] | [Target logic or endpoint] | [Unit or integration test] |
3. **Phased Roadmap:**
   - **Phase 1: Test Harness and Contract Mocks:** Define test fixtures, mocks, and initial failing tests.
   - **Phase 2: Data Models and Migrations:** Define schemas, entities, or migration scripts. Obey repo migration rules.
   - **Phase 3: Core Business Logic and APIs:** Implement services, controllers, validation, and error handling.
   - **Phase 4: Frontend UI and State Machine:** Implement components, state stores, and all UI states (`idle`, `loading`, `empty`, `error`).
   - **Phase 5: Verification and Quality Gates:** Run tests, run linters, and run code review.
4. **File Breakdown:** List all files to create, edit, or delete.

> [!CRITICAL]
> **Approval Gate:** Show the plan artifact to the user and wait for approval. Do not write any code until the user approves the plan. If the user asks for changes, update the plan and ask again.

---

### Step 4: Create the Branch and Run the TDD Loop
Start this step only after the user approves the plan.

#### Step 4A: Create the Feature Branch
Create a clean branch from `main`:
```bash
git checkout main
git pull
git checkout -b feature/issue-<id>-<short-description>
```

#### Step 4B: Run Red-Green-Refactor TDD
Follow this contract-driven TDD loop:
1. **Red:** Write failing unit and integration tests from the Acceptance Criteria and edge cases.
2. **Green:** Write minimal, clean code to pass all tests and satisfy the API contracts.
3. **Refactor:** Remove duplicate code and follow architectural layer boundaries.

Cover all scenarios: happy paths, validation errors, edge cases, and error states.

#### Step 4C: Run Format, Lint, and Static Analysis
- Run the repository linter and formatter (for example, `make lint` or `npm run lint`).
- Fix all format and lint warnings immediately.

#### Step 4D: Run the Full Test Suite
- Run the full test suite (for example, `make test` or `npm test`).
- Make sure 100% of tests pass and no existing features break.

---

### Step 5: Run the Quality Gate and Code Review
- Inspect all changes with `git diff` and make sure the diff contains:
  - Zero debug statements (`console.log`, `System.out.println`, `pdb`).
  - Zero secrets, tokens, or `.env` files.
  - Zero unintended edits or file renames.
- Invoke the `code-review` skill to audit:
  - Architecture and layering.
  - Scalability and resource leaks.
  - Maintainability and coupling.
  - Security and input validation.
  - Test coverage and boundary assertions.
- Fix findings from `code-review`:
  - Fix all **High** and **Critical** issues immediately.
  - Apply maintainability improvements where helpful.
- Run linters and tests again until zero issues remain.

---

### Step 6: Commit Changes and Create the Pull Request
- Stage and commit code with a conventional commit message (for example, `feat(auth): implement reset password flow (Closes #42)`).
- Push the feature branch to remote:
  ```bash
  git push -u origin feature/issue-<id>-<short-description>
  ```
- Write the Pull Request description in `/tmp/pr_body.md` using ASD-STE100 English:
  ```markdown
  ## Description
  Closes #<id>

  [Summarize the changes and the problem they solve in active voice.]

  ## Key Architectural Decisions
  - [Describe each design choice in one clear sentence.]

  ## Verification and Acceptance Criteria Matrix
  - [x] Given [criterion 1] -> Covered in `[test_file]`
  - [x] Given [criterion 2] -> Covered in `[test_file]`

  ## Quality Checks
  - [x] Lint and formatting passed.
  - [x] All unit and integration tests passed.
  - [x] Engineering code review passed.
  ```
- Create the Pull Request:
  ```bash
  gh pr create --title "<Issue Title>" --body-file /tmp/pr_body.md
  ```
- Print the Pull Request URL for the user.

---

### Step 7: Write the Walkthrough and Gather Learnings
- Create a `walkthrough.md` artifact in ASD-STE100 English that lists:
  - All changes and modified files.
  - Verification results from tests and linters.
  - The direct link to the Pull Request.
- Collect reusable engineering rules, architectural invariants, framework quirks, test fixture rules, or database rules found during this task.
- Show the walkthrough and proposed learnings to the user and ask for approval.

---

### Step 8: Save Approved Learnings to `AGENTS.md`
Update `AGENTS.md` only after the user approves the proposed learnings:
- Check if the repository has submodule rule files (for example, `backend/.agents/AGENTS.md`, `frontend/.agents/AGENTS.md`, `database/.agents/AGENTS.md`).
- If changes stayed inside one submodule, update that submodule's `AGENTS.md` file.
- If changes crossed modules or no submodule file exists, update the root `AGENTS.md` file.
- Write the new rules in ASD-STE100 English and match the format of existing entries.
- Keep the addition short so the rule file stays under the 24 KB limit.
