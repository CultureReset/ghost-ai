# Ghost AI

> **Status: the Ghost AI marketing site and its backend, from before the
> current Ghost product. Not part of the box.** "Ghost AI" here is a private AI
> you call or text ($20 a month, about 10,000 tokens, waitlist), which is a
> different offering from the Ghost box the rest of these repos build.

In plain terms: a static landing page with a waitlist form, plus a large Express
backend that answers Twilio calls and texts with an AI (voice through the OpenAI
Realtime API), stores the waitlist in Supabase, and also carries the CyberCheck
and Gulf Coast Radar APIs. The backend is not tidy: see "Read this before
using it" below.

![The Ghost AI landing page](docs/images/site.png)

*`index.html` served as static files. The capture starts at the hero section, so
the fixed header and the AI logo strip above it (four external image URLs) are
not in it.*



<!-- branches:start -->
## Branches

*Read from GitHub on 2026-09-29. 4 branches.*

- **Default branch on GitHub:** `main`. It does **not** yet have this README or the audit fixes; those are on `claude/repo-code-analysis-y4n1k7`, which contains every commit of `main` and more, so it can be fast-forwarded without losing anything.
- **`claude/repo-code-analysis-y4n1k7`** is where the README audit, the screenshots and the fixes were made.
- **1 other branch holds commits that `claude/repo-code-analysis-y4n1k7` does not have.** The newest is `claude/linux-build-cleanup-dfpu0e` (last commit 2026-09-15, 1 commit not in the work branch). Check it before assuming the work branch is the whole story.

| Branch | Last commit | Not in the work branch | Last commit message |
| --- | --- | --- | --- |
| `claude/repo-code-analysis-y4n1k7` (work branch) | 2026-09-29 | - | this README and the audit fixes |
| `claude/linux-build-cleanup-dfpu0e` | 2026-09-15 | 1 | docs: README, a committed .env, and confirmation check-mate-api- forked  |
| `main` (default) | 2026-02-08 | 0 | Fix silence issue - set streamSid before OpenAI connection |
| `master` | 2026-01-24 | 0 | Make AI conversational like ChatGPT/Perplexity platforms |

<!-- branches:end -->

## What is in it

| Path | What it holds |
| --- | --- |
| `index.html` | The Ghost AI landing page: price ($20 a month, about 10,000 tokens), a choice of AI (ChatGPT, Grok, Gemini, Perplexity) and a waitlist form that posts to `https://ghost-ai-production.up.railway.app/api/waitlist/form`. No hero video. |
| `ghost-os-frontend/` | The same folder as a deployable site: `index.html` (identical to the root one), `setup.html` (a token-link page that calls `/api/setup/validate/<token>` and `/api/setup/save/<token>`; those routes are not in `backend-api/`), `simple-ai-call.html` (an older text-to-join variant of the page), `index-backup.html` (the older Ghost OS page with the hero video and feature images), `vercel.json`, `.vercelignore` and `EMAIL-SETUP.md` (describes SendGrid waitlist email from a `server.js` that is not in this repo; `backend-api/src/routes/waitlist.js` sends no email) |
| `hero-video.mp4`, `ghost-os-feature.png`, `how-ghost-os-works.png`, `favicon.svg` | Copies of the media next to the root `index.html`; only `ghost-os-frontend/index-backup.html` refers to the video and the feature image |
| `backend-api/` | A shared Express backend (package name `shared-backend-api`) for Ghost OS, CyberCheck and Gulf Coast Radar: `src/`, `migrations/`, `database/` (`schema.sql`, `platform-connections.sql`, `seeds/example-data.json`), Twilio and Google Sheets scripts, `railway.json`, `vercel.json` |

`ghost-os-platform` holds a related single-file server (waitlist, admin,
integrations, phone and text assistant) and the older Ghost OS page, which is
byte-identical to `ghost-os-frontend/index-backup.html` here. That server imports
files that are not in that repo, so it does not start as committed.

## What the backend does

- **Ghost AI voice and SMS** (`src/routes/ghost-ai.js`, `src/services/realtime-voice.service.js`,
  `src/services/sms-ai.service.js`): a Twilio call webhook at `/api/ghost-ai/voice`
  connects a Media Stream to a WebSocket at `/api/ghost-ai/media-stream`, which
  bridges to the OpenAI Realtime API. There are also Twilio speech-gather fallbacks answered by GPT-4o-mini
  (`/voice-response`, `/voice-process`, `/voice-check`), a call status hook, and
  an SMS webhook at `/api/ghost-ai/sms` (waitlist keywords, otherwise an AI answer).
- **Waitlist** (`src/routes/waitlist.js`): `POST /api/waitlist/form` writes to the
  `ghost_os_waitlist` table.
