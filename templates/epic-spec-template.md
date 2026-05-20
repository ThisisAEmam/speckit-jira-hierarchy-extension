---
description: "Template for epic-level specification"
---

# Epic Specification: [EPIC NAME]

**Epic ID**: [###-jira-id-epic-name] *(e.g., 001-epic-123-user-management-system or 001-user-authentication if no JIRA ID)*
**JIRA Issue**: [JIRA-ID] *(e.g., EPIC-123, or "N/A" if not from JIRA)*
**Created**: [DATE]
**Status**: Draft
**Branch Convention**: `feature-set/[jira-project-key]-[epic-name]` *(e.g., feature-set/epic-user-management-system or feature-set/user-authentication)*

---

## Business Context

<!--
  Describe the high-level business problem this epic addresses.
  Why does this epic exist? What business value does it deliver?
  This context is inherited by ALL user stories within this epic.
-->

[Describe the overarching business problem and opportunity. What pain point does this epic solve? Who benefits and how?]

## Scope

### In Scope

<!--
  List what this epic covers at a high level.
  Be explicit about boundaries to prevent scope creep.
-->

- [High-level capability 1]
- [High-level capability 2]
- [High-level capability 3]

### Out of Scope

- [Explicitly excluded capability 1]
- [Explicitly excluded capability 2]

## Cross-Cutting Requirements

<!--
  Requirements that apply to ALL user stories within this epic.
  Story-level specs inherit these by reference — do NOT duplicate them in each story.
  Examples: shared UI patterns, authentication requirements, error handling standards,
  performance baselines, accessibility requirements, shared data models.
-->

- **CCR-001**: [Cross-cutting requirement, e.g., "All pages MUST use the shared design system components"]
- **CCR-002**: [Cross-cutting requirement, e.g., "All API calls MUST include authentication tokens"]
- **CCR-003**: [Cross-cutting requirement, e.g., "All forms MUST have client-side and server-side validation"]
- **CCR-004**: [Cross-cutting requirement, e.g., "All user-facing errors MUST display user-friendly messages"]
- **CCR-005**: [Cross-cutting requirement, e.g., "All pages MUST be responsive and accessible (WCAG 2.1 AA)"]

## User Stories Overview

<!--
  High-level roadmap of user stories in this epic.
  Each story will have its own detailed spec in stories/[###-story-name]/spec.md.
  Update this table as stories are added via /speckit.jira-hierarchy.story.
-->

| # | Story | Priority | Status | Description |
|---|-------|----------|--------|-------------|
| 001 | [Story Name] | P1 | Not Started | [Brief one-line description] |
| 002 | [Story Name] | P2 | Not Started | [Brief one-line description] |
| 003 | [Story Name] | P3 | Not Started | [Brief one-line description] |

## Epic-Level Success Criteria

<!--
  Measurable outcomes that span across ALL user stories.
  These are achieved when the epic as a whole is complete, not per story.
-->

- **ESC-001**: [Epic-level metric, e.g., "All authentication flows achieve < 3 second load time"]
- **ESC-002**: [Epic-level metric, e.g., "User drop-off rate during auth flows < 10%"]
- **ESC-003**: [Epic-level metric, e.g., "Zero critical security vulnerabilities in auth implementation"]

## Assumptions & Constraints

<!--
  Business and technical assumptions that apply to the entire epic.
  Story-level specs inherit these — only add story-specific assumptions in story specs.
-->

### Assumptions

- [Assumption, e.g., "Users have modern browsers (last 2 versions)"]
- [Assumption, e.g., "Backend API is available and documented"]
- [Assumption, e.g., "Design mockups will be provided before implementation"]

### Constraints

- [Constraint, e.g., "Must integrate with existing auth provider (OAuth 2.0)"]
- [Constraint, e.g., "Must support mobile and desktop viewports"]
- [Constraint, e.g., "Must comply with GDPR data handling requirements"]

## Technical Notes

<!--
  Optional: High-level technical context that applies to all stories.
  Keep this brief — detailed technical decisions belong in story-level plan.md files.
-->

- [Technical note, e.g., "Shared component library at src/components/auth/"]
- [Technical note, e.g., "State management via existing Redux store"]
- [Technical note, e.g., "API endpoints documented in /api/v2/auth/*"]

---

**Stories Directory**: `specs/[###-jira-id-epic-name]/stories/` *(e.g., specs/001-epic-123-user-management-system/stories/ or specs/001-user-authentication/stories/)*

Use `/speckit.jira-hierarchy.story` to add user stories to this epic.
