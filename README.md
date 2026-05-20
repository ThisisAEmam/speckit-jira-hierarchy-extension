# JIRA Hierarchy Specs — Spec Kit Extension

A [Spec Kit](https://github.com/github/spec-kit) extension that organizes spec
directories in a JIRA-like Epic → User Story hierarchy, enabling structured,
independently-implementable specifications that share epic-level business context.

## Problem

Spec Kit's default behavior creates flat sibling spec directories. When working
with JIRA-style project management, this causes two issues:

1. **Flat siblings**: Each user story (login, registration, etc.) becomes a
   separate top-level spec directory with no shared context.
2. **Monolithic spec**: All stories are merged into a single spec directory,
   causing spec files to grow and churn as stories are added.

## Solution

This extension introduces a two-level hierarchy plus standalone service requests:

```text
specs/
├── 001-user-authentication/          # Epic directory
│   ├── spec.md                       # Epic-level business context & cross-cutting requirements
│   └── stories/
│       ├── 001-login-page/           # User story directory
│       │   ├── spec.md              # Story-specific requirements (references epic)
│       │   ├── plan.md              # Story implementation plan
│       │   └── tasks.md             # Story task breakdown
│       └── 002-registration-page/
│           ├── spec.md
│           ├── plan.md
│           └── tasks.md
└── 002-sr-upgrade-node-to-22/        # Standalone SR (no parent epic)
    ├── spec.md                       # Self-contained SR specification
    ├── plan.md                       # SR implementation plan
    └── tasks.md                      # SR task breakdown
```

- **Epic spec.md** captures shared business context, cross-cutting requirements,
  and a roadmap of stories.
- **Story spec.md** files contain story-specific logic while referencing the
  epic for inherited context.
- **SR spec.md** files are fully self-contained — no parent epic to inherit from.

## Commands

| Slash Command | Description |
|--------------|-------------|
| `/speckit.jira-hierarchy.epic` | Create an epic-level spec directory with high-level business context |
| `/speckit.jira-hierarchy.story` | Create a user story spec sub-directory inside an existing epic |
| `/speckit.jira-hierarchy.sr` | Create a standalone service request spec directory (no parent epic) |

### `/speckit.jira-hierarchy.epic`

Creates the parent epic directory with an epic-level `spec.md`.

```
/speckit.jira-hierarchy.epic User Authentication — implement all
authentication-related pages including login, registration, forgot password,
and email verification
```

**Produces:**

```text
specs/001-user-authentication/
├── spec.md          # Epic-level specification
└── stories/         # Empty — add stories next
```

### `/speckit.jira-hierarchy.story`

Creates a user story directory inside an existing epic with a full set of spec
artifacts.

```
/speckit.jira-hierarchy.story Login Page — email/password login with
remember-me and social login. Epic: user-authentication
```

**Produces:**

```text
specs/001-user-authentication/stories/001-login-page/
├── spec.md          # Story requirements (references epic context)
├── plan.md          # Placeholder — fill with /speckit.plan
└── tasks.md         # Placeholder — fill with /speckit.tasks
```

### `/speckit.jira-hierarchy.sr`

Creates a standalone service request directory — a user story with no parent
epic. Use for technical or business SRs that don't warrant a full epic.

```
/speckit.jira-hierarchy.sr Upgrade Node.js from v18 to v22 — update
runtime, fix breaking changes, update CI pipeline
```

**Produces:**

```text
specs/003-sr-upgrade-node-to-22/
├── spec.md          # Self-contained SR specification
├── plan.md          # Placeholder — fill with /speckit.plan
└── tasks.md         # Placeholder — fill with /speckit.tasks
```

## Workflow

### Epic → Stories workflow

```text
1. /speckit.jira-hierarchy.epic   → Create epic with high-level spec
2. /speckit.jira-hierarchy.story  → Add each user story to the epic
3. /speckit.plan                  → Generate implementation plan per story
4. /speckit.tasks                 → Break each story into tasks
5. /speckit.implement             → Build each story independently
```

### Standalone SR workflow

```text
1. /speckit.jira-hierarchy.sr     → Create standalone SR spec
2. /speckit.plan                  → Generate implementation plan
3. /speckit.tasks                 → Break into tasks
4. /speckit.implement             → Build the SR
```

## Installation

```bash

# From GitHub archive
specify extension add jira-hierarchy --from \
  https://github.com/ThisisAEmam/speckit-jira-hierarchy-extension/archive/refs/tags/0.1.0.zip

# Local development
specify extension add --dev /path/to/spec-kit-jira-hierarchy
```

## Configuration

Copy the config template after installation:

```bash
cp .specify/extensions/jira-hierarchy/config-template.yml \
   .specify/extensions/jira-hierarchy/jira-hierarchy-config.yml
```

See [config-template.yml](config-template.yml) for available options.

## JIRA Integration

### Automatic Issue ID Detection

The extension automatically detects JIRA issue IDs in your descriptions and uses them for directory and branch naming:

**Example with JIRA ID:**
```
/speckit.jira-hierarchy.epic EPIC-123 User Management System
```

Creates:
- Directory: `specs/001-epic-123-user-management-system/`
- Branch: `feature-set/epic-user-management-system`

**Example without JIRA ID:**
```
/speckit.jira-hierarchy.epic User Authentication System
```

Creates:
- Directory: `specs/001-user-authentication-system/`
- Branch: `feature-set/user-authentication-system`

### Browser-Assisted Import (Optional)

When creating **epics, stories, or service requests**, you can optionally provide a JIRA issue URL. The extension will:

1. Open the JIRA issue in VS Code's integrated browser
2. Let you authenticate via SSO (for private deployments)
3. Prompt you to provide key details from the issue
4. Optionally open a Confluence Technical Design Document (TDD) page
5. Pre-populate the spec template with extracted information

**Usage Example (Epic):**
```
/speckit.jira-hierarchy.epic Create user management features

[Copilot asks: "Do you have a JIRA issue URL?"]
You provide: https://your-company.atlassian.net/browse/EPIC-123
[Browser opens, you authenticate and review]

[Copilot asks: "Is there a related Confluence TDD?"]
You provide: https://your-company.atlassian.net/wiki/spaces/ENG/pages/12345
[Browser opens, you review technical design]

[Copilot prompts for: title, business context, scope items, technical notes]
[Spec is created with pre-populated data from JIRA and Confluence]
```

**Same flow works for:**
- ✅ `/speckit.jira-hierarchy.story` - Import story issues and TDDs
- ✅ `/speckit.jira-hierarchy.sr` - Import service request issues and TDDs

**Works with:**
- ✅ Private Atlassian instances (e.g., `private-deployment.atlassian.net`)
- ✅ SSO authentication
- ✅ JIRA Cloud and Server/Data Center
- ✅ Confluence pages (for Technical Design Documents)
- ✅ All command types (epics, stories, and service requests)

**See [JIRA_INTEGRATION.md](JIRA_INTEGRATION.md) for:**
- Detailed setup instructions
- API integration options (for full automation)
- Security considerations
- Custom field mapping
- Confluence TDD integration details
- Implementation roadmap

## Key Design Decisions

- **Epic spec.md is intentionally high-level** — no story-level implementation
  details. It provides shared context that all stories inherit.
- **Stories reference epics by link, not duplication** — cross-cutting
  requirements are referenced by ID (CCR-001, etc.), keeping story specs DRY.
- **Stories are independently implementable** — each story delivers user-facing
  value on its own. No story blocks another unless explicitly noted.
- **Adding stories never modifies other story specs** — only the parent epic's
  overview table is updated.
- **Task IDs include story prefixes** (S001-T001) for epic-wide traceability.
- **SRs are self-contained** — the `sr-` prefix in the directory name
  distinguishes them from epics at a glance. An SR can be promoted to an epic
  if its scope grows.

## License

MIT