- **CyberCheck API** (`src/routes/cybercheck/*`, mounted under `/api/cybercheck/`):
  auth, businesses, profiles, menu, contacts, leads, tasks, appointments,
  reviews (with receipt OCR through Google Cloud Vision), loyalty, SMS campaigns
  and automations, phone (Twilio recording, Whisper and GPT), voice notes,
  billing (Stripe), social media (Facebook and Instagram), integration tools,
  a dashboard whose numbers are hard-coded sample values, and an AI route (a customer
  chat and an owner coach). Voice notes and receipts are processed through Bull
  queues, which need Redis.
- **Gulf Coast Radar API** (`src/routes/gcr/*`, mounted at `/api/gcr`,
  `/api/gcr/featured`, `/api/gcr/public`): business listings read from a Google
  Sheet (with a Supabase fallback), featured sections, photo upload, public
  profile, vCard and QR code.
- **Admin and user platform routes** (`/api/admin`, `/api/admin/dashboard`,
  `/api/admin/integrations`, `/api/user/platforms`).
- **Voice CRM by phone** (`src/routes/cybercheck/voice-crm.js`): Twilio webhooks under
  `/api/voice/crm/*`, only registered when `TWILIO_ACCOUNT_SID` starts with `AC`.

Two entry points exist: `src/index.js` (everything above; what `npm start` runs)
and `src/index-ghost-ai-only.js` (waitlist and Ghost AI routes only; what
`railway.json` starts). The Ghost OS demo-queue routes (`src/routes/ghost-os/demo.js`)
are written but commented out in `src/index.js`.

## Run it

Static site: serve the folder (`python3 -m http.server`).

Backend:

```bash
cd backend-api
npm install
npm start          # node src/index.js
npm run dev        # nodemon
npm test           # node --test
```

`npm test` is not a test suite: there are no test files. The only test-named file
is `test-gcr-sync.js`, a manual script that reads the Google Sheet.

See `backend-api/GHOST-AI-SETUP.md` for its settings.

## Read this before using it

- `backend-api/README.md` is out of date. It says to copy `.env.example`
  (there is none) and describes a `routes/shared/` folder (not present).
- **Not safe to deploy.** The backend has known security problems (committed build output and logs, and routes without proper login checks). Do not run it as is or reuse its history.
- The SMS route imports a waitlist handler from an absolute path on one laptop
  (`/Users/owner/CLEAN-PLATFORM-BUILD/...`), and `sms-ai.service.js` uses an
  `aiProvider` variable it never defines, so the text-message AI path does not
  work as written.
- Prices disagree: the site says $20 a month; the disabled demo route speaks
  $49, $50 and $99; `stripe.service.js` lists plans at $0, $29, $99 and $299.

## Code reference

Checked against the code on the default branch on 2026-11-28. These are the things the code uses that the sections above do not mention.

### Environment variables read by the code

| Variable | Read in |
|---|---|
| `ADMIN_PHONE_NUMBER` | `backend-api/src/routes/cybercheck/voice-crm.js:27` |
| `API_BASE_URL` | `backend-api/src/routes/ghost-os/demo.js:171` |
| `API_URL` | `backend-api/src/routes/user/platforms.js:260` |
| `ENABLE_GCR_SYNC` | `backend-api/test-gcr-sync.js:18` |
| `FACEBOOK_APP_ID` | `backend-api/src/routes/user/platforms.js:314` |
| `FACEBOOK_APP_SECRET` | `backend-api/src/routes/cybercheck/social-media.js:11` |
| `FB_API_VERSION` | `backend-api/src/routes/cybercheck/social-media.js:46` |
| `FRONTEND_URL` | `backend-api/src/services/email.service.js:81` |
| `GCR_SHEET_NAME` | `backend-api/test-gcr-sync.js:16` |
| `GCR_SPREADSHEET_ID` | `backend-api/test-gcr-sync.js:15` |
| `GHOST_OS_WAITLIST_NUMBER` | `backend-api/fix-twilio-webhook.js:11` |
| `GOOGLE_CLIENT_ID` | `backend-api/src/routes/user/platforms.js:258` |
| `GOOGLE_CLIENT_SECRET` | `backend-api/src/routes/user/platforms.js:259` |
| `GOOGLE_CLOUD_CREDENTIALS_JSON` | `backend-api/src/services/ocr.service.js:11` |
| `GOOGLE_REDIRECT_URI` | `backend-api/src/routes/user/platforms.js:283` |
| `GOOGLE_SERVICE_ACCOUNT_KEY_FILE` | `backend-api/test-gcr-sync.js:17` |
| `OPENAI_REALTIME_API_KEY` | `backend-api/src/services/realtime-voice.service.js:242` |
| `OPENAI_REALTIME_URL` | `backend-api/src/services/realtime-voice.service.js:237` |
| `PERPLEXITY_API_KEY` | `backend-api/src/services/sms-ai.service.js:22` |
| `REDIS_HOST` | `backend-api/src/workers/receiptWorker.js:10` |
| `REDIS_PASSWORD` | `backend-api/src/config/redis.js:8` |
| `REDIS_PORT` | `backend-api/src/workers/receiptWorker.js:11` |
| `REDIS_TLS` | `backend-api/src/workers/receiptWorker.js:13` |
| `SENDGRID_FROM_EMAIL` | `backend-api/src/services/email.service.js:10` |
| `SENDGRID_FROM_NAME` | `backend-api/src/services/email.service.js:11` |
| `SHEET_NAME` | `backend-api/gcr-google-sheets-sync.js:54` |
| `SOCIAL_MEDIA_REDIRECT_URI` | `backend-api/src/routes/cybercheck/social-media.js:13` |
| `SPREADSHEET_ID` | `backend-api/inspect-google-sheets.js:33` |
| `STRIPE_PRICE_BASIC` | `backend-api/src/services/stripe.service.js:27` |

