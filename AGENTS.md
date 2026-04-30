# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Key Development Commands
- Setup: `pnpm i && pnpm run dx` (full dev environment setup with infra)
- Infra management: `pnpm run infra:dev:up`, `pnpm run infra:dev:down`, `pnpm run infra:dev:prune`
- Database: `pnpm run db:generate`, `pnpm run db:migrate`, `pnpm run db:seed`
- Build: `pnpm run build`
- Type check: `pnpm run typecheck`
- Lint: `pnpm run lint`
- Test: `pnpm run test`
- Dev servers: `pnpm run dev` (all), `pnpm run dev:web`, `pnpm run dev:worker`

## High-Level Architecture
- Monorepo structure managed with Turbo
- Core components: web (frontend), worker (background processing), shared (common utilities)
- Core features: LLM tracing, prompt management, evaluations, datasets, playground
- Dependencies: ClickHouse database, Docker for self-hosting, pnpm package manager