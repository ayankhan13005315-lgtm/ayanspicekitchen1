# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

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

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Ayan Spice Kitchen (`artifacts/ayan-spice-kitchen`)
- **Type**: React + Vite (presentation-first, no backend)
- **Preview Path**: `/`
- **Description**: Restaurant website for Ayan Spice Kitchen, a Pakistani & Fusion casual dining restaurant in DHA Phase 5, Karachi.
- **Features**: Hero section with food photography, About/Story, Menu (Biryani, Karahi, Malai Boti, Zinger Burger), Services (dine-in, takeaway, delivery, outdoor, Wi-Fi), Location & Contact
- **Tech**: Tailwind CSS with spice-inspired palette (saffron, turmeric, cardamom), DM Sans + Fraunces fonts, Framer Motion scroll animations, Lucide icons
- **AI-generated images**: Hero spread, individual menu item photos stored in `attached_assets/`
