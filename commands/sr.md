---
description: "Create a standalone service request (SR) spec directory with no parent epic"
---

# Create Service Request Specification

## Purpose

Create a **standalone service request (SR) specification directory** at the top level of `specs/`. An SR is an independent user story — either technical or business — that does not belong to any epic. It gets its own complete set of spec artifacts (spec.md, plan.md, tasks.md) directly under `specs/`, with no parent hierarchy.

Use this for:
- **Technical SRs**: Infrastructure changes, dependency upgrades, performance fixes, DevOps tasks, refactoring.
- **Business SRs**: Small standalone features, one-off requests, bug fixes with spec-worthy scope, quick wins that don't justify an epic.

## User Input

$ARGUMENTS

## Steps

### Step 0 (Optional): Import from JIRA

If the user mentions a JIRA issue URL, or if you detect they might have one:

1. **Check for URL in input**: Look for patterns like `https://*.atlassian.net/browse/` or ask: "Do you have a JIRA issue URL for this service request? (Provide URL or 'skip')"

2. **If URL provided**:
   - Use the `open_browser_page` tool to open the JIRA issue URL in VS Code's integrated browser
   - Display message: "Opening JIRA issue in browser. Please complete SSO authentication if prompted and review the issue details."
   - Wait for user confirmation: "When you're ready to proceed, type 'continue' or describe the key details"

3. **Extract JIRA details**:
   - **Issue ID**: Auto-detect from URL (e.g., `TECH-789` from `https://private-deployment.atlassian.net/browse/TECH-789`)
   - **SR Type**: Determine from issue type or ask user (Technical/Business)
   - Ask user to provide or confirm:
     - Issue title/summary (for SR name)
     - Context/description (for "Context" and "Description" sections)
     - Acceptance criteria (for "User Scenarios & Acceptance Criteria" section)
     - Functional requirements (for "Functional Requirements" section)
     - Priority level (P1/P2/P3)
     - Impact and risk assessment (for "Impact & Risk" section)
   
4. **Confluence TDD (Technical Design Document)**:
   - Ask: "Is there a related Confluence Technical Design Document? (Provide URL or 'skip')"
   - If provided:
     - Use `open_browser_page` to open Confluence page
     - User reviews and provides technical context
     - Extract: Architecture details, API specifications, data models, implementation guidelines, rollback procedures
     - Use this information to inform the SR's technical context and implementation approach

5. **Proceed to Step 1** with extracted data to use for SR creation

**Note**: For private Atlassian deployments (e.g., private-deployment.atlassian.net), the user will authenticate via SSO in the browser. This is handled automatically by the browser - no special configuration needed.

### Step 1: Determine SR Name and Number

From the user's description (or JIRA import data from Step 0), derive:

1. **JIRA Issue ID**: Check if the user's description contains a JIRA issue ID (format: `XXXX-####` where XXXX is the project key like TECH, PROJ, TEAM, etc., and #### is the issue number). Extract it if present.
2. **SR number**: The next sequential number in the `specs/` directory (e.g., `001`, `002`). Scan existing directories in `specs/` (both epic directories and existing SR directories) to determine the next available number.
3. **SR slug**: A kebab-case name derived from the description (e.g., `upgrade-node-to-22`, `fix-search-pagination`, `add-export-csv-button`).
4. **SR type**: Determine if this is a `technical` or `business` SR based on the user's description. If unclear, ask.
5. **SR directory name**: 
   - If JIRA ID found: `[jira-id-lowercase]-[slug]` (e.g., `tech-789-upgrade-node-to-22`)
   - If no JIRA ID: `[number]-sr-[slug]` (e.g., `003-sr-upgrade-node-to-22`). The `sr-` prefix distinguishes standalone SRs from epic directories at a glance.
6. **Branch name**:
   - If JIRA ID found: `feature/[jira-id-lowercase]-[slug]` (e.g., `feature/tech-789-upgrade-node-to-22`)
   - If no JIRA ID: `feature/[number]-sr-[slug]` (e.g., `feature/003-sr-upgrade-node-to-22`)

### Step 2: Create the SR Directory Structure

Create the following directory structure:

