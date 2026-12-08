# Architecture

Red Flag Scanner is two processes that share no code at runtime.

- The browser app in `src/` is a Vite and React single-page app with three routes.
- The API in `server/` is Express. It owns SQLite, image measurement, and the joke list.

## Browser routes

| Path | Page | Role |
| --- | --- | --- |
| `/` | `src/pages/HomePage.tsx` | Photo upload, profile scan, compare, history, stats |
| `/r/:id` | `src/pages/SharedResultPage.tsx` | Loads one saved scan and offers copy, share, and PNG export |
| anything else | `src/pages/NotFoundPage.tsx` | Custom 404 |

`src/lib/api.ts` is the only HTTP client. It prefixes `import.meta.env.VITE_API_BASE_URL` when that variable is set, and otherwise calls same-origin paths. Vite's dev server proxies `/api` and `/health` to port 3001 (`vite.config.ts`).

## Request path

```text
HomePage
  analyzePhoto(file)            POST /api/analyze/photo
  analyzeProfile(name, seed?)   POST /api/instagram/analyze
  compareProfiles(a, b)         POST /api/compare
  getHistory / getStats         GET  /api/history , GET /api/stats
SharedResultPage
  getHistoryItem(id)            GET  /api/history/:id
```

A finished scan fires `canvas-confetti`. Export uses `html2canvas` on the result card and never uploads that PNG.

## API process

`server/src/index.ts` loads `dotenv`, opens SQLite, then mounts:

| Mount | Limiter | Router |
| --- | --- | --- |
| `GET /health` | no | status and timestamp |
| `/api/analyze` | 30 / minute | photo upload |
| `/api/instagram` | 30 / minute | username scan |
| `/api/compare` | 30 / minute | two usernames |
| `/api/history` | no | list and fetch |
| `/api/stats` | no | row count |

CORS allows a single origin, `FRONTEND_URL` or `http://localhost:5173`. The server listens on `PORT` or `3001`.

Photo uploads accept `image/jpeg`, `image/png`, and `image/webp`, up to 5 MB, stored in memory by multer. `analyzeService` asks `sharp` for dimensions and a 50×50 raw sample (brightness, colour temperature, saturation), then `redFlagMatcher` selects lines from `server/src/data/red-flags.json`. Photo results are not stable across repeats: the matcher shuffles matches.

Username parsing strips a leading `@` or extracts the first path segment from an Instagram, TikTok, Twitter, or X URL. `usernameAnalyzer` hashes the name, optionally XOR-mixes `randomSeed`, and returns four to eight flags. The artificial delay (about 1.2–2 seconds, a bit longer for compare) is cosmetic.

## Database

`server/src/db/schema.ts` creates `scanned_accounts` if it is missing:

| Column | Contents |
| --- | --- |
| `id` | UUID, also the `/r/:id` segment |
| `identifier` | `photo-` plus a short id, `@name`, or `@a vs @b` |
| `red_flags` | JSON array of strings |
| `created_at` | SQLite `datetime('now')` |

History list queries omit the flag text. A single-item fetch parses the JSON. Compare mode stores both lists concatenated on that one row, and also returns them separately in the HTTP response. The shared page therefore shows the combined list for a compare link.

The default file is `data/scanner.db` relative to the API process working directory (`server/data/` when you run `npm run dev:server` from the repo root, because that script `cd`s into `server/`).

## What is deliberately absent

No sessions, no accounts, no Instagram OAuth, and no outbound calls to a model provider. `.cursor/AGENTS.md` and `PROJECT_PLAN.md` still describe that earlier design. Treat [docs/agents.md](agents.md) and this file as the description of the code that is checked in.