### HTTP routes

Routes defined in code that the sections above do not mention:

| Method | Path | Defined in |
|---|---|---|
| ALL | `/status` | `backend-api/src/routes/ghost-ai.js:440` |
| GET | `/available` | `backend-api/src/routes/cybercheck/tools.js:7` |
| GET | `/connected/:userId` | `backend-api/src/routes/cybercheck/tools.js:90` |
| POST | `/connect` | `backend-api/src/routes/cybercheck/tools.js:116` |
| DELETE | `/disconnect/:userId/:toolId` | `backend-api/src/routes/cybercheck/tools.js:153` |
| PATCH | `/:automationId/toggle` | `backend-api/src/routes/cybercheck/automations.js:108` |
| GET | `/templates/all` | `backend-api/src/routes/cybercheck/automations.js:170` |
| GET | `/leads` | `backend-api/src/routes/admin/dashboard.js:80` |
| GET | `/activity` | `backend-api/src/routes/admin/dashboard.js:123` |
| PATCH | `/leads/:id` | `backend-api/src/routes/admin/dashboard.js:161` |
| POST | `/webhook` | `backend-api/src/routes/cybercheck/phone.js:20` |
| POST | `/recording-complete` | `backend-api/src/routes/cybercheck/phone.js:61` |
| POST | `/recording-status` | `backend-api/src/routes/cybercheck/phone.js:104` |
| POST | `/forward-complete` | `backend-api/src/routes/cybercheck/phone.js:124` |
| GET | `/calls` | `backend-api/src/routes/cybercheck/phone.js:145` |
| GET | `/calls/:call_sid` | `backend-api/src/routes/cybercheck/phone.js:194` |
| POST | `/customer-query` | `backend-api/src/routes/cybercheck/ai.js:14` |
| POST | `/customer-feedback` | `backend-api/src/routes/cybercheck/ai.js:90` |
| POST | `/owner-query` | `backend-api/src/routes/cybercheck/ai.js:122` |
| GET | `/config` | `backend-api/src/routes/cybercheck/ai.js:203` |
| GET | `/interactions` | `backend-api/src/routes/cybercheck/ai.js:304` |
| GET | `/fuel` | `backend-api/src/routes/cybercheck/ai.js:347` |
| GET | `/plans` | `backend-api/src/routes/cybercheck/billing.js:26` |
| POST | `/checkout` | `backend-api/src/routes/cybercheck/billing.js:74` |
| POST | `/portal` | `backend-api/src/routes/cybercheck/billing.js:119` |
| GET | `/usage` | `backend-api/src/routes/cybercheck/billing.js:149` |
| GET | `/usage/history` | `backend-api/src/routes/cybercheck/billing.js:198` |
| GET | `/invoices` | `backend-api/src/routes/cybercheck/billing.js:282` |
| GET | `/sections` | `backend-api/src/routes/gcr/gcr-featured.js:14` |
| GET | `/sections/:sectionKey/businesses` | `backend-api/src/routes/gcr/gcr-featured.js:45` |
| GET | `/admin/available-businesses` | `backend-api/src/routes/gcr/gcr-featured.js:103` |
| POST | `/admin/sections/:sectionKey/add` | `backend-api/src/routes/gcr/gcr-featured.js:137` |
| DELETE | `/admin/businesses/:id` | `backend-api/src/routes/gcr/gcr-featured.js:239` |
| PUT | `/admin/businesses/:id/order` | `backend-api/src/routes/gcr/gcr-featured.js:267` |
| PUT | `/admin/businesses/:id/move` | `backend-api/src/routes/gcr/gcr-featured.js:303` |
| GET | `/connections` | `backend-api/src/routes/user/platforms.js:15` |
| GET | `/oauth/:platform/start` | `backend-api/src/routes/user/platforms.js:46` |
| GET | `/oauth/:platform/callback` | `backend-api/src/routes/user/platforms.js:100` |
| DELETE | `/connections/:id` | `backend-api/src/routes/user/platforms.js:167` |
| POST | `/connections/:id/refresh` | `backend-api/src/routes/user/platforms.js:198` |
