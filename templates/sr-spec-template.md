---
description: "Template for standalone service request (SR) specification"
---

# Service Request: [SR NAME]

**SR ID**: [jira-id-sr-name] *(e.g., tech-789-upgrade-node-to-22 or 003-sr-upgrade-node-to-22 if no JIRA ID)*
**JIRA Issue**: [JIRA-ID] *(e.g., TECH-789, or "N/A" if not from JIRA)*
**Type**: [Technical / Business]
**Created**: [DATE]
**Status**: Draft
**Priority**: [P1/P2/P3]
**Branch Convention**: `feature/[jira-id-sr-name]` *(e.g., feature/tech-789-upgrade-node-to-22 or feature/003-sr-upgrade-node-to-22)*

---

## Context

<!--
  Why does this SR exist? What triggered it?
  Since an SR has no parent epic, this section must be fully self-contained.
  Provide enough background for anyone to understand the problem without external context.
-->

[Describe the context, trigger, and motivation for this service request. What problem exists? What event or observation prompted this work?]

## Description

<!--
  For business SRs, use the user story format.
  For technical SRs, describe the technical objective directly.
-->

<!-- Business SR format: -->
**As a** [user role],
**I want to** [action/capability],
**So that** [business value/outcome].

<!-- Technical SR format (use instead of above if technical): -->
<!-- **Objective**: [What technical outcome this SR achieves] -->
<!-- **Motivation**: [Why this technical work is necessary now] -->

[Expand with additional detail about what this SR specifically covers.]

## Functional Requirements

<!--
  All requirements for this SR. Since there is no parent epic,
  every requirement must be listed here — nothing is inherited.
-->

- **FR-001**: [Specific requirement]
- **FR-002**: [Specific requirement]
- **FR-003**: [Specific requirement]
- **FR-004**: [Specific requirement]

## User Scenarios & Acceptance Criteria *(mandatory)*

<!--
  Detailed Given/When/Then scenarios.
  For technical SRs, these may describe system behavior rather than user interaction.
-->

### Scenario 1: [Happy Path Title]

**Given** [initial state/precondition],
**When** [action],
**Then** [expected outcome].

### Scenario 2: [Alternative/Error Path Title]

**Given** [initial state/precondition],
**When** [action/error condition],
**Then** [expected outcome/error handling].

### Edge Cases

- What happens when [boundary condition]?
- How does the system handle [error scenario]?

## Key Entities *(include if SR involves data)*

- **[Entity 1]**: [What it represents, key attributes]
- **[Entity 2]**: [What it represents, relationships]

## Success Criteria

<!--
  Measurable outcomes that validate this SR is complete.
-->

- **SC-001**: [Measurable metric]
- **SC-002**: [Measurable metric]
- **SC-003**: [Measurable metric]

## Assumptions

- [Assumption about scope, environment, or dependencies]
- [Assumption about scope, environment, or dependencies]

## Impact & Risk

<!--
  Optional but recommended for technical SRs.
  What systems or features could be affected?
-->

- **Affected areas**: [List components, services, or features impacted]
- **Risk level**: [Low / Medium / High]
- **Rollback plan**: [How to revert if something goes wrong]

---

## Spec Artifacts

```text
specs/[jira-id-sr-name]/
├── spec.md          # This file
├── plan.md          # Implementation plan (run /speckit.plan)
└── tasks.md         # Task breakdown (run /speckit.tasks)
```

*(e.g., specs/tech-789-upgrade-node-to-22/ or specs/003-sr-upgrade-node-to-22/)*

**Next**: Run `/speckit.plan` to create the implementation plan, then `/speckit.tasks` to break it into actionable tasks.
