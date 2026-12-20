# Sprint 13 — Architecture Decisions (ADR)

> Master PRD lives at root [README.md](../README.md).

## ADR-001 — Project Choice
- **Decision:** TaskMatrix (Agile PM) over EduCore / VitalSync.
- **Why:** Best demo signal (Kanban + RBAC + cron + activity feed);
  fits 5-collection MongoDB schema cleanly; highest interview value.

## ADR-002 — Track
- **Decision:** Fullstack (Next.js 15 App Router).
- **Why:** ERD deliverable heavier weight than State Tree; future sprints
  need real CRUD + deploy pipeline.

## ADR-003 — Theme
- **Decision:** Dark default + Light toggle.
- **Why:** Target users = software teams (Linear / Vercel / Notion vibe);
  toggle shows UX maturity in demo.

## ADR-004 — Database
- **Decision:** MongoDB Atlas + Mongoose.
- **Why:** Brief explicitly mentions MongoDB collections; 5-collection schema.

## ADR-005 — Auth
- **Decision:** Auth.js v5 (Credentials provider, JWT sessions).
- **Why:** Self-contained, no external provider cost; RBAC via JWT claims.

## ADR-006 — State
- **Decision:** Zustand (client board state) + Server Actions / Route Handlers.
- **Why:** Lightweight, optimistic DnD updates; no Redux boilerplate.

## ADR-007 — Framework
- **Decision:** Next.js 15 (App Router) — allowed per FAQ #10 for Fullstack.
- **Why:** Single repo, single deploy (Vercel); Server Components reduce client JS.

## ADR-008 — Styling
- **Decision:** Tailwind CSS + shadcn/ui + lucide-react (FAQ #15).
- **Why:** Fast velocity + modern UX baseline.
