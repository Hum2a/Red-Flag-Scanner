# Development

Day-to-day notes for working on Red Flag Scanner. User-facing setup is in the [README](../README.md#getting-started).

## Install and run

Use Node.js 20.19+ or 22.12+. From a fresh clone:

```bash
npm install
cd server && npm install && cd ..
cp server/.env.example server/.env
cp .env.example .env
```

Leave `VITE_API_BASE_URL` blank in the root `.env`. Start the API and the UI in two terminals:

```bash
npm run dev:server
npm run dev
```

The UI is http://localhost:5173. The API is http://localhost:3001. Check `GET /health` if the UI reports a network error.

`server/data/` is created on first scan and is listed in `.gitignore`. Delete `server/data/scanner.db` to reset history and the stats counter.

## Checks

```bash
npm run lint
npm run build
cd server && npm run build
```

`npm run lint` covers the frontend ESLint config. The server project typechecks with `tsc` via `npm run build` inside `server/`. There is no test runner in either `package.json`.

## Where to edit

| Change | Start here |
| --- | --- |
| Layout, copy, motion | `src/components/`, `src/index.css` |
| A new screen | `src/pages/` and a `<Route>` in `src/App.tsx` |
| An API call | `src/lib/api.ts`, then the matching file in `server/src/routes/` |
| A new joke or trigger | `server/src/data/red-flags.json` |
| Photo scoring | `server/src/services/imageAnalyzer.ts`, `redFlagMatcher.ts` |
| Username scoring | `server/src/services/usernameAnalyzer.ts` |
| Saved scans | `server/src/db/schema.ts`, `queries.ts` |

Frontend imports use the `@/` alias, which points at `src/`.

## Conventions already in the tree

- Route handlers stay thin and return `{ data }` or `{ error: { message } }`.
- Do not log upload buffers or add a new secret to an example env file.
- Photo and username limits (type, 5 MB, username pattern) are enforced on the server. The photo widget repeats the type and size checks so the UI can fail before the request.

## Editor rules

Cursor rules live in `.cursor/rules/`. Some of those files still mention an AI service and Instagram OAuth. The implementation notes that match the repository today are [agents.md](agents.md) and [architecture.md](architecture.md).

## Production build locally

```bash
npm run build
npm run preview
```

`vite preview` serves `dist/` and does not proxy `/api`. Set `VITE_API_BASE_URL` to the API origin and rebuild if you want the preview build to reach a running API. CORS on the API must allow the preview origin through `FRONTEND_URL`.
