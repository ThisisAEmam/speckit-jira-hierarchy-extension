---
description: "Template for story-level implementation plan within an epic"
---

# Implementation Plan: [STORY NAME]

**Story**: [jira-id-story-name] *(e.g., story-456-user-profile-management or 001-login-page)* | **Epic**: [###-jira-id-epic-name]
**Branch**: `feature/[jira-id-story-name]` *(e.g., feature/story-456-user-profile-management or feature/001-login-page)*
**Date**: [DATE]
**Story Spec**: `specs/[###-jira-id-epic-name]/stories/[jira-id-story-name]/spec.md`
**Epic Spec**: `specs/[###-jira-id-epic-name]/spec.md`

---

## Summary

<!--
  Extract from:
  1. The story's spec.md — primary requirement and user-facing behavior
  2. The epic's spec.md — relevant cross-cutting context
  Combine into a concise summary of what this plan covers.
-->

[Brief summary of what this story implements and how it fits into the parent epic]

## Epic Context

<!--
  Reference the parent epic's technical notes and cross-cutting requirements
  that influence this story's implementation plan.
-->

**Parent Epic**: [Epic Title]
**Applicable Cross-Cutting Requirements**: CCR-001, CCR-002, CCR-003 (see epic spec.md)

**Shared Infrastructure**: [Note any shared components, services, or patterns established by the epic or other stories]

## Technical Context

**Language/Version**: [e.g., TypeScript 5.x, Python 3.11]
**Primary Dependencies**: [e.g., React, FastAPI]
**Storage**: [if applicable, e.g., PostgreSQL, localStorage]
**Testing**: [e.g., Jest, pytest]
**Target Platform**: [e.g., Web browser, iOS 15+]

## Constitution Check

*GATE: Must pass before implementation.*

[Gates determined based on constitution file]

## Project Structure

### Documentation (this story)

```text
specs/[###-jira-id-epic-name]/stories/[jira-id-story-name]/
├── spec.md          # Story specification
├── plan.md          # This file
└── tasks.md         # Task breakdown (run /speckit.tasks)
```

### Source Code

<!--
  Define where this story's code lives within the project structure.
  Reference shared components from the epic where applicable.
-->

```text
src/
├── [story-specific paths]
└── [shared paths from epic]

tests/
├── [story-specific test paths]
```

## Implementation Phases

### Phase 0: Research & Shared Dependencies

<!--
  Identify what needs to be researched or set up before implementing this story.
  Reference components from other stories if dependencies exist.
-->

- [ ] Review epic-level cross-cutting requirements
- [ ] Identify shared components already implemented by prior stories
- [ ] Research story-specific technical requirements

### Phase 1: Design & Architecture

<!--
  Story-specific design decisions. Reference epic-level architecture where applicable.
-->

- [ ] Define component/module boundaries for this story
- [ ] Design data flow specific to this story
- [ ] Identify integration points with shared epic infrastructure

### Phase 2: Implementation

<!--
  To be expanded by /speckit.tasks into detailed task breakdown.
-->

[Implementation details will be populated by running /speckit.tasks]

---

**Input**: Story specification from `specs/[###-jira-id-epic-name]/stories/[jira-id-story-name]/spec.md`
**Epic Context**: `specs/[###-jira-id-epic-name]/spec.md`

**Next**: Run `/speckit.tasks` to generate the actionable task list for this story.
