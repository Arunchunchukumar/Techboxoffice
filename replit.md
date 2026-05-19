# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## TechBoxOffice — Gen Z Streaming Platform

A full-stack Netflix-style streaming platform for tech documentary content, featuring a dark navy/electric blue futuristic Gen Z design aesthetic.

### Architecture

- **Frontend**: React + Vite at `artifacts/techboxoffice` → served at `/`
- **Backend**: Express 5 API at `artifacts/api-server` → served at `/api`
- **Database**: PostgreSQL + Drizzle ORM (`lib/db`)
- **API Contract**: OpenAPI spec at `lib/api-spec/openapi.yaml`, codegen via Orval
- **Auth**: JWT tokens via `SESSION_SECRET`, stored in localStorage as `auth_token`
- **File Uploads**: Multer, stored at `/home/runner/workspace/uploads/`, served at `/api/uploads/`

### Pages

| Route | Component | Description |
|---|---|---|
| `/` | `home.tsx` | Hero + featured content + category rows |
| `/browse` | `browse.tsx` | All content with search + filter by type |
| `/trailers` | `trailers.tsx` | Trailer gallery grid |
| `/series/:id` | `series-detail.tsx` | Series hero + seasons accordion |
| `/series/:id/season/:seasonId` | `season-detail.tsx` | Season episode list |
| `/episode/:id` | `episode-detail.tsx` | Video player + episode info |
| `/movies/:id` | `movie-detail.tsx` | Movie hero + video player |
| `/subscriptions` | `subscriptions.tsx` | Free / Pro / Studio plan cards |
| `/login` | `login.tsx` | JWT auth login form |
| `/admin` | `admin.tsx` | Admin dashboard (content CRUD) |

### Admin Credentials

- **Email**: admin@techboxoffice.com
- **Password**: admin123
- **Role**: admin (redirects to `/admin` on login)

### Database Schema

Tables: `users`, `content`, `seasons`, `episodes`
- Content types: `series`, `movie`
- Content status: `released`, `coming_soon`, `in_production`

### Seeded Content

- Startup House (series, Founder Stories)
- Sam: Building the Future (series, AI)
- Airbed (movie, Startup Comedy)
- Beta Town (series, Animated Series)
- The Pivot (movie, Future Tech)
- Protocol (series, Cybersecurity)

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
- **Frontend**: React 19, Vite, Tailwind CSS v4, Framer Motion, Wouter, shadcn/ui

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
