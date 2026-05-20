---
description: "Create an epic-level spec directory with high-level business context and requirements"
---

# Create Epic Specification

## Purpose

Create an **epic-level specification directory** that serves as a parent container for related user stories. The epic spec captures high-level business context, goals, and cross-cutting requirements that apply to all child user stories.

This mirrors a JIRA epic: a large body of work that can be broken down into smaller user stories, each implemented independently but sharing the epic's overarching business context.

## User Input

$ARGUMENTS

## Steps

### Step 0 (Optional): Import from JIRA

If the user mentions a JIRA issue URL, or if you detect they might have one:

1. **Check for URL in input**: Look for patterns like `https://*.atlassian.net/browse/` or ask: "Do you have a JIRA issue URL for this epic? (Provide URL or 'skip')"

2. **If URL provided**:
   - Use the `open_browser_page` tool to open the JIRA issue URL in VS Code's integrated browser
   - Display message: "Opening JIRA issue in browser. Please complete SSO authentication if prompted and review the issue details."
   - Wait for user confirmation: "When you're ready to proceed, type 'continue' or describe the key details"

3. **Extract JIRA details**:
   - **Issue ID**: Auto-detect from URL (e.g., `EPIC-123` from `https://private-deployment.atlassian.net/browse/EPIC-123`)
   - Ask user to provide or confirm:
     - Issue title/summary (for epic name)
     - Business context from description (for "Business Context" section)
     - Key capabilities or scope items (for "In Scope" section)
     - Priority level (P1/P2/P3)
   
4. **Confluence TDD (Technical Design Document)**:
   - Ask: "Is there a related Confluence Technical Design Document? (Provide URL or 'skip')"
   - If provided:
     - Use `open_browser_page` to open Confluence page
     - User reviews and provides technical context
     - Extract: Architecture overview, technical constraints, key technologies, API specifications, data models
     - Use this information to populate the "Technical Notes" section and inform cross-cutting requirements

5. **Proceed to Step 1** with extracted data to use for epic creation

**Note**: For private Atlassian deployments (e.g., private-deployment.atlassian.net), the user will authenticate via SSO in the browser. This is handled automatically by the browser - no special configuration needed.

### Step 1: Determine Epic Name and Number

From the user's description (or JIRA import data from Step 0), derive:

1. **JIRA Issue ID**: Check if the user's description contains a JIRA issue ID (format: `XXXX-####` where XXXX is the project key like EPIC, PROJ, TEAM, etc., and #### is the issue number). Extract it if present (e.g., `EPIC-123` from "EPIC-123 User Management System").
2. **Epic number**: The next sequential number in the `specs/` directory (e.g., `001`, `002`, `003`). Scan existing directories in `specs/` to determine the next available number.
3. **Epic slug**: A kebab-case name derived from the epic description (e.g., `user-authentication`, `payment-processing`, `individual-service-pin`).
4. **Epic directory name**: 
   - If JIRA ID found: Combine as `[number]-[jira-id-lowercase]-[slug]` (e.g., `001-epic-123-user-management-system`)
   - If no JIRA ID: Combine as `[number]-[slug]` (e.g., `001-user-authentication`)
5. **Branch name**:
   - If JIRA ID found: `feature-set/[jira-project-key-lowercase]-[slug]` (e.g., `feature-set/epic-user-management-system`)
   - If no JIRA ID: `feature-set/[slug]` (e.g., `feature-set/user-authentication`)

### Step 2: Create the Epic Directory Structure

Create the following directory structure:

```text
specs/
└── [###-epic-name]/
    ├── spec.md          # Epic-level specification (high-level business context)
    └── stories/         # Directory where user story sub-specs will be created
```

The `stories/` directory is created empty — user stories are added later via `/speckit.jira-hierarchy.story`.

### Step 3: Generate the Epic-Level spec.md

Create `specs/[###-epic-name]/spec.md` using the epic spec template located at `.specify/extensions/jira-hierarchy/templates/epic-spec-template.md`.

The epic-level spec.md should contain:

1. **Epic Title and Metadata**: Name, creation date, status, branch naming convention.
2. **Business Context**: The high-level business problem this epic addresses. Why does this epic exist? What business value does it deliver?
3. **Scope Overview**: What is included and excluded from this epic. List the anticipated user stories at a high level without detailed requirements.
4. **Cross-Cutting Requirements**: Requirements that apply across ALL user stories within this epic (e.g., shared authentication, consistent UI patterns, common error handling, shared data models).
5. **Success Criteria**: Epic-level success metrics that span across all stories.
6. **Assumptions & Constraints**: Business and technical assumptions that apply to the entire epic.
7. **User Stories Overview**: A table listing anticipated user stories with brief descriptions and priorities. This acts as a roadmap — detailed specs live in each story's own directory.

**IMPORTANT**: The epic spec.md should NOT contain story-level implementation details. It provides the "big picture" context that each user story inherits and references.

### Step 4: Confirm and Summarize

After creating the epic directory and spec.md:

1. Display the created file structure.
2. Summarize the epic's scope and listed user stories.
3. Instruct the user to run `/speckit.jira-hierarchy.story` for each user story they want to spec out within this epic.

## Output Format

```text
✅ Epic specification created!

📂 specs/[###-epic-name]/
├── spec.md          # Epic-level specification
└── stories/         # Add user stories with /speckit.jira-hierarchy.story

Next steps:
  1. Review specs/[###-epic-name]/spec.md
  2. Run /speckit.jira-hierarchy.story to add user stories to this epic
```

## Examples

### Example 1: Epic with JIRA Issue ID

```
/speckit.jira-hierarchy.epic EPIC-123 User Management System - Comprehensive user administration features
```

Creates:
```text
specs/001-epic-123-user-management-system/
├── spec.md          # High-level User Management System epic context
└── stories/         # Will contain related stories
```

Branch: `feature-set/epic-user-management-system`

### Example 2: Epic without JIRA Issue ID

```
/speckit.jira-hierarchy.epic User Authentication - implement all authentication-related pages including login, registration, forgot password, and email verification
```

Creates:
```text
specs/002-user-authentication/
├── spec.md          # High-level auth epic context
└── stories/         # Will contain login, registration, etc.
```

Branch: `feature-set/user-authentication`

## Notes

- Epic spec.md is intentionally high-level — it provides shared context, not implementation details.
- Each user story within the epic will have its own full set of spec artifacts (spec.md, plan.md, tasks.md, etc.).
- Story-level specs reference the parent epic's spec.md for business context inheritance.
- The epic directory acts as a namespace to group related stories and prevent spec sprawl.
- When adding a new user story to an existing epic, the epic spec.md's "User Stories Overview" table should be updated to include the new story.
