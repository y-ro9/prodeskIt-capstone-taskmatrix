# Prompt Engineering Log — TaskMatrix Capstone

> Live log of every AI architectural query across the Capstone.

## Sprint 13 — Blueprint

### Prompt 1 — Project Selection
> Compare EduCore (LMS), VitalSync (EHR), TaskMatrix (Agile PM) for a
> 4-week fullstack capstone. Evaluate: demo signal, MongoDB collection
> count (3–5 required), state complexity, interview value.

**Decision:** TaskMatrix — highest demo signal, 5 clean collections,
RBAC + DnD + cron all covered.

### Prompt 2 — ERD Design
> Design a 5-collection MongoDB schema for a Jira clone with RBAC,
> comments, activity feed. Should Kanban columns be embedded in Project
> or a separate collection? Justify normalization vs embedding.

**Decision:** Columns embedded as `projects.columns[]` JSON (single-query
board load). Collections: Users, Projects, Tasks, Comments, ActivityLogs.

### Prompt 3 — State Architecture
> Zustand vs Redux for Kanban drag state + server data. Split slices for
> optimistic DnD with rollback?

**Decision:** Zustand · 5 slices (auth, project, board, ui, activity).
Optimistic drag → PATCH → rollback on error.

### Prompt 4 — API Surface
> List REST endpoints for Tasks CRUD + drag reorder + activity logging +
> deadline cron. HTTP verbs, paths, auth.

**Decision:** 15 endpoints (see root README API table).

### Prompt 5 — Tech Stack
> Given FAQ #10 (Next.js), FAQ #15 (Tailwind + shadcn), MongoDB mandate —
> leanest commercial-grade stack for Fullstack track.

**Decision:** Next.js 16 + TS + Tailwind 4 + shadcn/ui (Base UI Nova) +
Mongoose + Auth.js v5 + Zustand + @dnd-kit + Zod + Recharts + Vercel.

### Prompt 6 — Repo Structure
> Best structure for a multi-sprint capstone repo with root PRD +
> per-sprint folders.

**Decision:** Root = PRD + Prompts.md + docs/. Per-sprint folders
`sprint-13-blueprint/` … `sprint-17-deploy/`.

_(Sprint 14+ appended as sprints execute.)_
