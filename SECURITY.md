# Security policy

Red Flag Scanner is a local satire app. It does not authenticate users, does not store passwords, and does not call Instagram, TikTok, X, or an AI provider. Scans are written to a SQLite file on the machine running the API.

## Supported versions

There are no numbered releases yet. Security fixes land on the default branch, `master`.

| Branch | Supported |
| --- | --- |
| `master` | Yes |

## Reporting a vulnerability

Please report vulnerabilities privately:

https://github.com/Hum2a/Red-Flag-Scanner/security/advisories/new

Include what you did, the effect, and whether the issue is in the Express API (`server/`) or the Vite app (`src/`). Do not open a public issue for an unfixed vulnerability, and do not include exploit payloads beyond what is needed to understand the bug.

Humza Butt ([@Hum2a](https://github.com/Hum2a)) maintains this repository. You should get an acknowledgement within a few days. If the report is accepted, a fix will be committed to `master` and the advisory can be published after that.

## What helps, and what this app already accepts

Worth reporting:

- Path or file handling that reads or writes outside the intended SQLite file and upload buffer
- A crash or resource issue in image processing (`sharp`, multer) that a normal upload can trigger
- CORS or response behaviour that exposes another visitor's scans on a deployed instance
- Dependency vulnerabilities with a realistic path through this codebase

Expected behaviour, not a vulnerability:

- The roast text is invented. The same username returns the same flags unless "Scan again" passes a new seed.
- Uploaded images are processed in memory and are not stored. The database keeps the generated flag strings and an identifier, not the file.
- On a host with an ephemeral disk, SQLite data disappears on redeploy unless a persistent disk is configured. See [docs/deployment.md](docs/deployment.md).
- `/api/analyze`, `/api/instagram`, and `/api/compare` are limited to 30 requests per minute per client. `/api/history` and `/api/stats` are not rate limited; history is whoever shares the API process.
