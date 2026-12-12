# NEXUS — Command Center

A premium, SaaS-style workspace dashboard focused on projects, tasks, analytics, and team operations.

> **Project status:** Foundation and product documentation. The current dashboard HTML source has now been added under `src/index.html`. The live Vercel dashboard remains deployed separately. Supabase workspace tables and row-level security have been created in the connected project.

## Product direction

NEXUS is being shaped as a clean command center for managing day-to-day work:

- **Overview** — at-a-glance workspace metrics and activity.
- **Projects** — organize work and track delivery progress.
- **Tasks** — manage priorities, due dates, and completion.
- **Analytics** — understand progress through clear visualizations.
- **Workspace** — a foundation for secure, user-specific data.

## Technology

- **Frontend / hosting:** Vercel
- **Database / authentication:** Supabase
- **Version control:** GitHub

The Vercel project is intentionally maintained independently from this repository. No automatic GitHub-to-Vercel deployment connection is intended at this stage.

## Repository layout

```text
.
├── docs/
│   └── PRODUCT_OVERVIEW.md
├── supabase/
│   └── README.md
├── .gitignore
└── README.md
```

## Backend foundation

The Supabase project currently contains these tables:

- `profiles` — user profile data linked to Supabase Auth.
- `projects` — projects owned by an authenticated user.
- `tasks` — tasks associated with a user's projects.

Row Level Security (RLS) is enabled so authenticated users can access only their own records. See [the backend notes](supabase/README.md).

## Current roadmap

- [x] Create the NEXUS GitHub repository.
- [x] Establish the Supabase workspace schema and RLS foundation.
- [x] Document product scope and architecture.
- [x] Add the current dashboard HTML source.
- [ ] Connect the frontend to Supabase Auth and user sessions.
- [ ] Persist projects and tasks through the Supabase client.
- [ ] Add automated checks and deployment documentation.

## Local development

Frontend setup instructions will be added with the application source. Do not put Supabase service-role keys or other secrets in client-side code or commit them to Git.

## Project links

- Live dashboard: https://nexus-command-center-suraj-87ce.vercel.app/
- GitHub: https://github.com/SurajKrChauhan/nexus-command-center
