---
description: "Create a user story spec sub-directory inside an existing epic with full spec artifacts"
---

# Create User Story Specification

## Purpose

Create a **user story-level specification directory** inside an existing epic. Each user story gets its own complete set of spec artifacts (spec.md, plan.md, tasks.md, etc.) scoped to that story's business logic, while inheriting and referencing the parent epic's overarching context.

This mirrors a JIRA user story under an epic: a focused, independently implementable piece of work that contributes to the epic's broader goals.

## User Input

$ARGUMENTS

## Steps

### Step 0 (Optional): Import from JIRA

If the user mentions a JIRA issue URL, or if you detect they might have one:

1. **Check for URL in input**: Look for patterns like `https://*.atlassian.net/browse/` or ask: "Do you have a JIRA issue URL for this story? (Provide URL or 'skip')"

2. **If URL provided**:
   - Use the `open_browser_page` tool to open the JIRA issue URL in VS Code's integrated browser
   - Display message: "Opening JIRA issue in browser. Please complete SSO authentication if prompted and review the issue details."
   - Wait for user confirmation: "When you're ready to proceed, type 'continue' or describe the key details"

3. **Extract JIRA details**:
   - **Issue ID**: Auto-detect from URL (e.g., `STORY-456` from `https://private-deployment.atlassian.net/browse/STORY-456`)
   - Ask user to provide or confirm:
     - Issue title/summary (for story name)
     - Story description (for "Story Description" section)
     - Acceptance criteria (for "User Scenarios & Acceptance Criteria" section)
     - Functional requirements (for "Functional Requirements" section)
     - Priority level (P1/P2/P3)
   
4. **Confluence TDD (Technical Design Document)**:
   - Ask: "Is there a related Confluence Technical Design Document? (Provide URL or 'skip')"
   - If provided:
     - Use `open_browser_page` to open Confluence page
     - User reviews and provides technical context
     - Extract: Architecture details, API specifications, data models, implementation guidelines
     - Use this information to inform the story's technical context and implementation plan

5. **Proceed to Step 1** with extracted data to use for story creation

**Note**: For private Atlassian deployments (e.g., private-deployment.atlassian.net), the user will authenticate via SSO in the browser. This is handled automatically by the browser - no special configuration needed.

### Step 1: Identify the Parent Epic

1. **List existing epics**: Scan `specs/` for epic directories (directories that contain a `spec.md` and a `stories/` sub-directory).
2. **Match or prompt**: If the user specifies which epic this story belongs to, match it. If ambiguous, list available epics and ask the user to confirm.
3. **Validate**: Ensure the parent epic directory exists and has a valid `spec.md`.

### Step 2: Determine Story Name and Number

From the user's description (or JIRA import data from Step 0), derive:

1. **JIRA Issue ID**: Check if the user's description contains a JIRA issue ID (format: `XXXX-####` where XXXX is the project key like STORY, PROJ, TEAM, etc., and #### is the issue number). Extract it if present (e.g., `STORY-456` from "# [STORY-456] User Profile Management").
2. **Story number**: The next sequential number within the epic's `stories/` directory (e.g., `001`, `002`, `003`). Scan existing sub-directories in `specs/[epic]/stories/` to determine the next available number.
3. **Story slug**: A kebab-case name derived from the story description (e.g., `login-page`, `create-individual-service-pin`).
4. **Story directory name**: 
   - If JIRA ID found: `[jira-id-lowercase]-[slug]` (e.g., `story-456-user-profile-management`)
   - If no JIRA ID: `[number]-[slug]` (e.g., `001-login-page`)
5. **Branch name**:
   - If JIRA ID found: `feature/[jira-id-lowercase]-[slug]` (e.g., `feature/story-456-user-profile-management`)
   - If no JIRA ID: `feature/[number]-[slug]` (e.g., `feature/001-login-page`)

### Step 3: Read the Parent Epic Context

Before generating story artifacts, read the parent epic's `spec.md` to understand:

- The epic's business context and goals
- Cross-cutting requirements that apply to this story
- Other planned or existing user stories (for awareness of dependencies/overlap)
- Epic-level success criteria
- Shared assumptions and constraints

This context will be referenced in the story's spec.md and used to inform the story-level plan and tasks.

### Step 4: Create the Story Directory Structure

Create the following directory structure:

```text
specs/[###-epic-name]/
└── stories/
    └── [###-story-name]/
        ├── spec.md          # Story-level specification
        ├── plan.md          # Story-level implementation plan (initially empty placeholder)
        └── tasks.md         # Story-level task breakdown (initially empty placeholder)
```

### Step 5: Generate the Story-Level spec.md

