# Supabase Backend Foundation

This repository contains a Supabase database foundation for a future authenticated NEXUS workspace. **The current dashboard frontend does not connect to Supabase yet**; it uses browser `localStorage` and a local browser identity.

## Existing database foundation

The connected Supabase project is documented as having the following public tables:

| Table | Purpose |
| --- | --- |
| `profiles` | Profile information for an authenticated user; the profile ID references `auth.users`. |
| `projects` | User-owned projects, including name, description, status, progress, and due date. |
| `tasks` | User-owned tasks linked to a project, including priority, completion state, and due date. |

All three tables have Row Level Security enabled. Policies restrict profile, project, and task access to the authenticated owner. Task access also checks ownership of the related project.

## Integration status

- [x] Supabase tables documented: `profiles`, `projects`, and `tasks`.
- [x] RLS enabled on `profiles`.
- [x] RLS enabled on `projects`.
- [x] RLS enabled on `tasks`.
- [x] Authenticated-role grants and owner-scoped policies configured.
- [ ] Frontend Supabase client configured.
- [ ] Frontend Supabase Auth flow implemented.
- [ ] Session restoration and sign-out implemented.
- [ ] Frontend queries verified against two separate user accounts.
- [ ] Local demo storage replaced with authenticated database queries.

## Client configuration for future integration

The browser application should use only the Supabase project URL and the public anon/publishable key. Store local values in an ignored environment file and configure production values in Vercel Environment Variables.

Never use or commit the Supabase service-role key in a browser application.

## Important

This file documents the backend foundation and security intent. It is not a replacement for the actual database migration history. Keep future schema changes in versioned SQL migrations and verify them against the connected Supabase project before applying them.
