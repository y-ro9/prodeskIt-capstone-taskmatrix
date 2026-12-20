# TaskMatrix — Enterprise Agile Project Management

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb)
![Tailwind](https://img.shields.io/badge/Tailwind-4-38bdf8?logo=tailwindcss)
![Auth.js](https://img.shields.io/badge/Auth.js-v5-purple)
![License](https://img.shields.io/badge/License-MIT-yellow)

> **ProDesk Capstone · Sprint 13 Blueprint · Track: Fullstack**

## 1. Overview

**TaskMatrix** is a Jira/Asana-class agile project management platform for
software teams. It delivers Kanban execution, role-based access control,
deadline automation, and a real-time activity feed — built as a
commercial-grade application across five sprints (13 → 17).

**Problem:** teams need structured task tracking, role-aware collaboration,
and deadline visibility without Jira-grade cost/complexity.

**Users:** Engineering managers, team leads, developers, QA —
organized as `admin / manager / member`.

## 2. Track

**Fullstack** — Next.js 16 (App Router) + MongoDB Atlas.

## 3. Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Framework | Next.js 16 (App Router, RSC, Server Actions) | Single repo/deploy; less client JS |
| Language | TypeScript 5 | End-to-end type safety |
| Database | MongoDB Atlas + Mongoose 9 | Document model fits hierarchy; brief-mandated |
| Auth | Auth.js v5 (Credentials + JWT) | Self-contained; RBAC in JWT |
| Styling | Tailwind CSS 4 | Velocity + consistency |
| UI Kit | shadcn/ui (Base UI · Nova · Lucide) | Accessible, data-dense |
| Client State | Zustand 5 | Optimistic board state |
| Drag & Drop | @dnd-kit | Accessible Kanban drag |
| Validation | Zod 4 | Shared forms + API schema |
| Charts | Recharts | Dashboard analytics |
| Dates | date-fns | Deadline math |
| Deploy | Vercel + MongoDB Atlas | Zero-config CI/CD |
| Cron | Vercel Cron | Overdue scan |

## 4. Core Features (Prioritized)

### 🟥 P0 — MVP (Sprint 14)
- **Auth** — register, login, logout (Auth.js Credentials + JWT)
- **RBAC** — admin / manager / member enforced on API + UI
- **Projects CRUD** — create, list, update, archive
- **Membership** — admin adds/removes members
- **Kanban board** — Backlog · To Do · In Progress · Done
- **Drag-and-drop** — move tasks with optimistic updates
- **Tasks CRUD** — title, description, assignee, priority, due, labels, order

### 🟧 P1 — Full Feature (Sprint 15)
- **Comments** — threaded per task
- **Activity feed** — auto-logged on every mutation
- **Priority tags & filters** — low/med/high/urgent · filter + search
- **Role management UI** — admin promotes/demotes
- **Soft delete** — tasks archived, not hard-deleted
- **Project archive** — read-only after archive

### 🟨 P2 — Polish (Sprint 16)
- **Deadline cron** — Vercel Cron scans overdue, sets badges
- **Dashboard analytics** — Recharts (per status/assignee/priority)
- **Dark / Light toggle** — persisted, dark default
- **UX polish** — empty states, skeletons, toasts, mobile
- **Saved views** (optional)

### 🟩 P3 — Stretch (Sprint 17)
- **Payment gateway** (Stripe/Razorpay) — optional per FAQ #13
- **Realtime activity** via SSE/polling
- **AI task suggestion** (optional)

> Scope discipline (FAQ #14): MVP lean. Stretch never blocks P0/P1.

## 5. Data Model (ERD)

![ERD](./docs/erd.png)

**5 collections:** Users · Projects · Tasks · Comments · ActivityLogs.
Columns embedded as `projects.columns[]` JSON for single-query board loads.

## 6. State Tree (Zustand)

![State Tree](./docs/state-tree.png)

5 slices — auth · project · board · ui · activity.
Optimistic DnD → PATCH → rollback on error.

## 7. API Endpoints

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/api/auth/register` | Create account | Public |
| POST | `/api/auth/login` | Issue JWT | Public |
| POST | `/api/auth/logout` | Clear session | Auth |
| GET | `/api/projects` | List user projects | Auth |
| POST | `/api/projects` | Create project | Auth |
| GET | `/api/projects/:id` | Project + board + tasks | Member |
| PATCH | `/api/projects/:id` | Update / archive | Admin/Manager |
| POST | `/api/projects/:id/members` | Add / remove members | Admin |
| GET | `/api/tasks?projectId=` | List tasks (filter) | Member |
| POST | `/api/tasks` | Create task | Member |
| PATCH | `/api/tasks/:id` | Update (drag order/column) | Member |
| DELETE | `/api/tasks/:id` | Soft-delete | Admin/Manager |
| POST | `/api/tasks/:id/comments` | Add comment | Member |
| GET | `/api/activity?projectId=` | Activity feed | Member |
| GET | `/api/cron/overdue` | Overdue scan (Vercel Cron) | Cron secret |

## 8. UI/UX Wireframes (Figma)

🔗 **Public link (can view):**  
https://www.figma.com/proto/f0tfcbWIQLrpoblF2MbBfU/TaskMatrix-%E2%80%94-Sprint-13-Wireframes--Desktop---Mobile-?node-id=5-2&p=f&t=UK5oisgCmTyJS7j8-0&scaling=min-zoom&content-scaling=fixed&page-id=3%3A3

**5 screens × desktop (1440×900) + mobile (375×812):**

| # | Screen | Wireframe |
|---|---|---|
| 01 | Auth (login / register) | `docs/wireframes/01-auth*.png` |
| 02 | Dashboard (projects) | `docs/wireframes/02-dashboard*.png` |
| 03 | Kanban board | `docs/wireframes/03-kanban*.png)` |
| 04 | Task detail drawer | `docs/wireframes/04-task-detail*.png)` |
| 05 | Activity feed | `docs/wireframes/05-activity*.png)` |

Theme: dark default + light toggle.

## 9. Repository Structure
```
prodesk-capstone-taskmatrix/
├── README.md ← master PRD
├── Prompts.md ← AI query log
├── docs/
│ ├── erd.png ← ERD
│ ├── state-tree.png ← State tree
│ └── wireframes/ ← Figma PNG exports
├── sprint-13-blueprint/
│ ├── README.md
│ └── architecture-decisions.md
├── sprint-14-mvp/
├── sprint-15-full-crud/
├── sprint-16-ai-polish/
├── sprint-17-deploy/
└── src/ ← Next.js app
```

## 10. Sprint Roadmap

| Sprint | Phase | Focus | Status |
|---|---|---|---|
| 13 | Blueprint | PRD · Figma · ERD · State tree · Video | ✅ Success |
| 14 | MVP | Auth · RBAC · Projects · Kanban DnD · Tasks | 🔒 |
| 15 | Full CRUD | Comments · Activity · Filters · Roles · Soft delete | 🔒 |
| 16 | AI + UX Polish | Cron · Analytics · Theme · Polish | 🔒 |
| 17 | CI/CD & Go-Live | Vercel · GitHub Actions · QA | 🔒 |

## 11. Prompt Engineering Log

See [`Prompts.md`](./Prompts.md).

## 12. Getting Started

```bash
git clone https://github.com/y-ro9/prodeskIt-capstone-taskmatrix.git
cd prodesk-capstone-taskmatrix
npm install
npm run dev   # http://localhost:3000
```

## 13. License

MIT.

---

**Author:** YASH RAJ  

**Track:** Fullstack (Next.js 16 + MongoDB Atlas)  

**Program:** ProDesk IT — Capstone Residency
