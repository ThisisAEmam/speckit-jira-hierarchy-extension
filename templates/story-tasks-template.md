---
description: "Template for story-level task breakdown within an epic"
---

# Tasks: [STORY NAME]

**Story**: [jira-id-story-name] *(e.g., story-456-user-profile-management or 001-login-page)* | **Epic**: [###-jira-id-epic-name]
**Input**: Story plan from `specs/[###-jira-id-epic-name]/stories/[jira-id-story-name]/plan.md`
**Story Spec**: `specs/[###-jira-id-epic-name]/stories/[jira-id-story-name]/spec.md`
**Epic Spec**: `specs/[###-jira-id-epic-name]/spec.md`

**Prerequisites**: plan.md (required), spec.md (required), epic spec.md (for cross-cutting context)

**Organization**: Tasks are scoped to THIS story only. Cross-cutting setup tasks shared across stories should be implemented once and referenced, not duplicated.

---

## Format: `[ID] [P?] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions
- Task IDs are prefixed with the story number for traceability (e.g., S001-T001 for story 001, task 001)

---

<!--
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.

  The /speckit.tasks command MUST replace these with actual tasks based on:
  - Requirements from the story's spec.md
  - Cross-cutting requirements from the epic's spec.md
  - Architecture decisions from the story's plan.md
  - Shared components already available from the epic or other stories

  Tasks MUST be scoped to THIS story only.
  DO NOT include tasks for other stories in the same epic.
  DO NOT duplicate shared infrastructure tasks already completed by another story.
  DO reference shared components when this story needs to integrate with them.
-->

## Phase 1: Story Setup

**Purpose**: Initialize story-specific structure and verify shared dependencies

- [ ] S[###]-T001 Verify shared epic infrastructure is available (from epic cross-cutting requirements)
- [ ] S[###]-T002 Create story-specific directory structure per plan.md
- [ ] S[###]-T003 [P] Set up story-specific configuration/environment

---

## Phase 2: Core Implementation

**Purpose**: Implement the story's primary functionality

- [ ] S[###]-T004 [P] Create [Entity/Model] in src/[path]
- [ ] S[###]-T005 Implement [Service/Logic] in src/[path] (depends on T004)
- [ ] S[###]-T006 Implement [UI Component/Endpoint] in src/[path]
- [ ] S[###]-T007 Add validation and error handling per story spec
- [ ] S[###]-T008 Integrate with shared epic components (if applicable)

**Checkpoint**: Story core functionality should be working

---

## Phase 3: Testing & Validation

**Purpose**: Verify story meets acceptance criteria from spec.md

- [ ] S[###]-T009 [P] Write tests for Scenario 1 from spec.md
- [ ] S[###]-T010 [P] Write tests for Scenario 2 from spec.md
- [ ] S[###]-T011 [P] Write tests for edge cases from spec.md
- [ ] S[###]-T012 Validate against story success criteria
- [ ] S[###]-T013 Validate against applicable epic cross-cutting requirements

**Checkpoint**: All acceptance scenarios passing, story independently functional

---

## Phase 4: Polish

**Purpose**: Final cleanup scoped to this story

- [ ] S[###]-T014 [P] Code cleanup and documentation
- [ ] S[###]-T015 [P] Accessibility and responsiveness check (if UI story)
- [ ] S[###]-T016 Update epic spec.md story status to "Complete"

---

## Dependencies

### From Epic (Shared)

- [List shared infrastructure/components this story depends on]
- [These should already exist or be created by an earlier story]

### Story-Internal

- Models before services
- Services before UI/endpoints
- Core implementation before integration with shared components
- All implementation before testing

### Parallel Opportunities

- All tasks marked [P] can run in parallel within their phase
- Testing tasks can run in parallel
- Story is independently completable — does not block other stories

---

## Notes

- Task IDs use story prefix (S[###]-T###) for epic-wide traceability
- Reference epic cross-cutting requirements by CCR-ID in task descriptions
- Commit after each task or logical group
- Validate story independently at each checkpoint
- On completion, update the parent epic's stories overview table
