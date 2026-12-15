# NEXUS — Command Center

<p align="center"><img src="assets/project-banner.svg" alt="NEXUS — Command Center project banner" width="100%"></p>

<p align="center"><strong>A focused workspace for projects, tasks and progress.</strong></p>

<p align="center">
  <a href="https://nexus-command-center-suraj-87ce.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-Visit-7c3aed?style=for-the-badge" alt="Live demo"></a>
  <a href="https://github.com/SurajKrChauhan/nexus-command-center"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github" alt="Source code"></a>
</p>

---

## Overview

NEXUS is a productivity dashboard for organizing projects, tasks and work insights. The current frontend is a **single-browser demo**: its workspace data is stored in the browser's local storage.

## Current implementation

- Create, edit, filter and track projects.
- Create, complete, filter and delete tasks.
- View progress and task analytics generated from locally stored records.
- Export workspace records as CSV.
- Use the responsive dashboard on desktop and mobile.
- Keep data in the current browser; it is not currently synced between devices or shared between users.

### Backend status

A Supabase database foundation is documented separately, including the `profiles`, `projects` and `tasks` tables and Row Level Security policies. **The current frontend is not connected to Supabase.** Supabase Auth, session handling and authenticated database queries are pending integration work. The dashboard currently uses a local browser identity and local-storage adapter; it does not provide real account authentication.

## Preview

The banner above is the project's branded cover. A real in-app screenshot or short demo GIF can be added here after capturing the current deployed interface; no mock screenshot is presented as a live product capture.

## Live demo

**[Open NEXUS — Command Center →](https://nexus-command-center-suraj-87ce.vercel.app/)**

## Getting started

### Requirements

- A modern web browser
- Git (optional, for cloning)

### Run locally

1. Clone this repository.
2. Open `index.html` in a modern browser.

No build step or environment variables are required for the current local-storage demo.

## Tech and implementation

- HTML, CSS and browser JavaScript
- Browser `localStorage` for workspace data
- Supabase database/RLS foundation documented in `supabase/README.md`; frontend integration is not yet implemented
- Deployment: [Live application](https://nexus-command-center-suraj-87ce.vercel.app/)

## Project structure

- `index.html` — current dashboard and local-storage data adapter
- `docs/PRODUCT_OVERVIEW.md` — product direction and delivery milestones
- `supabase/README.md` — backend foundation and integration status
- `assets/` — project branding assets

## Roadmap

- [x] Publish the project repository
- [x] Provide a live demo
- [x] Build the local project and task dashboard
- [x] Document current frontend and backend status
- [ ] Implement Supabase Auth and session restoration
- [ ] Replace local demo storage with authenticated Supabase queries
- [ ] Verify user isolation with two separate accounts
- [ ] Add verified application screenshots and a short walkthrough GIF
- [ ] Continue improving accessibility, reliability and mobile polish

## Security and privacy

The current dashboard stores workspace records in the browser's local storage. Anyone with access to the same browser profile may be able to access that local data. It is not a multi-user authenticated workspace. Do not commit API keys, access tokens, passwords or other secrets. Never expose a Supabase service-role key in browser code.

## Feedback

Found an issue or have an improvement idea? Open a [GitHub Issue](https://github.com/SurajKrChauhan/nexus-command-center/issues).

---

<p align="center">Built with curiosity by <strong>Suraj Kumar Chauhan</strong>.</p>
