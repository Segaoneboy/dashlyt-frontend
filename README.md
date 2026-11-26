# DashLyt — analytics dashboards for project teams

[![Live demo](https://img.shields.io/badge/demo-live-2ea44f)](https://dashlyt-frontend.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)](https://www.typescriptlang.org)

![DashLyt landing](docs/screenshot.webp)

A team tool for tracking projects, tasks and workload: managers see dashboards with charts, employees
see their own tasks and deadlines. Built as a two-person team project — **I led the work and built the
backend**, my teammate built the marketing page and parts of the UI.

**Live demo:** https://dashlyt-frontend.vercel.app

## My role

| Area | What I did |
|---|---|
| Team lead | Split the scope, reviewed pull requests, kept the API contract stable for the UI |
| Backend | Express + Drizzle ORM: auth with access/refresh tokens, role model (employee / project manager / team lead), tasks and project endpoints, analytics queries |
| Frontend | WorkSpace module: task board, per-role endpoint selection, TanStack Query caching |

## Features

- **Auth** — JWT access + refresh, httpOnly cookies, guarded routes.
- **Roles** — `employee`, `teamlead`, `hr`; the UI selects different endpoints and hides analytics
  for employees.
- **WorkSpace** — tasks per project with filtering, status changes and instant updates through
  TanStack Query.
- **Analytics** — project progress, workload and deadlines as Chart.js charts.
- **Profile** — user card with role, team and project assignment.

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Data | TanStack Query, Zustand |
| Charts | Chart.js + react-chartjs-2 |
| Backend | Express + Drizzle ORM (separate service) |

## Getting started

```bash
npm install
npm run dev      # http://localhost:3000
```

The app expects the DashLyt API at `/api/*` (same origin or a dev proxy). Without it, auth and
data screens will not load.

## Project structure

```
app/            routes: /, /auth, /dashboard, /workspace
components/     UI modules (WorkSpace, dashboards, forms)
store/          Zustand stores (session, selected project)
providers/      QueryClient and session providers
lib/            API client
```

## Roadmap

- [ ] Move the API into this repository or publish it as a package
- [ ] Virtualised task lists for large projects
- [ ] Burndown charts
- [ ] E2E coverage of the role-based flows

## License

MIT
