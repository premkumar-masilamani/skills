---
name: implement-github-story
description: >-
  Run an autonomous, sequential feature implementation from a mandatory GitHub
  issue number in /goal mode. Read workspace rules, analyze the specification,
  research the codebase, write a plan, run TDD, fix failing checks, audit code,
  open a Pull Request, and update AGENTS.md in ASD-STE100 English.
---

# Implement Story Skill (Autonomous Goal Edition)

This skill runs an autonomous, sequential feature implementation from a formal GitHub specification (Spec-Driven Development / SDD).

When the user provides an issue number, you **MUST** work autonomously until all steps finish. Complete the code, pass all tests and linters, pass code review, create the Pull Request, and update `AGENTS.md`.

> [!IMPORTANT]
> **Goal-Mode Rules:**
> - Run this skill directly or with `/goal /implement-github-story #<issue-id>`.
> - Do not pause for user approval between phases (plan, code review, or `AGENTS.md` updates).
> - Do not stop early. Implement every Acceptance Criterion and pass all checks before you finish.
> - For interactive pair programming with approval gates, direct the user to `/implement-github-story-interactive`.

---

## ASD-STE100 Writing Standard

All generated documents **MUST** follow the **ASD-STE100 (Simplified Technical English)** standard. This applies to the Implementation Plan, Pull Request description, `AGENTS.md` updates, and Completion Report:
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
    A[Step 0: Check Mandatory Story Number] --> B[Step 1: Read Rules and Check Tools]
    B --> C[Step 2: Analyze Spec and Research Codebase]
    C --> D[Step 3: Write Plan and Self-Check]
    D --> E[Step 4: Create Branch and Run TDD]
    E --> F[Step 5: Run Quality Gate and Self-Heal]
    F --> G[Step 6: Run Code Review and Fix Issues]
    G --> H[Step 7: Commit and Create Pull Request]
    H --> I[Step 8: Update AGENTS.md]
    I --> J[Step 9: Write Completion Report]
```

---

### Step 0: Check the Mandatory Story Number
- A GitHub issue number is **MANDATORY**.
- Extract the issue ID from the user request (for example, `/goal /implement-github-story #42`, `/implement-github-story #42`, or `implement issue 42`).
- If the request has no issue number, **STOP IMMEDIATELY** and return this exact message:
  > `Error: A GitHub issue number is mandatory for autonomous implementation.`  
  > `Usage: /goal /implement-github-story #<issue-id>`  
  > `Tip: If you want to browse open issues interactively and approve each phase, use /implement-github-story-interactive.`
- Do not list open issues. Do not ask the user what to do next.

---

### Step 1: Read Workspace Rules and Check Tools
- Read the root `.agents/AGENTS.md` (or `AGENTS.md`) file before you change any code.
- Read any submodule rules (for example, `backend/.agents/AGENTS.md`, `frontend/.agents/AGENTS.md`, `database/.agents/AGENTS.md`).
- Obey all repository rules:
  - Required build, test, and lint commands.
  - Layer boundaries, constant conventions, and directory layout.
  - Strict restrictions (for example, do not apply database migrations manually, and do not commit secrets or `.env` files).
- Make sure Git and the GitHub CLI (`gh`) work:
  ```bash
  gh auth status
  git status
  ```

---

### Step 2: Analyze the Specification and Research the Codebase
- Read the full GitHub issue:
  ```bash
  gh issue view <issue-id>
  ```
- Analyze the specification:
  - Separate in-scope **Goals** from out-of-scope **Non-Goals** to prevent scope creep.
  - Extract every Given/When/Then **Acceptance Criterion**.
  - Map each Acceptance Criterion to a test case in an internal **Traceability Matrix**.
  - Extract API schemas, endpoints, types, and error rules.
- Delegate codebase exploration to a `research` subagent so the main context stays clean.
- Ask the `research` subagent to find:
  - Files to create or edit across modules.
  - Existing patterns, shared services, and UI components to reuse.
  - Test frameworks, fixtures, mocks, and helper utilities.
  - Submodule rules in local `.agents/AGENTS.md` files.

---

