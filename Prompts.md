# Prompt Engineering Log — TaskMatrix Capstone

> Live log of every AI architectural query used across the Capstone.
> Updated every sprint. Evaluated as a separate KPI.

---

## Sprint 13 — Blueprint Phase

### Prompt 1 — Project Selection
> Compare EduCore (LMS), VitalSync (EHR), and TaskMatrix (Agile PM) for a
> 4-week fullstack capstone. Evaluate: demo signal, MongoDB collection count
> (3–5 required), state complexity, interview value.

**Decision:** TaskMatrix — highest demo signal, 5 clean collections, RBAC + DnD + cron.

---

### Prompt 2 — ERD Design (5 collections)
> Design a 5-collection MongoDB schema for a Jira clone with RBAC, comments,
> and activity feed. Should Kanban columns be embedded in Project or a
> separate collection? Justify normalization vs embedding.

**Decision:** Columns embedded as `projects.columns[]` JSON (single-query board load).
Collections: Users, Projects, Tasks, Comments, ActivityLogs.

---

### Prompt 3 — State Architecture
> Zustand vs Redux for Kanban drag state + server data. How to split slices
> for optimistic DnD with rollback?

**Decision:** Zustand with 5 slices (auth, project, board, ui, activity).
Optimistic drag → PATCH → rollback on error.

---

### Prompt 4 — API Surface
> List REST endpoints needed for Tasks CRUD + drag reorder + activity logging +
> deadline cron. Include HTTP verbs, paths, auth requirements.

**Decision:** See root README "API Endpoints" table.

---

### Prompt 5 — Tech Stack Constraints
> Given FAQ #10 (Next.js mandatory for Frontend, optional for Fullstack),
> FAQ #15 (Tailwind + shadcn strongly recommended), and MongoDB mandate —
> confirm the leanest commercial-grade stack.

**Decision:** Next.js 15 + TS + Tailwind + shadcn/ui + Mongoose + Auth.js v5
+ Zustand + @dnd-kit + Zod + Recharts + Vercel.

---

### Prompt 6 — Repo & Deliverable Structure
> Best structure for a multi-sprint capstone repo where each sprint has its
> own README, while the root README acts as the master PRD.

**Decision:** Root = PRD + Prompts.md + docs/. Per-sprint folders
`sprint-13-blueprint/` … `sprint-17-deploy/`, each with own README + ADRs.

---

_(Sprint 14+ prompts appended as sprints execute.)_
