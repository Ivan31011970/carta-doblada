# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Artifacts

- **carta-drag** (`artifacts/carta-drag`, served at `/`) — Single-page React + Vite app. Black full-screen background with a centered draggable card image (`public/carta.png`). Touch/pointer drag with these gestures:
  - Release the card with more than 50% of its area off-screen → it slides outward and fades to opacity 0.
  - Release within bounds → smoothly springs back to the center.
  - Triple-tap anywhere on the screen → the card instantly reappears at the center.
- **api-server** (`artifacts/api-server`, served at `/api`) — Shared Express API server.
- **mockup-sandbox** (`artifacts/mockup-sandbox`, served at `/__mockup`) — Canvas mockup sandbox.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (carta-drag)
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/carta-drag run dev` — run the carta-drag SPA locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
