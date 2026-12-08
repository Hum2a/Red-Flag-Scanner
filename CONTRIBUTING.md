# Contributing

Thanks for looking at Red Flag Scanner. The app is a small satire project: photos are scored with local image metrics, and usernames are mapped to a curated list of jokes. Pull requests that keep that spirit are welcome.

## Ground rules

- Be kind. [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies to issues, pull requests, and any other project space.
- Do not add real social-network logins, scraped profiles, or calls to a vision model. The product is entertainment and does not fetch other people's accounts.
- Do not commit secrets, `.env` files, or database files under `server/data/`.
- Keep changes focused. A bug fix and a redesign should be separate pull requests.

## Setup

Prerequisites and commands are in the [README](README.md#getting-started) and in [docs/development.md](docs/development.md). Short version:

```bash
git clone https://github.com/Hum2a/Red-Flag-Scanner.git
cd Red-Flag-Scanner
npm install
cd server && npm install && cd ..
cp server/.env.example server/.env
npm run dev:server
```

In a second terminal, from the repo root:

```bash
npm run dev
```

Open http://localhost:5173.

## Making a change

1. Branch from `master`.
2. Match the existing TypeScript style. Frontend imports from `src/` use the `@/` alias.
3. Run `npm run lint` from the repo root before you open a pull request.
4. If you change an endpoint, an environment variable, or the local run steps, update the README and the relevant file under `docs/`.

There is no automated test suite yet. Describe how you checked the change in the pull request (photo scan, profile scan, compare, or a shared `/r/:id` link).

## Issues and pull requests

- Bugs: use the bug report template and include steps, the Node version, and whether you were running locally.
- Ideas: use the feature request template.
- Security problems: see [SECURITY.md](SECURITY.md). Do not file those as public issues.

Humza Butt ([@Hum2a](https://github.com/Hum2a)) reviews changes on this repository.
