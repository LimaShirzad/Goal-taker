# Goal Tracker Dashboard

Modern goal & habit tracker with RTL/LTR support, dark/light mode, streak & XP system.

## Tech Stack

- React 18 + Vite
- React Router v7
- Material UI v6
- LocalStorage persistence

## Features

- ✅ CRUD goals (create, edit, delete, pause/resume, complete/restore)
- ✅ 3 goal types: Daily / Count‑based / Time‑based (minutes)
- ✅ Auto‑complete when target reached
- ✅ Dashboard: overall %, completed count, streak, XP, active goals, recent completed
- ✅ All Goals page: tabs (All/Active/Completed/Paused), search & sort
- ✅ Goal Details: progress history log + add entry
- ✅ Categories page: per‑category totals & completion rate
- ✅ Settings: Language (English/Arabic) + Theme (Light/Dark)
- ✅ RTL/LTR layout switch on language change
- ✅ Responsive: desktop + mobile
- ✅ 404 page

## Streak & XP Rules

- **Streak** – +1 for each consecutive day with at least one progress log. Resets if a day is missed.
- **XP** – +20 per progress log. Level = floor(XP / 100) + 1.

## Routes

| Path | Page |
|------|------|
| `/` or `/dashboard` | Dashboard |
| `/goals` | All goals |
| `/goals/new` | Create goal |
| `/goals/edit/:id` | Edit goal |
| `/goals/:id` | Goal details |
| `/categories` | Categories stats |
| `/settings` | Settings |
| `*` | 404 |

## Run Locally

```bash
npm install
npm run dev

Open http://localhost:5173

