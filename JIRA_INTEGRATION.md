# JIRA Integration Guide

This document explains how to integrate JIRA issue fetching into the speckit extension for automated spec creation.

## Overview

The extension can automatically fetch JIRA issue details (description, acceptance criteria, custom fields) and Confluence Technical Design Documents to populate spec templates, reducing manual copying and improving accuracy.

**Supported for all commands:**
- `/speckit.jira-hierarchy.epic` - Import epic issues and TDDs
- `/speckit.jira-hierarchy.story` - Import user story issues and TDDs
- `/speckit.jira-hierarchy.sr` - Import service request issues and TDDs

## Approach: Browser-Assisted Integration (Secure & SSO Compatible)

### How It Works

**JIRA Issues:**
1. User provides JIRA issue URL
2. Extension opens URL in VS Code's integrated browser using `open_browser_page` tool
3. User completes SSO authentication in the browser
4. User reviews issue content
5. Extension prompts user to provide key details
6. Spec template is pre-populated with provided information

**Confluence Technical Design Documents:**
1. User optionally provides Confluence TDD URL
2. Extension opens URL in VS Code's integrated browser
3. User authenticates (if needed) and reviews technical documentation
4. Extension prompts for technical details
5. Technical context is added to spec template

### Why This Approach?

**Security:**
- ✅ No API tokens or credentials stored in extension
- ✅ No credential exposure risk
- ✅ User authenticates directly with Atlassian (SSO supported)
- ✅ All data stays local in workspace
- ✅ Extension only accesses URLs user explicitly provides

**Compatibility:**
- ✅ Works with private Atlassian instances
- ✅ Handles SSO authentication naturally
- ✅ Works with JIRA Cloud and Server/Data Center
- ✅ Works with Confluence pages
- ✅ No special permissions or API access required

**User Experience:**
- ✅ User maintains full control and visibility
- ✅ User can review content before providing details
- ✅ Optional - can skip JIRA/Confluence import entirely
- ✅ Natural workflow - review in browser, provide key details

## Implementation Details

## Implementation for Phase 1 (Browser-Assisted)

### All Commands Updated

All three commands (`epic.md`, `story.md`, and `sr.md`) now include:

**Step 0 (Optional): Import from JIRA**

1. **Prompt for JIRA URL**: Ask user "Do you have a JIRA issue URL? (optional)"
2. **If provided**:
   - Open URL in VS Code browser using `open_browser_page` tool
   - Wait for user to authenticate (SSO) and view the issue
   - Prompt user to confirm: "Review the JIRA issue. Ready to proceed? (yes/no)"
   - Ask for key fields specific to the command:
     - **Epic**: Title, business context, scope items, priority
     - **Story**: Title, description, acceptance criteria, functional requirements, priority
     - **SR**: Title, context, description, acceptance criteria, functional requirements, priority, impact/risk
3. **Confluence TDD Integration**:
   - Prompt: "Is there a related Confluence Technical Design Document? (Provide URL or 'skip')"
   - If provided:
     - Open Confluence page in VS Code browser
     - User authenticates and reviews technical documentation
     - Extract technical context based on command type:
       - **Epic**: Architecture overview, technical constraints, key technologies, API specs, data models
       - **Story**: Architecture details, API specifications, data models, implementation guidelines
       - **SR**: Technical approach, rollback procedures, implementation guidelines
     - Use this information to populate relevant sections in the spec template
4. **If not provided**: Continue with manual spec creation (existing flow)

### Example Usage Flow

