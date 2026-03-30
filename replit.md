# Workspace

## Overview

pnpm workspace monorepo using TypeScript. A mobile-first personal productivity app with Habits, Quests, and Profile/Categories tabs.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS + framer-motion

## Application

A mobile-first personal productivity app with:
- **Habits tab**: Daily habits with auto-reset at midnight, streak tracking, XP rewards
- **Quests tab**: One-time tasks with 5 difficulty levels and XP rewards
- **Profile tab**: User profile + skill categories that accumulate XP

## XP System
- Habits: easy=10 XP, medium=25 XP, hard=50 XP
- Quests: level 1=15 XP, 2=30 XP, 3=60 XP, 4=100 XP, 5=200 XP
- XP accrues to the linked category

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server
│   └── productivity-app/   # React + Vite mobile-first frontend
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
│       └── src/schema/
│           ├── categories.ts
│           ├── habits.ts
│           ├── quests.ts
│           └── profile.ts
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server. Routes in `src/routes/`:
- `health.ts` - GET /api/healthz
- `categories.ts` - CRUD for categories + XP tracking
- `habits.ts` - CRUD for habits, daily completion, streak tracking
- `quests.ts` - CRUD for quests, completion + XP award
- `profile.ts` - GET/PATCH user profile

### `artifacts/productivity-app` (`@workspace/productivity-app`)

React + Vite frontend. Mobile-first, max 430px width. Uses React Query hooks from @workspace/api-client-react.

Pages: `/` (Habits), `/quests` (Quests), `/profile` (Profile)

### `lib/db` (`@workspace/db`)

Database layer using Drizzle ORM with PostgreSQL. Tables: categories, habits, quests, profile.

- `pnpm --filter @workspace/db run push` — sync schema to database
