# Vendor Onboarding and Risk Review Portal

A full-stack TypeScript demo for vendor onboarding, review workflows, role-gated routing, query caching, validation and a seeded SQLite dataset.

## Quick start

```bash
npm install
# Terminal 1: API (SQLite file created locally)
npm run server
# Terminal 2: frontend
npm run dev
```
Open http://localhost:5173. Demo login allows reviewer/vendor role selection. API defaults to port 3001.

## Features
- React Router protected routes and demo role gating
- TanStack Query paging, cache invalidation, loading/error/retry UI
- React Hook Form + Zod validation, 3-step application flow
- Express REST API with SQLite and 500 seed rows
- Search, pagination, approve/reject review action

## Demo / measurement notes
Seeded records are generated on first server run. Performance numbers in the resume bullet are project-target claims and should be re-measured in DevTools on your machine before presenting as independently verified. API contract is implemented with a local Express service.