### Step 3: Write the Plan Artifact and Self-Check
- Create an **Implementation Plan** artifact in the conversation artifact directory. Use `write_file` with `ArtifactMetadata` and `RequestFeedback: false`.
- Write the plan in ASD-STE100 English and include these sections:
  - **Spec Traceability Matrix:**
    | Acceptance Criterion | Target Implementation | Test File and Scenario |
    | :--- | :--- | :--- |
    | [Given X, When Y, Then Z] | [Target logic or handler] | [Unit or integration test] |
  - **Phased Technical Roadmap:**
    1. Test harness and contract mocks.
    2. Data models and schemas (obey migration restrictions).
    3. Core business logic and API services.
    4. Frontend UI state machine (`idle`, `loading`, `empty`, `success`, `error`), if needed.
    5. Quality gates and code review.
  - **File Breakdown:** List all files to create, edit, or delete.
- Check the plan against every Acceptance Criterion and every `AGENTS.md` rule.
- Do not wait for user approval. Go directly to Step 4.

---

### Step 4: Create the Branch and Run the TDD Loop
- Create a clean feature branch from `main`:
  ```bash
  git checkout main
  git pull
  git checkout -b feature/issue-<id>-<short-description>
  ```
- Follow the Red-Green-Refactor TDD loop:
  1. **Red:** Write failing unit and integration tests from the Traceability Matrix. Cover happy paths, edge cases, and error states.
  2. **Green:** Write minimal, clean code to make all tests pass.
  3. **Refactor:** Remove duplicate code and align with architectural layers and `AGENTS.md` rules.

---

### Step 5: Run the Quality Gate and Self-Heal
- Run the project formatter, linter, and static analysis tools (for example, `npm run lint`, `make lint`, `cargo clippy`, `./gradlew checkstyleMain checkstyleTest spotbugsMain spotbugsTest`).
- Fix all format, lint, and static analysis errors automatically.
- Run the full test suite and coverage checks (for example, `npm test`, `pytest`, `go test ./...`, `make test`, `./gradlew test jacocoTestReport`).
- If a test, coverage check, or linter fails, do not stop to ask the user.
- Read the error trace, find the root cause, fix the defect, and run the checks again.
- Allow up to **3 self-healing tries**. If checks still fail after 3 tries, record the exact error trace and root cause in the final report.

---

### Step 6: Run Code Review and Fix Issues
- Inspect all changes with `git diff origin/main...HEAD`.
- Make sure the diff contains:
  - Zero debug statements (`console.log`, `debugger`, `print`, `pdb`).
  - Zero secrets, tokens, credentials, or `.env` files.
  - Zero unintended edits or file renames.
- Invoke the `code-review` skill to audit the diff for:
  - Layering violations and unused code.
  - Scalability bottlenecks, concurrency bugs, and resource leaks.
  - Maintainability and tight coupling.
  - Security gaps, auth checks, and input validation.
  - Spec traceability and edge-case test coverage.
- Fix findings from `code-review` without pausing:
  - Fix all **High** and **Critical** issues immediately.
  - Apply maintainability improvements where helpful.
  - Run linters, static analysis, and tests again until zero issues remain.

---

### Step 7: Commit Changes and Create the Pull Request
- Check `git status` and `git diff origin/main...HEAD` to make sure only intended files changed.
- Stage and commit changes with a conventional commit message that matches `AGENTS.md`:
  ```bash
  git commit -m "feat(<scope>): implement issue #<id> - <short description> (Closes #<id>)"
  ```
- Push the feature branch to the remote repository:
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
  - [x] Lint, static analysis, and formatting passed.
  - [x] All unit and integration tests passed.
  - [x] Senior code review passed.
  ```
- Create the Pull Request with the GitHub CLI:
  ```bash
  gh pr create --title "<Issue Title>" --body-file /tmp/pr_body.md
  ```

---

### Step 8: Update `AGENTS.md` Autonomously
- Collect reusable engineering rules, framework quirks, test fixture conventions, or database rules found during this task.
- Select the target `AGENTS.md` file:
  - If changes stayed inside one submodule (for example, `backend/`), update `backend/.agents/AGENTS.md` (or `backend/AGENTS.md`).
  - If changes crossed modules or no submodule file exists, update the root `.agents/AGENTS.md` (or `AGENTS.md`).
- Write the new rules in ASD-STE100 English and match the format of existing entries.
- Keep additions short to respect file size limits.
- Commit and push the `AGENTS.md` update to the Pull Request branch without asking the user.

---

### Step 9: Write the Final Completion Report
Give the user a short, structured report in ASD-STE100 English:
- **Status:** Completed autonomously.
- **Pull Request URL:** [Link to PR]
- **Branch:** `feature/issue-<id>-<short-description>`
- **Verification Evidence:** Test counts, coverage, linter status, and code review result.
- **Learnings Saved:** Short summary of rules added to `AGENTS.md`.
