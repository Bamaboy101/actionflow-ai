# ActionFlow AI

ActionFlow AI finds a date and requirement sentences in a pasted notice or simple PDF using fixed text patterns, asks a person to review and approve the action, then exports a calendar or checklist file.

[![CI](https://github.com/Bamaboy101/actionflow-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Bamaboy101/actionflow-ai/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg"><img src="docs/diagrams/architecture-light.svg" alt="Architecture: GitHub Pages serves the web app, which calls a Cloudflare Worker. A request guard answers 413 or 429 or passes the request to the API routes, which use a PDF text reader, a pattern extractor and Cloudflare D1 storage."></picture>

## Contents

1. [What it does](#what-it-does)
2. [Quick start](#quick-start)
3. [How it works](#how-it-works)
4. [Security and data isolation](#security-and-data-isolation)
5. [Limitations and honest scope](#limitations-and-honest-scope)
6. [Test evidence](#test-evidence)
7. [Project layout](#project-layout)
8. [Status and next steps](#status-and-next-steps)
9. [License](#license)

## What it does

Dates and obligations buried in emails and notices get missed. ActionFlow pulls them out with fixed rules, so no AI model is called despite the project name.

**Live application:** https://bamaboy101.github.io/actionflow-ai/ (open it in any browser; no login, no installation, no local server). The text you submit is saved by the backend, so **do not upload private or sensitive documents**.

| Area | Behaviour today |
|---|---|
| Input | Free text paste and PDF upload (simple text PDFs only). Sample cards are shown, but clicking one currently blanks the page |
| Extraction | At most one action per submission, plus party names and requirement sentences in the API response |
| Ambiguity | A date with no recognised time zone is flagged for you to confirm |
| Consent | Extraction is refused until the processing consent box is ticked |
| Approval | Review, then approve. Export is refused for actions that were never approved |
| Export | ICS calendar file or Markdown checklist |

| Service | Address |
|---|---|
| Frontend | https://bamaboy101.github.io/actionflow-ai/ |
| Backend API (base address, no page at the root) | `https://actionflow-api.marketmesh-api.workers.dev` |
| API health | https://actionflow-api.marketmesh-api.workers.dev/api/health |

Technologies: React (CDN) and Tailwind standalone frontend, Cloudflare Worker (Hono), Cloudflare D1, PDF text reading inside the Worker.

## Quick start

These commands were run in a fresh clone and succeeded:

```bash
git clone https://github.com/Bamaboy101/actionflow-ai.git
cd actionflow-ai/apps/api
npm ci
npm test            # 6 unit tests passed
npm run build       # typecheck
```

Serve the frontend from the repository root with any static server (the page returned HTTP 200):

```bash
python3 -m http.server 5173 --bind 127.0.0.1 --directory apps/web
```

The page has the deployed API address written into it (`API_BASE` in `apps/web/index.html`), so a locally served page still talks to the live backend. The API accepts browser calls only from the published site and ports 5173 or 4173 locally.

### Local API (not verified)

```bash
# from apps/api
npx wrangler d1 execute actionflow-db --local --file=./schema.sql
npx wrangler dev    # API on http://localhost:8787
```

Both commands failed on the macOS 12 machine used for this check because the local Cloudflare runtime would not start there. Create the tables before the first request.

### Browser acceptance tests

`npm ci` and `npx playwright test --list` were run and list 2 tests. Installing Chromium and running the tests are **not verified** here, because the tests write records to the live deployment.

```bash
cd e2e
npm ci
npx playwright install chromium
APP_NAME=actionflow-ai WORKER_BASE=https://actionflow-api.marketmesh-api.workers.dev npx playwright test
```

Tests run against the deployed public URL and write screenshots to `e2e/screenshots/`. Keep both variables set, since the test files have other defaults.

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/sequence-dark.svg"><img src="docs/diagrams/sequence-light.svg" alt="Sequence of extract, review, approve and export between the reviewer, web app, Worker API and D1, including the 400 responses for missing consent, unreviewed actions and unapproved actions."></picture>

<details>
<summary>Web app</summary>

A single file, `apps/web/index.html`, using React and Tailwind from public CDNs. There is **no build step**, so the committed file is exactly what is served. It keeps the session id in `localStorage` and sends it as `x-demo-session`. The extract button stays disabled until there is input and consent.
</details>

<details>
<summary>Request guard</summary>

`apps/api/src/guard.ts` runs before every route. It sets the session id and CORS headers, adds the `session_id` database column if missing, rejects oversized requests with `413` and applies a per session rate limit with `429`.
</details>

<details>
<summary>API routes</summary>

`apps/api/src/index.ts`, built on Hono.

| Route | Purpose | Guard |
|---|---|---|
| `GET /api/health` | Status check | None |
| `GET /api/samples` | Three sample notices | None |
| `POST /api/extract` | Extract and save | `400` without text or file, or without consent |
| `POST /api/validate` | Apply edits and mark reviewed | `404` if the action is not yours or not in that request |
| `POST /api/approve` | Approve reviewed actions | `400` if none qualify |
| `POST /api/export` | Return ICS or Markdown | `400` if none are approved |
| `GET /api/actions/:request_id` | List your actions for a request | Filtered by session |

Database errors are logged and the request carries on, so a response can list actions that were not saved.
</details>

<details>
<summary>PDF text reader</summary>

`extractTextFromPdf` collects printable characters from the PDF streams. It does not decompress streams, so compressed PDFs, which are common, will not give useful text. There is no OCR.
</details>

<details>
<summary>Pattern extractor</summary>

`extractDeterministic` uses regular expressions for a date (weekday with month and day, a word followed by a number, or a numeric date), a time, a time zone abbreviation, names after "with", and sentences containing words such as please, need, must, bring, attach or provide. It can mistake other "word number" phrases for dates.
</details>

<details>
<summary>Storage</summary>

Cloudflare D1, with the schema in `apps/api/schema.sql`. The `inputs` table holds the submitted text (including text read from a PDF), and `actions` holds each action and its status. The API has no delete route.
</details>

<details>
<summary>Deployment and automation</summary>

Three independent GitHub Actions workflows:

| Workflow | Purpose |
|---|---|
| `pages.yml` | Publishes `apps/web/index.html` to GitHub Pages and verifies the *published* HTML references the Worker |
| `ci.yml` | API typecheck (`tsc --noEmit`) and unit tests (`vitest`) with committed lockfiles |
| `e2e.yml` | Headless Chromium against the **live public URL**; uploads desktop and mobile screenshots, Playwright report, network and console diagnostics |

Frontend deployment is deliberately separate from backend tests, so a failing test does not take the public site down. None of them deploys the Worker.
</details>

## Security and data isolation

* **Anonymous sessions.** The Worker issues an opaque UUID session id; the browser stores it in `localStorage` and sends it as `x-demo-session`. Every record is stamped with that id and every read is filtered by it, so one browser does not see another browser's records. The browser acceptance test checks this with two independent browser contexts. Anyone who has your session id can read your records.
* **Rate limiting.** 120 requests per minute per session; exceeding it returns `429` with `Retry-After`. The counter lives in Worker memory and a caller can start a new session, so treat it as a light brake.
* **Request size ceiling.** Requests declaring a body above 512 KiB are rejected with `413`.
* **CORS allowlist.** Only the published GitHub Pages origin (and local development origins) receive `Access-Control-Allow-Origin`; other origins receive none. This limits browsers only, not other clients.
* **Input validation.** Extract, approve and export return `400` with a JSON error when required input is missing; validate returns `404` when the action is not found.
* **No secrets in the frontend.** The published HTML contains no API keys, tokens or credentials.

## Limitations and honest scope

* Scanned or image only PDFs are **not** supported. No OCR is implemented or claimed.
* Extraction is deterministic pattern matching, not an LLM. Check every result yourself; ambiguity detection covers only a missing time zone.
* Nothing is sent anywhere by the app: no mailbox access, no calendar provider writes, no outbound messages.
* **Do not upload private or sensitive documents.** The submitted text is stored in Cloudflare D1. The notes in [docs/privacy.md](docs/privacy.md) say raw text is not kept, which does not match the current code.
* The due date is never filled in automatically. Without a value in **Due UTC**, the calendar entry has no start time. The value is treated as UTC and the time zone field does not convert it.
* The calendar file has not been tested in a calendar application, and its timestamp formatting may be rejected by strict ones.
* **Known gap:** editing an action after approval keeps its approved flag, so the edited version can be exported without a second approval.
* The **Revert** button does not return an action to pending.

## Test evidence

| Check | Result |
|---|---|
| API typecheck and unit tests (`ci.yml`) | Passing on the latest commit to `main` when checked; 6 unit tests also passed in a fresh clone |
| GitHub Pages deployment (`pages.yml`) | Latest run passing; publishes `apps/web/index.html` and verifies the *published* HTML references the Worker |
| Browser acceptance (`e2e.yml`) | Latest scheduled runs passing; headless Chromium, desktop (1440×900) and mobile (Pixel 7), against the live public URL |
| Screenshots | The test captures 12 PNGs (desktop and mobile), uploaded as Actions artifacts |
| Session isolation | Checked by the browser test with two independent browser contexts |

The browser test does not click the sample cards, which is why it passes despite that fault.

An earlier browser acceptance run: https://github.com/Bamaboy101/actionflow-ai/actions/runs/43515491844

All runs, Playwright HTML reports, screenshots and network and console diagnostics:
https://github.com/Bamaboy101/actionflow-ai/actions

## Project layout

```text
apps/api/        Cloudflare Worker: routes, guard, schema, unit tests
apps/web/        Single page frontend (index.html)
e2e/             Playwright tests against the live site
fixtures/        Sample notices
n8n/             Inactive n8n workflow export
docs/            Privacy notes and diagrams
screenshots/     Desktop and mobile images
wrangler.toml    Worker and D1 configuration
```

## Status and next steps

A working public demo, not a production service.

Some files are left over from an earlier design and do not work as they stand:

* `docker-compose.yml` and `apps/api/Dockerfile` expect a web Dockerfile and a compiled `dist` folder that the repository does not produce.
* `.env.example` lists settings the Worker does not read.
* `n8n/document-processing.json` calls port 4002, which the Worker setup does not use, and contains an email step. Review it before importing.
* `pdfjs-dist` and `zod` are listed as dependencies but the source does not import them.

Suggested next steps:

1. Fix the blank page when a sample card is clicked and cover it in the browser test.
2. Require a new approval after any edit, and make Revert work.
3. Read compressed PDFs with a real PDF library.
4. Produce a standards compliant calendar file with a start time.
5. Add a way to delete stored text and align the privacy notes with the code.

## License

[MIT](LICENSE)
