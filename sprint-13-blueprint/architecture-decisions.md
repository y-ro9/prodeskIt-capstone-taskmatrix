# Sprint 13 — Architecture Decisions (ADR)

> Master PRD: [README.md](../README.md)

## ADR-001 — Project: TaskMatrix
Chosen over EduCore/VitalSync. Best demo signal (Kanban + RBAC + cron +
activity feed), 5-collection MongoDB fit, highest interview value.

## ADR-002 — Track: Fullstack
ERD deliverable heavier than State Tree; future sprints need real CRUD + deploy.

## ADR-003 — Theme: Dark default + Light toggle
Software-team target audience (Linear/Vercel vibe); toggle shows UX maturity.

## ADR-004 — DB: MongoDB Atlas + Mongoose
Brief mandates MongoDB collections; 5-collection schema.

## ADR-005 — Auth: Auth.js v5 (Credentials + JWT)
Self-contained, no external provider cost; RBAC via JWT claims.

## ADR-006 — State: Zustand (client) + Server Actions
Lightweight optimistic DnD; no Redux boilerplate.

## ADR-007 — Framework: Next.js 16 App Router
FAQ #10 allowed for Fullstack; single repo/deploy; RSC cuts client JS.

## ADR-008 — Styling: Tailwind 4 + shadcn/ui (Base UI · Nova preset)
FAQ #15 mandated; compact data-dense layouts.

## ADR-009 — DnD: @dnd-kit
Accessible Kanban drag; active maintenance.

## ADR-010 — Schema: 5 collections
Users · Projects · Tasks · Comments · ActivityLogs. Columns embedded in
`projects.columns[]` for single-query board load.