```text
specs/
└── [###-sr-story-name]/
    ├── spec.md          # SR specification (self-contained)
    ├── plan.md          # Implementation plan (placeholder)
    └── tasks.md         # Task breakdown (placeholder)
```

No `stories/` sub-directory — an SR is a leaf node, not a container.

### Step 3: Generate the SR spec.md

Create `specs/[###-sr-story-name]/spec.md` using the SR spec template located at `.specify/extensions/jira-hierarchy/templates/sr-spec-template.md`.

The SR spec.md should contain:

1. **SR Title and Metadata**: Name, type (technical/business), creation date, status, priority.
2. **Context**: Why this SR exists. What triggered it? Unlike a story under an epic, an SR must be fully self-contained — there is no parent epic to inherit context from.
3. **Description**: What this SR delivers, written as a user story format ("As a... I want... So that...") for business SRs, or as a technical objective for technical SRs.
4. **Functional Requirements**: All requirements scoped to this SR.
5. **User Scenarios & Acceptance Criteria**: Given/When/Then scenarios.
6. **Success Criteria**: Measurable outcomes.
7. **Assumptions**: Any assumptions.

### Step 4: Generate Placeholder plan.md

Create a placeholder `plan.md` referencing the SR's spec.md. The user should run `/speckit.plan` to fill it in.

### Step 5: Generate Placeholder tasks.md

Create a placeholder `tasks.md` referencing the SR's plan.md. The user should run `/speckit.tasks` to fill it in.

### Step 6: Confirm and Summarize

After creating the SR directory and artifacts:

1. Display the created file structure.
2. Summarize the SR scope.
3. Instruct the user on next steps.

## Output Format

```text
✅ Service Request specification created!

📂 specs/[###-sr-story-name]/
├── spec.md          # SR specification (self-contained)
├── plan.md          # Placeholder — run /speckit.plan to fill in
└── tasks.md         # Placeholder — run /speckit.tasks to fill in

Type: [Technical / Business] SR (standalone — no parent epic)

Next steps:
  1. Review specs/[###-sr-story-name]/spec.md
  2. Run /speckit.plan scoped to this SR's spec
  3. Run /speckit.tasks to generate the task breakdown
  4. Run /speckit.implement to build this SR
```

## Examples

### Example 1: SR with JIRA Issue ID (Technical)

```
/speckit.jira-hierarchy.sr [TECH-789] Upgrade Node.js from v18 to v22 — update runtime, fix breaking changes in dependencies, update CI pipeline
```

Creates:
```text
specs/tech-789-upgrade-node-to-22/
├── spec.md          # Technical SR specification
├── plan.md          # Placeholder
└── tasks.md         # Placeholder
```

Branch: `feature/tech-789-upgrade-node-to-22`

### Example 2: SR without JIRA Issue ID (Business)

```
/speckit.jira-hierarchy.sr Add CSV export button to the users list page — allow admins to download user data as CSV
```

Creates:
```text
specs/003-sr-add-export-csv-button/
├── spec.md          # Business SR specification
├── plan.md          # Placeholder
└── tasks.md         # Placeholder
```

Branch: `feature/003-sr-add-export-csv-button`

### Example 3: SR without JIRA Issue ID (Bug Fix)

```
/speckit.jira-hierarchy.sr Fix search pagination — search results page 2+ returns empty results due to incorrect offset calculation
```

Creates:
```text
specs/004-sr-fix-search-pagination/
├── spec.md          # Bug fix SR specification
├── plan.md          # Placeholder
└── tasks.md         # Placeholder
```

Branch: `feature/004-sr-fix-search-pagination`

## Notes

- SRs live at the same level as epics in `specs/` but are distinguished by the `sr-` prefix in the directory name.
- SRs are fully self-contained — no parent context to inherit, so the spec.md must include all relevant context.
- SRs follow the same `/speckit.plan` → `/speckit.tasks` → `/speckit.implement` workflow as epic stories.
- An SR can later be "promoted" to an epic if its scope grows — create an epic and move the SR content into a story under it.
- The `sr-` prefix makes it easy to distinguish standalone SRs from epics when scanning the `specs/` directory.
