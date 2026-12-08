<div align="center">

# Red Flag Scanner

**Upload a photo. Type a username. Get roasted.**

A satirical web app that turns a picture or a social handle into a short list of "red flags". The jokes are local and made up. Nothing here calls an AI model or a social network.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-better--sqlite3-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

</div>

> This is satire. The flags are fabricated from image measurements or from the letters in a username. Do not treat a result as a judgement of a real person.

There is no hosted demo. Run it locally with the steps below, or deploy it yourself with [docs/deployment.md](docs/deployment.md).

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [API](#api)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

| Feature | What it does |
| --- | --- |
| Photo upload | Drag and drop or pick a JPEG, PNG, or WebP up to 5 MB. Flags come from aspect ratio, brightness, colour, saturation, and size. |
| Profile scan | Accepts an Instagram, TikTok, or X username, with or without `@`, or a profile URL from those sites. The same name returns the same flags. |
| Compare | Two usernames, two lists, one stored scan. |
| Scan again | Profile results only. Sends a new seed so the joke list is shuffled differently. |
| Share | Copy the roast, use the system share sheet, or export the result card as a PNG. Links look like `/r/:id`. |
| History and stats | Recent scans on the home page. A counter of every row in the local database. |
| Installable shell | `public/manifest.json` sets the name, theme colour, and standalone display. The icon list is empty, so install icons fall back to the SVG favicon. |
| Lost and found | Unknown paths render a custom 404. |

## Tech stack

| Layer | Choices |
| --- | --- |
| Frontend | React 19, React Router 7, Vite 8, TypeScript 5.9, Tailwind CSS 4 |
| Sharing UI | `html2canvas` for the PNG export, `canvas-confetti` when a scan finishes |
| Backend | Node.js, Express 4, TypeScript, `tsx` in development |
| Images | `sharp` for metadata and a small colour sample; `multer` keeps the upload in memory |
| Data | SQLite through `better-sqlite3`, one table, created on startup |
| Copy | A JSON list of flags in `server/src/data/red-flags.json` |

```mermaid
flowchart LR
    subgraph browser [Browser]
        UI[React + Vite]
    end
    subgraph api [API]
        EX[Express]
        SH[sharp]
        UN[Username hash]
        DB[(SQLite)]
    end
    UI -->|/api| EX
    EX --> SH
    EX --> UN
    EX --> DB
```

In development, Vite proxies `/api` and `/health` to `http://localhost:3001`. A production build calls `VITE_API_BASE_URL` instead.

## How it works

**Photos.** `sharp` reads dimensions and a 50×50 colour sample. The matcher in `server/src/services/redFlagMatcher.ts` keeps flags whose trigger matches that reading (or the fallback set) and returns a short random subset. Two uploads of the same file can differ.

**Usernames.** The handle is normalised (strip `@`, or pull the path from an `instagram.com`, `tiktok.com`, `twitter.com`, or `x.com` URL). A hash of the name picks four to eight lines from the full flag list. The same name and the same seed always match. "Scan again" mixes in `Date.now()` so the list changes. The platform tabs only change the input hint. The server does not contact that platform.

**Compare.** Each name is hashed on its own. Both lists are stored on one history row whose identifier looks like `@ada vs @grace`.

Every successful scan is inserted into `scanned_accounts`. The image bytes are not saved.

The March 2026 plan in [PROJECT_PLAN.md](PROJECT_PLAN.md) described vision-model analysis and Instagram login. That path was removed before the app settled. The running code is the rule-based flow above. The original plan and the original agent brief are kept so the history of the idea is still in the repo; current notes for agents are in [docs/agents.md](docs/agents.md).

## Getting started

### Prerequisites

- Node.js 20.19+ or 22.12+ (Vite 8's range). Node 22 LTS is a safe pick, including on Render if native modules need a pin.
- npm

### Install

```bash
git clone https://github.com/Hum2a/Red-Flag-Scanner.git
cd Red-Flag-Scanner
npm install
cd server && npm install
```

### Environment

The API reads `server/.env`. The Vite app reads a root `.env` only for `VITE_` variables.

```bash
cp server/.env.example server/.env
cp .env.example .env
```

Leave the root `VITE_API_BASE_URL` empty for local development. The dev server proxies API calls, so you do not need a second origin.

| Variable | Where | Default | Purpose |
| --- | --- | --- | --- |
| `PORT` | `server/.env` | `3001` | API port. On Render, leave this unset and let the platform set it. |
| `NODE_ENV` | `server/.env` | `development` | Passed through for the process. The code does not branch on it beyond that. |
| `DATABASE_PATH` | `server/.env` | `./data/scanner.db` under the server working directory | SQLite file. The parent directory is created if it is missing. `server/data/` is gitignored. |
| `FRONTEND_URL` | `server/.env` | `http://localhost:5173` | Exact browser origin allowed by CORS. No path, no trailing slash. |
| `VITE_API_BASE_URL` | root `.env` | empty | Production API origin, no trailing slash. Empty means same-origin requests, which is what the Vite proxy expects. |

The root `.env.example` also lists `PORT`, `NODE_ENV`, and `DATABASE_PATH` as a reminder. The Vite app does not read those. Put them in `server/.env`.

### Run

Two terminals, both from the repo root after the installs above:

```bash
npm run dev:server
```

```bash
npm run dev
```

Open http://localhost:5173. `GET http://localhost:3001/health` returns `{ "status": "ok" }` when the API is up.

To start both from one shell:

```bash
npm run dev:server & npm run dev
```

## Scripts

From the repo root:

| Command | What it does |
| --- | --- |
| `npm run dev` | Vite dev server with the `/api` and `/health` proxy |
| `npm run dev:server` | API via `tsx watch` inside `server/` |
| `npm run build` | Typecheck with `tsc -b`, then `vite build` into `dist/` |
| `npm run preview` | Serve the production frontend build |
| `npm run lint` | ESLint across the frontend project |

From `server/`:

| Command | What it does |
| --- | --- |
| `npm run dev` | `tsx watch src/index.ts` |
| `npm run build` | Compile TypeScript to `server/dist/` |
| `npm start` | `node dist/index.js` (what a host should run) |

## Project structure

```
Red-Flag-Scanner/
├── src/                         # React app
│   ├── components/              # Upload, profile, compare, results, history
│   ├── pages/                   # Home, /r/:id, 404
│   ├── lib/api.ts               # fetch wrappers
│   └── types/
├── server/
│   ├── src/routes/              # HTTP handlers
│   ├── src/services/            # Image metrics, flag matching, username hash
│   ├── src/data/red-flags.json  # Joke list
│   └── src/db/                  # SQLite schema and queries
├── public/                      # Favicon, icons, web app manifest
├── docs/                        # Architecture, local development, Render
├── .cursor/                     # Editor rules and the original agent brief
├── PROJECT_PLAN.md              # Original roadmap (not the shipped design)
└── brag-output/                 # Launch clip kept with the repo
```

## API

Responses use `{ data }` on success and `{ error: { message } }` on failure. Analyze, profile, and compare routes allow 30 requests per minute per client and answer with HTTP 429 when that is exceeded.

| Method | Path | Body | Result |
| --- | --- | --- | --- |
| `GET` | `/health` | — | `{ status, timestamp }` |
| `POST` | `/api/analyze/photo` | multipart field `image` | `{ id, identifier, redFlags, createdAt }` |
| `POST` | `/api/instagram/analyze` | `{ username, randomSeed? }` | Same shape. `identifier` is `@name`. |
| `POST` | `/api/compare` | `{ username1, username2 }` | Both identifiers and both flag lists |
| `GET` | `/api/history?limit=` | — | Recent rows without the flag text. `limit` defaults to 20 and caps at 100. |
| `GET` | `/api/history/:id` | — | One scan, including `redFlags`. `404` if the id is unknown. |
| `GET` | `/api/stats` | — | `{ totalScans }` |

The profile route still lives under `/api/instagram` from the earlier design. It accepts TikTok and X names as well.

Routes and data flow are written up in [docs/architecture.md](docs/architecture.md).

## Deployment

The practical host layout is two Render services: a Node web service with root directory `server`, and a static site that publishes `dist/`. Set `VITE_API_BASE_URL` when the frontend is built, and set `FRONTEND_URL` on the API to that site's origin.

SQLite on Render's default disk is wiped on redeploy. Mount a disk and point `DATABASE_PATH` at it if history should stick around.

Full steps, the SPA rewrite, and an example Blueprint are in [docs/deployment.md](docs/deployment.md). No `render.yaml` is committed, so connecting the repo does not create services by itself.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SUPPORT.md](SUPPORT.md). Security reports go through [SECURITY.md](SECURITY.md). History of the repo is in [CHANGELOG.md](CHANGELOG.md).

## Licence

[MIT](LICENSE). Copyright (c) 2026 Humza Butt.

The joke text in `server/src/data/red-flags.json` is part of this project and is covered by the same licence. Results are entertainment, not advice, and not a claim about any real account.

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a). Questions and bugs: [open an issue](https://github.com/Hum2a/Red-Flag-Scanner/issues/new/choose).