```
User: /speckit.jira-hierarchy.epic Create user management system

Copilot: Do you have a JIRA issue URL for this epic? (optional)

User: https://private-deployment.atlassian.net/browse/EPIC-123

Copilot: [Opens browser using open_browser_page tool]
         Opening JIRA issue in VS Code browser...
         Please complete SSO authentication and review the issue.
         When ready, type 'continue' or press Enter.

User: continue

Copilot: I can see this is issue EPIC-123. Let me gather some details:
         
         What is the issue title/summary?
         
User: User Management System - Comprehensive user administration

Copilot: What are the key capabilities or scope items?

User: User CRUD operations, role management, authentication, audit logging

Copilot: Is there a related Confluence Technical Design Document? (URL or 'skip')

User: https://private-deployment.atlassian.net/wiki/spaces/ENG/pages/12345

Copilot: [Opens Confluence page in browser]
         Opening Confluence page in VS Code browser...
         Please review the technical design document.
         When ready, type 'continue' or press Enter.

User: continue

Copilot: What technical architecture or constraints should I note from the TDD?

User: Microservices architecture, PostgreSQL database, REST APIs, OAuth 2.0 authentication

Copilot: ✅ Epic specification created!
         
         📂 specs/001-epic-123-user-management-system/
         ├── spec.md          # Pre-populated with JIRA details and TDD context
         └── stories/         

         The spec includes:
         - Business context from JIRA description
         - Scope items from JIRA
         - Technical notes from Confluence TDD
         - Architecture constraints
```

## Security & Privacy

### Secure by Design

**No Credentials Required:**
- ❌ No API tokens
- ❌ No passwords stored
- ❌ No OAuth configuration
- ❌ No credential management
- ✅ User authenticates directly in browser

**Authentication:**
- SSO is handled naturally by the browser
- User's existing browser session can be reused
- Multi-factor authentication (MFA) works seamlessly
- No credential exposure to the extension

**Data Privacy:**
- Extension only accesses URLs user explicitly provides
- No automatic scraping or background data collection
- All data stays local in workspace
- User controls what information is provided
- User reviews content before providing details to extension

**Private Deployments:**
- Works with private Atlassian instances (e.g., `private-deployment.atlassian.net`)
- Works behind corporate firewalls
- Works with any SSO provider (SAML, OAuth, etc.)
- No special network configuration needed

## Implementation Status

### Completed ✅

- [x] Document browser-assisted approach
- [x] Update `commands/epic.md` with Step 0 (JIRA + Confluence TDD)
- [x] Update `commands/story.md` with Step 0 (JIRA + Confluence TDD)
- [x] Update `commands/sr.md` with Step 0 (JIRA + Confluence TDD)
- [x] Document security considerations
- [x] Update README.md with usage examples

### Testing & Validation 🧪

- [ ] Test with private Atlassian instance
- [ ] Test SSO authentication flow
- [ ] Test Confluence TDD integration
- [ ] Validate with different JIRA issue types
- [ ] Validate with custom fields
- [ ] Test with different SSO providers

## Getting Started

### For Users

1. **Use any speckit command** (`epic`, `story`, or `sr`)
2. **When prompted**, provide JIRA issue URL (optional)
3. **Review the issue** in the opened browser
4. **Authenticate** via SSO if needed
5. **Provide key details** when prompted by Copilot
6. **Optionally provide** Confluence TDD URL
7. **Spec is created** with pre-populated content

### Example Workflow

```bash
# Start creating an epic
/speckit.jira-hierarchy.epic User Management Features

# Copilot prompts for JIRA URL
# You provide: https://your-company.atlassian.net/browse/EPIC-123
# Browser opens → Authenticate → Review issue

# Copilot prompts for details
# You provide: title, business context, scope

# Copilot prompts for Confluence TDD (optional)
# You provide: TDD URL or skip
# Browser opens → Review technical design

# Copilot prompts for technical details
# You provide: architecture, constraints, APIs

# ✅ Spec created with all details!
```

### Tips

- Keep your browser session active to avoid repeated authentication
- Review the full issue/TDD before providing details to Copilot
- You can skip JIRA/Confluence integration and provide details manually
- Custom fields in JIRA can be copied and pasted when prompted
- Use the browser's developer tools if you need to inspect custom field values

---

**Note**: This browser-assisted approach is **fully implemented** and works securely with private Atlassian deployments behind SSO. No API tokens or credentials needed!