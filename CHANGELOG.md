# Changelog

All notable changes to this extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-05-17

### Added

- `/speckit.jira-hierarchy.sr` command — create standalone service request (SR) spec directories with no parent epic
- SR spec template for self-contained technical and business service requests

## [1.0.0] - 2026-05-17

### Added

- `/speckit.jira-hierarchy.epic` command — create epic-level spec directories with high-level business context
- `/speckit.jira-hierarchy.story` command — create user story spec sub-directories inside existing epics
- Epic spec template with cross-cutting requirements, scope, and stories overview table
- Story spec template with epic context inheritance and independent acceptance criteria
- Story plan template with epic context references
- Story tasks template with story-prefixed task IDs for traceability
- Configuration template for naming conventions and artifact generation