Create `specs/[epic]/stories/[story]/spec.md` using the story spec template located at `.specify/extensions/jira-hierarchy/templates/story-spec-template.md`.

The story-level spec.md should contain:

1. **Story Title and Metadata**: Name, parent epic reference, creation date, status, priority.
2. **Epic Context Reference**: A clear link back to the parent epic's spec.md with a summary of the relevant epic-level business context. Include:
   - The epic's business goal (summarized)
   - Cross-cutting requirements from the epic that apply to this story
   - How this story contributes to the epic's overall success
3. **Story Description**: What this specific user story delivers. The focused business logic and user-facing behavior.
4. **Functional Requirements**: Story-specific requirements (FR-001, FR-002, etc.). These are scoped to THIS story only — shared requirements are referenced from the epic.
5. **User Scenarios & Acceptance Criteria**: Detailed Given/When/Then scenarios for this story.
6. **Success Criteria**: Story-level measurable outcomes.
7. **Assumptions**: Story-specific assumptions (in addition to epic-level ones).
8. **Dependencies**: Other stories in this epic that this story depends on or interacts with.

### Step 6: Generate Placeholder plan.md

Create `specs/[epic]/stories/[story]/plan.md` using the story plan template at `.specify/extensions/jira-hierarchy/templates/story-plan-template.md`.

This is a placeholder that references:
- The parent epic for shared context
- The story's own spec.md for requirements
- To be filled in by running `/speckit.plan` from within the story context

### Step 7: Generate Placeholder tasks.md

Create `specs/[epic]/stories/[story]/tasks.md` using the story tasks template at `.specify/extensions/jira-hierarchy/templates/story-tasks-template.md`.

This is a placeholder that references:
- The story's plan.md
- To be filled in by running `/speckit.tasks` from within the story context

### Step 8: Update the Epic's User Stories Overview

Open the parent epic's `spec.md` and update the **User Stories Overview** table to include the newly created story with its number, name, priority, and status.

### Step 9: Confirm and Summarize

After creating the story directory and artifacts:

1. Display the created file structure.
2. Summarize the story's scope and how it relates to the epic.
3. Instruct the user on next steps (review spec.md, then run `/speckit.plan` and `/speckit.tasks` for this story).

## Output Format

```text
✅ User story specification created!

📂 specs/[###-epic-name]/stories/[###-story-name]/
├── spec.md          # Story-level specification (references epic context)
├── plan.md          # Placeholder — run /speckit.plan to fill in
└── tasks.md         # Placeholder — run /speckit.tasks to fill in

🔗 Parent Epic: specs/[###-epic-name]/spec.md (updated with new story reference)

Next steps:
  1. Review specs/[###-epic-name]/stories/[###-story-name]/spec.md
  2. Run /speckit.plan scoped to this story's spec
  3. Run /speckit.tasks to generate the task breakdown
  4. Run /speckit.implement to build this story
```

## Examples

### Example 1: Story with JIRA Issue ID

```
/speckit.jira-hierarchy.story [STORY-456] User Profile Management - Allow users to update their profile information
```

Creates:
```text
specs/001-epic-123-user-management-system/
├── spec.md                          # Epic-level (updated with story reference)
└── stories/
    └── story-456-user-profile-management/
        ├── spec.md                  # User Profile Management requirements
        ├── plan.md                  # Placeholder for implementation plan
        └── tasks.md                 # Placeholder for task breakdown
```

Branch: `feature/story-456-user-profile-management`

### Example 2: Story without JIRA Issue ID

```
/speckit.jira-hierarchy.story Login Page - implement the login page with email/password authentication, remember me, and social login options. This belongs to the user-authentication epic.
```

Creates:
```text
specs/002-user-authentication/
├── spec.md                          # Epic-level (updated with story reference)
└── stories/
    └── 001-login-page/
        ├── spec.md                  # Login page specific requirements
        ├── plan.md                  # Placeholder for implementation plan
        └── tasks.md                 # Placeholder for task breakdown
```

Branch: `feature/001-login-page`

## Notes

- Each story spec.md **always** starts with a reference to the parent epic's business context.
- Story specs inherit epic-level cross-cutting requirements by reference, not by duplication.
- Running `/speckit.plan` after story creation should read BOTH the epic spec.md AND the story spec.md to produce a comprehensive plan.
- Running `/speckit.tasks` should produce tasks scoped to this story only.
- Stories are independently implementable — completing one story should deliver user-facing value without requiring other stories.
- Adding a new story never modifies existing story specs — it only updates the parent epic's overview table.
- If the user doesn't specify which epic a story belongs to, list available epics and ask.
