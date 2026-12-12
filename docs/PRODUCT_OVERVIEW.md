# NEXUS Product Overview

## Vision

NEXUS is a focused command center that makes work status understandable at a glance. The experience should feel polished and calm while keeping common actions easy to find.

## Core experience

### Overview
A concise summary of workspace activity, project health, task completion, and recent updates. Metrics should be calculated from real workspace data once the frontend is connected to the backend.

### Projects
A user can create and maintain projects, describe the outcome, track a status, and set a progress value or due date.

### Tasks
Tasks belong to a project and to the authenticated user. Each task can carry a title, description, priority, completion state, and due date.

### Analytics
Visual summaries should be derived from persisted data, not hard-coded demo values.

### Account and workspace
Authentication must establish a user session before private workspace data is loaded. Signing out must clear access to protected screens and data.

## UX principles

1. **Clarity first:** hierarchy, labels, and status should be immediately understandable.
2. **Responsive by default:** navigation and controls must work comfortably on mobile and desktop.
3. **Useful feedback:** loading, empty, success, and error states should be explicit.
4. **Accessible interaction:** keyboard focus, readable contrast, and sufficiently large touch targets.
5. **Honest metrics:** distinguish sample/demo content from live user data.

## Security principles

- Use Supabase Auth for identity and sessions.
- Keep Row Level Security enabled on user-owned tables.
- Scope every read and write to the authenticated user.
- Never expose a service-role key in browser code.
- Treat client-side route checks as UX only; database RLS is the security boundary.

## Delivery milestones

### Milestone 1 — Foundation
- Supabase project created.
- Profiles, projects, and tasks tables created.
- RLS enabled with user-scoped policies.
- Product and repository documentation established.

### Milestone 2 — Application integration
- Add the existing dashboard source to this repository.
- Configure the Supabase client using public project URL and anon/publishable key.
- Implement sign-up, sign-in, session restoration, and sign-out.
- Replace demo project/task data with authenticated database queries.

### Milestone 3 — Quality
- Add validation and useful error states.
- Verify that two different accounts cannot read or modify each other's data.
- Test mobile navigation and core flows.
- Add automated checks and release notes.
