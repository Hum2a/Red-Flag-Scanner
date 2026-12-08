# Changelog

All notable changes to Red Flag Scanner are recorded here. The app has no published version yet (`package.json` is `0.0.0`); sections follow the dates of the work on `master`.

## [Unreleased]

- Repository docs: MIT licence, community health files, issue and pull request templates, and guides under `docs/`.

## 2026-11-07

- Added a launch clip under `brag-output/`.

## 2026-03-30

- Documented a two-service Render deploy (Express API plus Vite static site), including `VITE_API_BASE_URL`, CORS via `FRONTEND_URL`, the SPA rewrite, and SQLite on an ephemeral disk.

## 2026-03-13

- Started the project as a React, Vite, TypeScript, and Tailwind frontend with an Express and SQLite API.
- Photo scans: JPEG, PNG, or WebP up to 5 MB, measured with `sharp` and matched to `server/src/data/red-flags.json`.
- Replaced the earlier Instagram login flow with username entry for Instagram, TikTok, and X. The same username returns the same flags; "Scan again" passes a new seed.
- Added compare mode, scan history, a public stats count, shareable `/r/:id` links, copy and image export, and a custom 404 page.
- Added a web app manifest, rate limiting (30 requests per minute) on analyze, profile, and compare routes, and a Vite dev proxy for `/api` and `/health`.
