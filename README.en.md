# A Chatbot for Finding Public-Domain Masterpieces You Don't Have to Worry About Copyright For (AITOOLLEARN-7-1)

A web chatbot (FastAPI) that, when asked in Korean about "masterpieces I can use commercially," finds grounding evidence in the **CC0 (public domain) artwork databases** of the MET and the Art Institute of Chicago, answers accordingly, and shows the original images and source links as cards.

**Service URL: https://art-chatbot-eight.vercel.app**

> **Project wiki**: An LLM-written wiki summarizing the features, structure, and design rationale in plain language is at [`wiki/index.md`](wiki/index.md).
> When the code changes, the wiki is updated according to the rules in [`wiki/AGENTS.md`](wiki/AGENTS.md), and checked with `python3 scripts/wiki_lint.py`.


[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/KANGSIK-SEO/AITOOLLEARN-7-1/badge)](https://scorecard.dev/viewer/?uri=github.com/KANGSIK-SEO/AITOOLLEARN-7-1)
[![CodeQL](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/actions/workflows/codeql.yml/badge.svg)](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/actions/workflows/codeql.yml)
[![Mozilla Observatory](https://img.shields.io/badge/Mozilla%20Observatory-Check-blue)](https://developer.mozilla.org/en-US/observatory/analyze?host=art-chatbot-eight.vercel.app)
— Security score / certification readiness: [`docs/security-certification.md`](docs/security-certification.md), vulnerability reports: [`SECURITY.md`](SECURITY.md)

## 1. Project Overview
- **Problem**: Creators of presentations, blogs, merchandise, and thumbnails have to individually check licenses when looking for "masterpieces they don't have to worry about copyright for."
  A general-purpose chatbot cannot guarantee a license or an original-image link.
- **Target users**: Designers, content creators, students, art beginners
- **Core scenario**: Log in → "a vertical poster to hang on a cafe wall" → artwork cards (thumbnail, artist, year, CC0, landscape/portrait orientation, original/source links) + Korean description
  → keep paging through more artworks matching the same conditions with **"show more," with no AI call** → ☆ favorite · ⬇ download · copy an attribution text
- **Data**: [MET Open Access](https://metmuseum.github.io/), [Art Institute of Chicago API](https://api.artic.edu/docs/) (both CC0, no API key required)

### Rights Data + Judgment Rules + A Record of Rights Evidence
What this service sells is not "a guarantee that you can use it," but **doing the work of checking whether you can use it for you, and keeping the evidence along with a date.** **The design document is [`docs/rights-policy.md`](docs/rights-policy.md)** — to change the rules, start by editing this document.
- **Rights data**: For each artwork — institution, the institution's own artwork ID, per-artwork evidence fields, license, and the date rights were checked (`collected_at`, updated upon re-collection)
- **Judgment rules** (`app/rights.py`): Allowed institutions (MET, AIC, CMA) + R1–R6. If even one check fails, the work is excluded from search, and if the check date is more than 365 days old, it's marked "needs re-verification."
  Pending institutions (NGA, Smithsonian, Rijksmuseum, e-Museum) are registered but cannot be turned on even via environment variables.
- **Record of rights evidence** (`POST /api/records` → `/records/{record number}`): Saves a snapshot at the time of issuance, archives the institution's artwork page and the API response on the Internet Archive and includes that link. A signature value indicates whether the record has been tampered with. A single page suitable for printing/PDF.
- **Pilot**: With `ALLOWED_SOURCES=met`, only MET CC0 artworks appear — we first ask 5 people, "would you feel safe using this if you had this record?"
- **Use-case-based recommendation**: When asked something like "a vertical poster to hang on a cafe wall," the AI extracts the use case, aspect ratio (landscape/portrait/square), and mood, and reflects them in the filters and description.
  Since there are no per-artwork resolution figures yet, resolution is not filtered on, and users are guided to check it via the original link.

## 2. System Architecture

**At a glance** (required reading for the whole team — go deep on the file you own, and this much is enough for the rest)
- `app/main.py` — **Traffic control.** Every URL route (login/chat/my logs) comes together here. Handles request validation, logging, and error responses.
- `app/auth.py` — **The gatekeeper.** Verifies password hashes (scrypt) and the login cookie (HMAC-signed). Whether the invite code (premium) applies is also carried in this cookie. No session is stored on the server.
- `app/chat.py` — **The conductor.** Directs the pipeline "question → extract search conditions → search → generate answer" in order.
- `app/art.py` — **The search engine.** Finds artworks in `data/art.db` using SQLite FTS5. A pure DB search with no AI call. The top 2 (`GUARANTEED_TOP`) are fixed by relevance, and the rest are shuffled randomly from the candidate pool so the same question doesn't always return the exact same artworks.
- `app/llm.py` — **The AI communication window.** If `ANTHROPIC_API_KEY` is set, it uses Claude first (`app/claude_llm.py`, default `claude-fable-5-1` — everything has used Fable since 2026-10-11), and on failure falls through to OpenAI `gpt-6-astra` → Upstage `solar-pro4` in order. This is also where streaming (`stream_completion`), which receives the answer piece by piece, is chosen. Timeouts and errors are returned in a unified form.
- `app/db.py` — **Storage.** Stores users, conversation logs, and guardian incidents (production: Neon PostgreSQL; if `DATABASE_URL` is absent, falls back to Turso → local SQLite).
- `app/config.py` — **The rulebook.** Fixes settings such as the model used (gpt-6-astra / fallback solar-pro4), invite codes, and plan limits.
- `app/guardian.py` — **The guardian.** Immediately records and responds to incidents and security events (lockouts, AI backoff, blocking malicious input), and once a day runs a batch analysis with gpt-6-astra and even opens GitHub issues.
- `app/static/*` — **The screen.** Everything the browser shows: all HTML/JS/CSS (no framework). Gallery-tone design, Korean/English switching, light/dark theme, a left-hand conversation-history sidebar. Structure described in [`wiki/frontend.md`](wiki/frontend.md).

```
Browser ─ /static (HTML/JS) ─┐
                              ├─ FastAPI (app/main.py, Vercel Function)
  POST /api/chat ─────────────┘    ├─ Auth: scrypt hash + HMAC-signed cookie (app/auth.py, includes is_premium)
                                   ├─ chat.extract_intent → gpt-6-astra (search-condition JSON)
                                   ├─ art.search → data/art.db (read-only SQLite + FTS5)
                                   ├─ chat.compose_answer → gpt-6-astra (grounded Korean answer)
                                   ├─ guardian: immediate recording/response on failure (lockout/backoff/block)
                                   └─ db.execute → Neon PostgreSQL: users, chats, incidents
```
| Component | Role |
|---|---|
| `app/main.py` | Routing, input validation, logging, error responses |
| `app/chat.py` | Pipeline: question → search intent → DB search → answer generation |
| `app/llm.py` | OpenAI gpt-6-astra call (server-only, with timeout setting) + solar-pro4 emergency fallback |
| `app/config.py` | Settings such as the model used (gpt-6-astra), key names, invite-code/plan limits |
| `app/guardian.py` | **Guardian** — immediate response to incidents/security events + once-daily batch AI analysis (`/api/guardian/daily-digest`) |
| `app/db.py` | User/log/incident DB (automatically selects Neon PostgreSQL → Turso → local SQLite, in that order) |
| `scripts/collect_*.py` | Collectors that gather data from public APIs into `data/art.db` |

Context retention: the answer prompt includes the most recent `CONTEXT_TURNS` (5) Q/A pairs for the same user.

### 2.1 On-Device Recommendations (Datalog, No Server or AI Calls)
The "🧠 On-Device Recommendation" panel inside the chat window picks artworks entirely **inside the browser**, without going through the server or gpt-6-astra at all.
- `scripts/export_artworks_json.py` exports `data/art.db` (CC0 only, `is_public_domain = 1`) to `app/static/artworks.json`. It only needs to be re-run when `data/art.db` changes.
- `app/static/ondevice.js` fetches this JSON only once, caches it in memory, and combines the style/subject/year conditions the user picks into **Datalog-style rules** to filter the array right there (e.g., `candidate(W) :- style(W, "Impressionism"), subject(W, "landscape").`). When there are multiple subject keywords, following actual Datalog semantics — "if several rules share the same head, it's a union" — the rules are split across multiple lines and evaluated as an OR. Since the query needs no recursion, naive bottom-up evaluation is sufficient.
- **"Understanding without AI"**: if you type a free-form sentence (e.g., "a landscape with a spring feel"), style/subject/year are extracted purely by **Korean/English keyword dictionary matching**, with no LLM, and automatically fed into the rules above — a version that replaces the natural-language understanding gpt-6-astra does with a much simpler rule-based approach. Of course, it can't understand words that aren't in the dictionary (an intentional limitation, and the key difference from AI).
- Card rendering reuses the exact same `buildResultGroup()`/`makeCard()` as the chat — so the result screen is 100% visually identical.
- The same design philosophy as Oxford Semantic Technologies (RDFox) putting a Datalog inference engine on-device on Galaxy devices: reasoning happens right on the device instead of being sent to the cloud.

## 3. API Specification
Errors are always `{"error": {"code": "...", "message": "..."}}`.
Authentication: the web uses the `session` cookie (HttpOnly) issued at login; other-origin clients such as a TV app send the `token` from the response via an `Authorization: Bearer <token>` header. If both are present, the cookie takes priority. The token's validity period is 7 days.

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/signup` | `{email, password(8–128 chars), private_code?}` → 201, `{user, token}` + session cookie (if `private_code` matches `PREMIUM_CODE`, signs up as premium) |
| POST | `/api/auth/login` | `{email, password}` → 200, `{user, token}` + session cookie |
| POST | `/api/auth/logout` | Deletes the cookie → `{"ok": true}` |
| GET | `/api/me` | **Login required.** The current user |
| POST | `/api/chat` | **Login required.** Question → answer (Korean + English) + artwork cards + remaining free-use count |
| POST | `/api/chat/stream` | **Login required.** Sends the same work line by line (NDJSON): `meta` (artwork cards, search conditions, as soon as the search finishes) → `delta` (fragments of the answer text) → `done` (save result) or `error`. The web screen uses this, and falls back to `/api/chat` if it fails |
| GET | `/api/me/chats?limit=20&offset=0` | **Login required.** My conversation logs (most recent first, `limit` 1–100) |
| POST | `/api/favorites` | **Login required.** Save a favorite artwork `{artwork_id}` (details: `docs/track-c.md`) |
| DELETE | `/api/favorites/{artwork_id}` | **Login required.** Remove a favorite |
| GET | `/api/me/favorites?limit=20&offset=0` | Look up my favorite artwork cards |
| GET | `/api/health` | Process liveness check (always 200) |
| GET | `/healthz` | Dependency status check: runs an actual query against the user DB and art DB → 200 if everything is fine, 503 if anything fails (`{"status": "ok|degraded", "checks": {...}}`) |
| GET | `/api/artworks?q=a,b&artist=&year_from=&year_to=&offset=0&limit=24` | **Show more** — DB-only paged lookup by relevance, with no AI (`{artworks, has_more}`, 600 requests/hour per IP) |
| POST | `/api/records` | Issue a rights-evidence record `{artwork_id}` → `{number, url, archived}` (409 `RECORD_NOT_ALLOWED` if the judgment rules aren't passed, 60 requests/hour per IP) |
| GET | `/records/{number}` | A saved rights-evidence record (HTML, for printing/saving as PDF) |
| POST | `/api/records/{number}/archive` | Retry archiving to the Internet Archive |
| GET | `/api/img/aic/{image_id}?w=1686&download=1` | AIC image proxy (saves as a file if `download=1`) |
| GET | `/api/guardian/daily-digest` | Daily guardian check (requires `CRON_SECRET`, for Vercel Cron only) |
| POST | `/api/explain` | An explanation agent for peer review. `{question, secret}` → `{"answer": "..."}` (always 401 if `EXPLAIN_AGENT_SECRET` isn't set) |
| GET | `/explain/{token}` | The explanation-agent screen (404 if the token is wrong or inactive) |

The examples below are exactly the shape of responses actually received from requests to the local server (the `token` is shortened, and the AI answer text and `latency_ms` are example values).

`POST /api/auth/signup` · `POST /api/auth/login`
```json
// Request
{"email": "a@b.com", "password": "password123"}
// Response 201 (signup) / 200 (login) — Set-Cookie: session=...
{"user": {"id": 1, "email": "a@b.com", "is_premium": false}, "token": "eyJ1aWQiOiAx..."}
```

`GET /api/me`
```json
{"user": {"id": 1, "email": "a@b.com", "created_at": "2026-10-06T13:50:08+00:00", "is_premium": false}}
```

`POST /api/chat`
```json
// Request
{"message": "Find me 3 landscape paintings with a spring feel"}
// Response 200 (only 1 artwork shown here)
{"chat_id": 1, "saved": true, "request_id": "d20def8c",
 "reply": "[1] Spring in Brittany — ...\n\nEnglish: [1] Spring in Brittany — ...",
 "artworks": [{"id": 4613, "source": "met", "title": "Spring in Brittany", "artist": "Paul Sébillot",
               "date_display": "1874", "medium": "Oil on wood",
               "image_url": "https://images.metmuseum.org/CRDImages/ep/original/DP-17429-001.jpg",
               "thumbnail_url": "https://images.metmuseum.org/CRDImages/ep/web-large/DP-17429-001.jpg",
               "source_url": "https://metmuseum.org/art/collection/search/437647", "license": "CC0",
               "credit_line": "Gift of Paul-Yves Sébillot, 1949", "is_highlight": 0}],
 "remaining_free": 99, "show_limit_warning": false}
// saved: whether the conversation log was saved successfully (if DB save fails, the answer is still returned as 200 → chat_id null, saved false)
// remaining_free: the number of lifetime free questions remaining, including this one. For invite-code (premium) users there is no cap, so this is always null.
// show_limit_warning: true only when the remaining free questions are at or below FREE_LIMIT_WARNING_THRESHOLD (default 10).
// For AIC artworks, image_url/thumbnail_url are rewritten to the server proxy address (/api/img/aic/<id>?w=1686|400).
// Error example
{"error": {"code": "AI_TIMEOUT", "message": "The response is delayed. Please try again in a moment."}}
```

`GET /api/me/chats?limit=1`
```json
{"chats": [{"id": 1, "question": "Find me 3 landscape paintings with a spring feel", "answer": "[1] Spring in Brittany — ...",
            "status": "ok", "error_code": null, "latency_ms": 2310, "created_at": "2026-10-06T13:50:08+00:00"}]}
// A failed question remains with status "error", answer null, and an error_code such as "AI_TIMEOUT".
```

Error codes:
- Common: `UNAUTHENTICATED`(401) `INVALID_INPUT`(422 for a malformed request / 400 for blocking suspicious input) `DB_ERROR`(503)
  `INTERNAL_ERROR`(500, every unexpected exception lands here and the guardian records it)
- Signup/login: `INVALID_EMAIL`/`INVALID_PASSWORD`(400) `EMAIL_TAKEN`(409) `INVALID_CREDENTIALS`(401)
  `RATE_LIMITED`(429, more than 10 signups/hour or 20 logins/10min from the same IP, or a 15-minute lockout after 5 failed logins for the same email)
- Chatbot: `EMPTY_MESSAGE`/`MESSAGE_TOO_LONG`(400) `RATE_LIMITED`(429, 30/hour normal, 300/hour with an invite code)
  `FREE_LIMIT_REACHED`(403, an account without an invite code has used up its 100 lifetime free questions)
  `AI_TIMEOUT`(504) `AI_ERROR`(502) `AI_RATE_LIMITED`(429) `AI_BACKED_OFF`/`AI_KEY_MISSING`(503) `ART_DB_ERROR`(503)
- Show more / rights records: `ARTWORK_NOT_FOUND`(404) `RECORD_NOT_ALLOWED`(409, judgment rules not satisfied) `RECORD_NOT_FOUND`(404)

**Invite code (premium)**: if the value sent as `private_code` at signup matches `PREMIUM_CODE` (a server environment variable), that account
- gets its hourly question limit raised to `CHAT_LIMIT_PER_HOUR_PREMIUM` (default 300), and **the 100-lifetime-free-question limit no longer applies**
  (a regular account is blocked with `FREE_LIMIT_REACHED` once it has used up `CHAT_LIFETIME_LIMIT_FREE` (default 100) questions).
- gets the number of recommended artworks increased to `ART_RESULTS_LIMIT_PREMIUM` (default 100, vs `ART_RESULTS_LIMIT`=6 for regular users). Only up to
  `ANSWER_NARRATION_LIMIT` (6) artworks are numbered and explained in the answer body — because if the LLM explained all 100 one by one, the token cost
  would be large and the response could get cut off — and the rest are shown only as cards, with a line added saying "we found N more" (`app/chat.py`).
- gets an "Invited Member" badge next to their email in the top bar (`#premium-badge` in `app/static/index.html`, `show()` in `app/static/app.js`).

Since the invite-code status is carried in a signed cookie rather than a server session (`app/auth.py`), it's fixed at the time of signup/login, and the
code-entry UI is only on the **signup** screen, not the login screen (`app/static/index.html`).

## 4. DB Structure
- `data/art.db` (read-only, included in the repo): `artworks` (source, source_id, title, artist, date_display, medium, subjects, image_url, source_url, license, is_public_domain, …) + `artworks_fts` (FTS5). Schema: `db/schema.sql`
- Neon PostgreSQL (writes, since 2026-10-11 — Turso before that; local development uses an SQLite file):
  - `users(id, email UNIQUE, password_hash, is_premium, created_at)`
  - `chats(id, user_id → users.id, question, answer, status[ok|error], error_code, latency_ms, artwork_ids(JSON), created_at)`
  - `favorites(id, user_id → users.id, artwork_id(art.db artworks.id), created_at, UNIQUE(user_id, artwork_id))`
  - `incidents(id, category[reliability|security], code, message, context(JSON), severity, auto_action, diagnosis, created_at)` — the guardian's incident log. `diagnosis` is NULL until the daily batch analysis runs.
  - `favorites(user_id → users.id, artwork_id → art.db artworks.id, created_at)` — favorites (PK: user_id+artwork_id)
  - `rights_records(number PK, artwork_id, user_id, snapshot(JSON), archives(JSON), signature, issued_at)` — rights-evidence records (kept exactly as of the time of issuance)
  - `runtime_flags(key, value, updated_at)` — automatic-response state values such as AI backoff and login lockouts (e.g. `ai_backoff_until`, `lockout:<email>`)
  - `rate_counters(bucket, count, window_start)` — per-IP/email rate-limit counters

**Expanding the artwork DB**: `scripts/collect_met.py` covers 6 departments by default (European Paintings, The American Wing, Asian Art, Drawings and Prints, Robert Lehman Collection, Photographs),
and `scripts/collect_aic.py`/`scripts/collect_cma.py` (Cleveland Museum of Art, `share_license_status=CC0` only) collect paintings, prints, drawings, and photographs (the AIC 1000-item cap is worked around by automatically splitting year ranges in half repeatedly).
Since it appends to the existing DB, you can just re-run it (MET rests 0.5 seconds per item, so a full collection run takes several hours).
```bash
cd scripts && python3 collect_aic.py && python3 collect_met.py
```

**Landscape/portrait determination**: once a card image loads, the browser determines landscape (≥1.15) / portrait (≤0.87) orientation from the actual aspect ratio,
and the result set's orientation filter (all/landscape/portrait) filters on this. For a question containing "PPT, banner, wallpaper," the AI extracts
`orientation: landscape` and the landscape filter is turned on automatically.

**DB inspection guide** (pick one or more)
1. Log lookup API: `curl -b cookies.txt https://<service>/api/me/chats`
2. Inspection SQL: `scripts/check_logs.sql` (`turso db shell <db-name> < scripts/check_logs.sql`)
3. Server logs: events such as `request_received`, `ai_call_start`, `ai_call_success|ai_call_failure`, `db_save_success|db_save_failure` are written to stdout (Vercel Logs). Every line ends with a `request_id`. The per-stage time spent within a single request is logged separately as `chat_stage stage=intent|search|answer request_id=… latency_ms=… ok=…` (`app/chat.py`). Full event list: [`docs/logging.md`](docs/logging.md)

## 5. Running & Deployment
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
cp .env.example .env         # fill in the values
.venv/bin/uvicorn app.main:app --reload    # http://localhost:8000
.venv/bin/python -m pytest -q tests
```
**Running and verifying on Linux (Ubuntu 24.04)**

Development was done on macOS, but before deployment the same code was installed, tested, and run on an Ubuntu 24.04 container for verification.
```bash
docker build -t art-chatbot-ubuntu .
docker run --rm art-chatbot-ubuntu python -m pytest -q tests          # Ubuntu 24.04, Python 3.12
docker run -d --rm -p 8000:8000 --env-file .env art-chatbot-ubuntu    # http://localhost:8000
```
Vercel Functions also run on a Linux runtime, and deployment was run from a shell inside an Ubuntu 24.04 container (`deploy/Dockerfile`, Node + Vercel CLI).
```bash
docker build -t art-vercel-ubuntu deploy
docker run --rm -it -v vercel-auth:/root/.local/share -v vercel-auth-cfg:/root/.config -v "$PWD":/app art-vercel-ubuntu vercel login
docker run --rm -v vercel-auth:/root/.local/share -v vercel-auth-cfg:/root/.config -v "$PWD":/app art-vercel-ubuntu vercel deploy --prod --yes
```
If deploying directly to an Ubuntu server without a cloud platform, `apt install python3-venv`, then follow the "Running" steps above and keep `uvicorn` running at all times via systemd.

**Environment variables** (see `.env.example`; never commit actual values)

| Name | Description |
|---|---|
| `ANTHROPIC_API_KEY` (optional) | Claude API key. **If set, Claude becomes the primary model**, and on failure due to exhausted credits, limits, or auth issues, falls through to Upstage solar-pro4 (or GPT if there's no solar key) (`app/claude_llm.py`) |
| `CLAUDE_MODEL`, `CLAUDE_INTENT_MODEL`, `CLAUDE_EFFORT` (optional) | The answer/guardian model (default `claude-fable-5-1`, falls back to `claude-haiku-5-5` if cost is a concern), the model for extracting search conditions (default: the same model), and reasoning depth (default `low`) |
| `GPT_ASTRA_API_KEY` | OpenAI gpt-6-astra key (primary model when there's no Claude key, fallback model when there is) |
| `UPSTAGE_API_KEY` (optional) | Upstage solar-pro4 key. An emergency backup that takes over when Claude or GPT fails due to exhaustion, limits, or auth issues |
| `SECRET_KEY` | Session signing key (32+ random characters) |
| `DATABASE_URL` | **Production DB — Neon PostgreSQL** (automatically populated when you connect Neon to the project via Vercel Storage). Used whenever present |
| `DB_POOL_MAX` (optional) | Postgres connection pool size (default 5) |
| `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN` | The former DB (Turso). Used when `DATABASE_URL` is absent; when present, used only as the source for data migration. **If neither is set, falls back to a local `data/app.db`** |
| `TIMEOUT_SECONDS` | **All timeouts (default 25 seconds)** — every single request must finish within 25 seconds, otherwise returns "Sorry, we have a lot of traffic right now." (shared across AI, Turso, images, archiving, and GitHub; `LLM_TIMEOUT_SECONDS` and `LLM_CALL_BUDGET_SECONDS` can shorten just the AI portion) |
| `LLM_REASONING_EFFORT` | gpt-6-astra reasoning_effort (default low — cost protection) |
| `CRON_SECRET` | Restricts the daily guardian check (`/api/guardian/daily-digest`) to be callable only by Vercel Cron |
| `GITHUB_TOKEN` (optional) | Automatically opens a GitHub issue when a medium/high-severity incident occurs (issues:write) |
| `GITHUB_REPO` (optional) | The repository to open issues in, default `KANGSIK-SEO/AITOOLLEARN-7-1` |
| `PREMIUM_CODE` (optional) | The invite code entered at signup (leave empty to disable invite-code signup) |
| `CHAT_LIMIT_PER_HOUR_PREMIUM` | Hourly question limit for invite-code users (default 300) |
| `CHAT_LIFETIME_LIMIT_FREE` | Lifetime free question count for users without an invite code (default 100) |
| `ART_RESULTS_LIMIT_PREMIUM` | Number of recommended artworks shown to invite-code users (default 100) |

**LLM answer quality**: see [`docs/llm-eval.md`](docs/llm-eval.md) for how it was improved and measured.
Run `python3 scripts/eval_llm.py` to run a 20-question evaluation set, measuring intent-extraction accuracy, groundedness (hallucination), and rule-compliance rate.

**Cache invalidation**: the server generates a version from the screen files' content and appends it to the static-asset addresses in `index.html` (`?v=version`)
and the service-worker cache name. When a deployment changes the files, the version changes, automatically discarding the old cache (`app/main.py`).

**Automatic deployment (GitHub Actions)**
- `.github/workflows/deploy.yml`: runs a Vercel production deployment **every time a PR is merged into `main`**. The deployed code = `main` (feature → `develop` → `main`).
- `.github/workflows/collect-and-deploy.yml`: when run manually from the Actions tab, collects museum artworks and commits `data/art.db` (up to about 4 hours, since MET takes 0.5s per item).
- `.github/workflows/llm-eval.yml`: when prompt code is merged into `main`, runs the LLM evaluation (`scripts/eval_llm.py`) and leaves the results in the Actions summary (requires the `GPT_ASTRA_API_KEY` secret).
- Required values (Settings → Secrets and variables → Actions → **Repository secrets**):
  `VERCEL_TOKEN` (Vercel token, scoped to the art-chatbot project), `VERCEL_SCOPE` (Vercel team name `customer-auto`).
  If placed in Environment secrets, the workflow cannot read them. It's normal for a saved value to never be shown again.

**Vercel + Neon deployment**
1. Vercel → Storage → create a Neon database → connect it to the `art-chatbot` project (`DATABASE_URL` is populated automatically).
2. The remaining keys: `vercel link && vercel env add SECRET_KEY && vercel env add ANTHROPIC_API_KEY && vercel env add CRON_SECRET && vercel env add GITHUB_TOKEN`
3. Once deployed, the server creates the tables the first time it starts up (`PG_SCHEMA` in `app/db.py`).

**Migrating data from Turso to Neon (2026-10-11, one-time)**: after connecting Neon and deploying the new code, go to the Actions tab → `migrate-db` → Run workflow.
The production server moves all of Turso's tables over via `/api/guardian/migrate-from-turso` (protected by CRON_SECRET), keeping the same ids. It moves rows in 40-second chunks and continues from there, and
rows already moved are skipped, so running it multiple times is safe. New rows' numbers are pushed past Turso's max id when the server starts up, so they never collide with rows created before the migration.
Once the migration is complete, the Turso environment variables (`TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`) can be removed.

**Testing against real Postgres**: `TEST_DATABASE_URL=postgresql://... pytest` (falls back to a temporary SQLite file per test if absent).
**Guardian (incident response + security)**: `app/guardian.py`. Login flooding, repeated AI 429s, and malicious input patterns are
blocked/locked immediately and at no cost, on every request (the `incidents` and `runtime_flags` tables). Accumulated incidents are analyzed in one batch by
Vercel Cron once a day (Hobby plan limit) via a call to `/api/guardian/daily-digest` using gpt-6-astra, and
if the severity is medium/high, a GitHub issue is opened automatically. Manual local run:
```bash
curl -H "Authorization: Bearer $CRON_SECRET" http://localhost:8000/api/guardian/daily-digest
```

## 6. Collaboration Rules
Branches: `main` / `develop` / `feature/*`, all merges via PR. At least 10 meaningful commits per team member.

## 7. Team Member Roles and Individual Work Summary
| Name | Role | Assigned Issues | Work Summary |
|---|---|---|---|
| Kangsik Seo | AI/Data Engineer & Team Lead | [#8](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/8), [#9](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/9), [#10](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/10), [#17](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/17) | MVP design and implementation, improving the search/AI pipeline, overseeing deployment, integration, and PR merges (updated with PR numbers after work is completed) |
| Youngmin Yoo | Frontend Developer | [#11](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/11), [#12](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/12), [#13](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/13) | Chat UI screen-reader accessibility ([#31](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/31)), system dark/light theme support ([#32](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/32)), AI response waiting indicator ([#33](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/33)), improved mobile small-screen layout ([#34](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/34)), on-device panel transition animation ([#35](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/35)), improved PWA offline caching strategy ([#36](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/36)), shared styling for the explanation page ([#37](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/37)), chat message timestamps ([#38](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/38)), shared status-message component ([#39](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/39)), SEO and share-preview metadata ([#40](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/40)) |
| Cheolho Oh | Backend Developer | [#14](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/14), [#15](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/15), [#16](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/issues/16) | Favorites API ([#19](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/19)), environment-variable validation ([#21](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/21)), DB slow-query logging ([#22](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/22)), LLM retries/timeouts ([#23](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/23)), FTS5 input exception handling ([#26](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/26)), per-stage request-latency logging ([#27](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/27)), `/healthz` dependency status checks ([#28](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/28)), improved explanation-agent error messages ([#29](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/29)), strengthened guardian/free-limit unit tests ([#20](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/20), [#24](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/24), [#25](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/25)), updated README API documentation ([#30](https://github.com/KANGSIK-SEO/AITOOLLEARN-7-1/pull/30)) |

**GitHub account ↔ team member**: Kangsik Seo = `KANGSIK-SEO`, Cheolho Oh = `chul5`, Youngmin Yoo = `maebsy`

**Use of AI tools**: Claude Code (commit author `Claude`) was used together on the team. Under Kangsik Seo's direction and review,
it implemented the develop-merge conflict resolution (PR #51), the rights-judgment rules and rights-evidence records (`app/rights.py`, `app/records.py`, `docs/rights-policy.md`),
expansion of artwork collection (Cleveland Museum of Art, GitHub Actions collection), use-case-based recommendations, cache invalidation, LLM evaluation (`scripts/eval_llm.py`),
and GitHub Actions deployment. Every change is reviewed via PR before merging.

## 8. Handling of Sensitive Information
- All keys are used only as environment variables, and `.env` is excluded via `.gitignore`. See `.env.example` for an example.
- AI calls are made only on the server, and keys are never exposed in responses or logs.
- **Model**: the primary model is `gpt-6-astra` (`app/config.py`, `app/llm.py`). Only when GPT fails with 429/401/403 does it
  retry once more with Upstage `solar-pro4` (active only when `UPSTAGE_API_KEY` is set; without it, the original error is returned with no fallback). gpt-6-astra incurs actual charges, while solar-pro4 is free and unlimited as of 2026-10, but
  **starting 2027-04-01, once Upstage switches all models to paid**, this fallback will also end. To protect against call costs, it's defended with
  an hourly question cap (`CHAT_LIMIT_PER_HOUR`/`CHAT_LIMIT_PER_HOUR_PREMIUM`), automatic backoff on repeated 429s, and a ban on
  per-request GPT calls (only batch analysis is allowed).

## 9. Guardian
`app/guardian.py` handles **both incident response and security threat detection together**.
- **Immediate (every request, no GPT used)**: a 15-minute lockout after 5 failed logins, a 5-minute backoff if there are 3 AI 429s within 5 minutes,
  blocking of obviously malicious input such as `<script>`/`UNION SELECT`, and IP rate limiting on signup/login/image-proxy requests.
  Calling GPT on every request would let an attacker repeat failed requests to turn the AI cost itself into a DDoS vector, so this is avoided.
- **Real-time monitoring (2026-10-08)**: judges the moment an incident is recorded, and takes immediately reversible action right away.
  - Paths that attack tools probe for (`/.env`, `/wp-admin`, etc.) 3 times / malicious input 3 times / 10 failed logins from one IP within 10 minutes → **block that IP for 1 hour** (403, automatically lifted once the time passes)
  - An error the customer directly experiences (AI response failure, DB error, server error) triggers **immediately on first occurrence**; otherwise, 10 failure incidents in 5 minutes or a high-severity incident → **immediate AI diagnosis + GitHub issue** (runs after the response is sent, once per minute for the same kind of issue, immediately for different issues, with no count limit). If the AI is unavailable, the incident count alone is still raised as an issue
  - Unhandled server errors are also recorded as `SERVER_ERROR` incidents and caught by this monitoring
  - Outside eyes: `.github/workflows/monitor.yml` checks `/healthz` **every minute** (starts every 5 minutes, then checks every 1 minute 5 times inside), and if it fails twice in a row, opens an `outage` issue, closing it once recovered. If the `CRON_SECRET` secret is set, `/api/guardian/scan` also sweeps recent incidents even when there's no traffic
  - **AI access-log monitoring**: every request is recorded to `access_log` (kept for 2 days, after the response), and every minute `scan` shows new entries to Claude (`claude-fable-5-1`) to find suspicious activity not covered by the rules (mass requests, account cycling, number guessing, hidden attack strings, etc.). A suspicious IP is recorded as an `AI_SUSPICIOUS_TRAFFIC` incident, and if caught twice within 10 minutes, is blocked for 1 hour. If high-severity, it leads immediately to diagnosis → issue → an automatic fix PR.
- **Learning on its own**: a scanner blocked after probing 15 nonexistent addresses has the addresses it probed remembered as attack paths for 30 days, so the next attacker hits the attack-path rules from the very start (evolves through data, with no code change, up to 500 entries max).
- **Automatic fix + a single approval**: `autofix.yml` picks up issues opened by the guardian/`monitor.yml`, and Claude Fable (`claude-fable-5-1`, Fable is used only here) writes fix code and new tests.
  Only changes that pass a safety check (`scripts/autofix_guard.py`: forbidding changes to protected files, outbound network calls, command execution, reading secrets, or modifying existing tests) in a place with no secrets, and that pass the full test suite,
  are raised as a PR and a review is requested from the repository owner (GitHub app push notification).
  On **Approve**, `autofix-ship.yml` re-checks → merges to main → deploys to Vercel → checks `/healthz`, and if something looks wrong, automatically rolls back and redeploys.
  The outcome (deployed, rolled back, check rejected) is recorded in a fixed section of the "learning log" issue, which the AI references when writing the next fix.
  Requires: GitHub secret `ANTHROPIC_API_KEY`. To disable: set the repository variable `AUTOFIX_ENABLED=false`. Duplicate prevention: the same problem triggers at most once per 10 minutes, is skipped if a fix PR for the same problem is already open, with no daily total limit (adjustable via `AUTOFIX_SAME_PROBLEM_MINUTES`, `AUTOFIX_DAILY_MAX`).
- **Automated quality review (daily, `.github/workflows/quality-review.yml`)**: for each evaluation question in `docs/review-checklist.md` (service understanding, tech stack, scalability, caching, external dependencies, logging, security, UX, async, accessibility, code quality, LLM), Claude (`claude-fable-5-1`) looks at the code, the production site's response headers, and a 24-hour operations summary (`/api/guardian/summary`), judges each as ok/fix/manual, and updates the '[Quality Check] Checklist Report' issue. Items that can be fixed in code become `[Quality]` issues → automatic fix PRs (Fable, requires approval), up to 3 at a time (`QUALITY_MAX_FIXES`).
- **Reducing Claude usage (2026-10-08)**: ① every call uses effort `low` (Haiku 5.5 thinks at `medium` by default if not specified, using more tokens), and tasks that only extract a format (search conditions, access monitoring) have thinking turned off ② long instructions use prompt caching (1/10th the cost for something like the explanation agent that includes the full code) ③ the server remembers the search conditions for the same question for a day (example buttons) ④ the 1-minute access monitoring sends the AI only a per-IP summary instead of the raw lines — since 2026-10-09, at the repository owner's request, **Fable** judges all IPs every minute when there are new entries (if cost is a concern, this can be reverted via the Vercel environment variable `WATCH_MODEL=claude-haiku-5-5` or `WATCH_MODE=rules`) ⑤ automatic fixing first looks only at the issue (no code) to judge "is this something code can fix" first, and skips calling Fable if not; the full code is cached for 1 hour, alerts that differ only in count are grouped as one problem, and a problem already closed as "not a code issue" within 24 hours is not re-raised ⑥ tokens spent are recorded by purpose in the `ai_usage` table, which `/api/guardian/summary` and the daily quality check read to raise `[Quality]` issues for further reductions.
- **Blocking a hacker's hidden instructions (2026-10-08)**: prevents a hacker's text mixed into an incident log from tricking Fable into writing dangerous code, and from a human approving it without noticing, by reviewing too quickly.
  ① A mechanical check (`scripts/autofix_guard.py`) blocks invisible characters and reversed text direction (hidden instructions), lines that leak secrets into logs/responses/the screen, code that sends data out from the screen (sendBeacon, document.cookie, external scripts), never-before-seen external addresses, and changes that remove security checks (blocking, rate limits, login verification, etc.)
  ② A different AI (`scripts/autofix_review.py`, Haiku) reviews the change from an attacker's point of view, and does not open the PR if it looks suspicious or review fails (fails safe). The result appears in the PR body's "🔒 Security Check" section ③ AI-written text placed in a PR body/comment is altered so that HTML comments and hidden characters become visible ④ a PR is built only from the original patch saved before the AI code (tests) is executed
  ⑤ Learning security trends (`.github/workflows/security-intel.yml`, hourly): reads global security-news RSS and vulnerability info for installed libraries (OSV), adding relevant news to the '[Security Trends] Real-Time Summary' issue, and adding specific strings that must never appear in auto-fix code to the '[Security Trends] Learned Forbidden Strings' issue — the mechanical check also blocks against this list. It can only add entries (making checks stricter), and never accepts characters or short common words already present in the current code (to prevent a disruption attack). Library vulnerabilities are opened as `[Security]` issues.
- **Outside 1-minute checks (`monitor.yml` continuation)**: since GitHub's scheduled runs can be delayed by hours (actually delayed by 3.5 hours once on 2026-10-08), once started, it runs internal checks every minute for about 5 hours 50 minutes, and re-triggers itself just before finishing, so the checks continue without a gap (the hourly schedule is a backup to revive it if it breaks). Every minute it checks `/healthz` (DB, art DB) and runs an internal server check via `/api/guardian/scan` (whether **the chatbot AI is actually answering**, access monitoring, load, incidents). If the site is down, it opens an `outage` issue + auto-fix; if the AI isn't answering, a `[Monitoring] Chatbot AI not answering` issue; if 401s continue because GitHub's and Vercel's CRON_SECRET differ, a `[Monitoring] Secret value mismatch` issue. No external service (e.g. cron-job.org) is needed — if you want one, you can call `GET /api/guardian/scan` with the same header.
- **Server capacity alert**: if the 1-minute check (`scan`) finds that 30% or more of requests in the last 5 minutes exceed 8 seconds or return 502/503/504, it opens a `[Capacity]` issue (once per 6 hours). Since this can't be fixed in code, it is not subject to auto-fix, and a human decides whether to upgrade the plan after looking at Vercel Usage.
- **Batch (once daily, Vercel Cron → `/api/guardian/daily-digest`, protected by `CRON_SECRET`)**: sends the accumulated
  `incidents` to gpt-6-astra all at once to diagnose "what happened / is there a repeating or increasing trend /
  what might break next," and if the severity is medium/high, automatically opens a GitHub issue.
  It does not modify code (maintaining the maintainer-review-and-merge principle) — it automates only the creation of issues for a human to look at.

The question of **"why doesn't it auto-fix code"** is consistent with recent research. Sun et al., "Toward Agentic
Runtime Healing" (CACM, Oct 2026) proposes HEALER, where an LLM fixes only runtime state on the fly to keep a request alive
(73% execution continuation and 39.6% correct answers with GPT-4), but the authors themselves conclude that "the real barrier isn't
effectiveness but reliability," since the safeguards are still immature. That's why the guardian has no path where LLM-generated
code is executed or committed — automation stops at diagnosis and issue creation.

## 10. How Problem Situations Are Handled

| Situation | Response | Basis |
|---|---|---|
| **Server outage** | `monitor.yml` checks `/healthz`/`/api/guardian/scan` every minute, and the guardian agent (Fable, `claude-fable-5-1`) analyzes access logs and incidents to open an issue. Fable picks up the issue and creates a fix PR, and **only once the admin approves** is it merged to main and deployed to Vercel (automatically rolled back if something looks wrong). Takes about 17 minutes to resolve; Fable's cost is estimated at over $1,000/month. | `app/guardian.py`, `.github/workflows/monitor.yml`, `autofix.yml`, `autofix-ship.yml` |
| **Insufficient server capacity** | If 30% or more of requests in the last 5 minutes are slow or return 502/503/504, a `[Capacity]` issue is opened. Since this can't be fixed in code, it's resolved by upgrading the Vercel/Neon plan (a cost decision). | `app/guardian.py`, `quality-review.yml` |
| **Hacking** | 5 failed logins → account locked for 15 minutes. An IP that probes attack paths/sends malicious input 3 times, fails login 10 times, or is flagged suspicious twice by the AI within 10 minutes → **blocked for 1 hour immediately** (automatically lifted after the time passes). | `app/guardian.py` (`BLOCK_MINUTES`, `STRIKES`) |
| **API cost-exhaustion attack** | Blocked by an hourly question cap and backoff on repeated 429s, and if Claude's credits run out or hit a limit, it immediately falls over to the emergency backup key **Upstage `solar-pro4`** (if `UPSTAGE_API_KEY` is set). | `app/llm.py`, `app/config.py` |
