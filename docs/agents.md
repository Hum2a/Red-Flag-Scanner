# Notes for coding agents

This file is the current brief for anyone (or any agent) changing Red Flag Scanner. The March 2026 brief is still in [`.cursor/AGENTS.md`](../.cursor/AGENTS.md), and the original roadmap is still in [`PROJECT_PLAN.md`](../PROJECT_PLAN.md). Both describe a vision-model and Instagram-login design that was removed. Do not reintroduce that design unless a maintainer asks for it.

## What the app is

A satirical scanner:

- Photos are measured locally with `sharp` and matched to `server/src/data/red-flags.json`.
- Usernames are hashed locally. Instagram, TikTok, and X are labels in the form, not APIs.
- Results are stored in SQLite (`scanned_accounts`) as text. Image bytes are not stored.
- The browser talks to Express through `src/lib/api.ts`.

Read [architecture.md](architecture.md) before adding a route or a table.

## While editing

- Frontend path alias: `@/` means `src/`.
- New UI goes in `src/components/` or `src/pages/`. Wire pages in `src/App.tsx`.
- New HTTP handlers go in `server/src/routes/` and are mounted from `server/src/index.ts`.
- Keep the response shape `{ data }` or `{ error: { message } }`.
- Secrets stay in `.env` files that are gitignored. Update `.env.example` with empty or local defaults only.
- Run `npm run lint` after frontend changes.

## Rules files

`.cursor/rules/` still applies for style (TypeScript, React, Tailwind, Express shape). Where a rule mentions GPT-4, Claude, sessions, or the Instagram Graph API, this document and the code win.
