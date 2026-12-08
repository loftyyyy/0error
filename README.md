# 0Error

A minimalist touch-typing tutor that starts you on the home row within seconds and
never asks you to sign up. The browser captures every keystroke locally, the
server turns those raw events into the metrics, and the next drill leans on
whatever pair or finger still makes you hesitate. A drill requested for a pair
must contain it; generated text that ignores the target is discarded.

## Screenshots

A home-row drill mid-typing: correct characters turn amber, the next key is lit
on the keyboard, and the remaining text stays quiet.

![A home-row drill with the next-key guide and amber correct characters](docs/screenshots/drill-light.png)

The same drill in the dark palette.

![The same drill in the dark theme](docs/screenshots/drill-dark.png)

The scored result, with the coach note, tier ladder, and focus notes.

![The result panel showing a passed gate, metrics, coach note, and tier ladder](docs/screenshots/result.png)

## How a session works

1. The browser asks for the guest identity once and keeps the bearer token.
2. `GET /api/v1/drills/next?tier=` returns a short drill for the current tier,
   with a server-issued `drillId`. Three drills form one attempt. Drill text is
   whitespace-normalized: runs of spaces collapse to one and edges are trimmed.
3. Typing is scored locally for the live display only; every keystroke is also
   queued in IndexedDB and sent to the server in batches.
4. `POST /api/v1/sessions` cites the issued drill ids. The server persists the
   exact text, derives the tier, charset, and length from it, and rewrites every
   telemetry `expected` character from that text. Aggregates are recomputed from
   the raw rows, never from client aggregates.
5. Completion applies the unlock gate, merges the session into pair and finger
   aggregates, and marks the session `COMPLETED`.
6. The client streams coaching over SSE and shows the weakest transitional pair
   or the least steady reach.
7. The next drill prefers a text that exercises that weakness.

## In the browser

- The keyboard drawing always lights the next expected key, from the first
  character onward. It names the finger that reaches it, swaps with no color
  transition, and points shifted symbols at the base key with a Shift hint.
- A touch-only device is told a physical keyboard is needed instead of being
  shown a drill that cannot accept input.
- `Ctrl+Enter` restarts the active drill: it closes the current session and
  loads a fresh attempt. Tab remains ordinary focus navigation.
- The text track colors by correctness: a correctly typed character turns amber,
  a mistake stays grey, and the next expected character stays strong and
  underlined. Words wrap only at spaces; a long word breaks only when it cannot
  fit. The prompt scrolls inside its own box with the scrollbar hidden, and the
  current character stays in view.
- Losing focus or pausing stops the clock. The first three keys after a pause are
  warmup and never scored.
- After a result, two quiet notes name the weakest transition and the least
  steady reach. The coach panel says "Coach is reading the run" until its first
  token arrives; a failed stream keeps one plain sentence. Each note is also
  followed across recent completed drills: "dk: mean
  610 ms → 480 ms over your last 3 drills" for the pair, and "Left ring: mean
  720 ms → 560 ms over your last 2 drills" for the reach. They are extra context,
  so a failed read leaves the note standing. Raw charts are deliberately absent.
  The gate outcome is also announced through a polite live region.
- Each note offers one quiet action: "Practise dk" or "Practise Left ring". It
  starts a fresh attempt with that weakness sent to the server, so the same
  target is exercised without waiting for analysis to surface it again.
- A reload asks the server for an open drill. When one exists it resumes at the
  stored cursor, telemetry sequence, key count, accuracy, and per-character
  correctness, with three warmup keys after the break. A quiet "Start over" closes it on the server and loads a
  fresh drill, so the abandoned one does not return.
- A short tier ladder follows the result: every tier, the one just practised
  marked, and the next locked tier's effective median, p95, and any easing after
  three failed attempts. Unlocked tier names are quiet buttons; choosing one
  starts another attempt at that tier.
- A missed gate is stated as advice, one line per criterion: "Median 512 ms:
  needs 450 ms or less." The list is not raw diagnostics in monospace.
- A collapsed "Recent drills" list under the result shows the guest's five most
  recent finished drills with the date, accuracy, median, and whether each
  cleared its gate. Up to twenty are one click away. While it loads, one quiet
  line says so; with no finished drills it says "No finished drills yet." When
  more than one tier is present, quiet buttons filter the list by tier, with
  "All" as the default. It is optional context: if the history request fails,
  the panel is unchanged.
- Above that list, a single line reads the practised tier's direction across the
  most recent five attempts at it: "Home row over your last 4 drills: accuracy
  91.2% → 97.5% · median 610 ms → 380 ms." It compares the server's own numbers
  and draws no chart.
- If the keystrokes cannot all reach the server, no result is invented. The
  batches stay in the outbox and "Try again" rescores once the API answers.
- While keys wait in the outbox, one quiet line says so: "Offline. Your keys are
  saved on this device." or "Keys are saved here. Sending when the server
  answers." It disappears once everything is acknowledged.
- A drill the server has already closed — swept as abandoned while a tab slept,
  completed before answers were stored, or owned by a guest identity this
  browser no longer holds — is not retried forever. The panel says the attempt
  cannot be scored and offers a fresh drill, with the tier untouched.
- A cold load needs the API, because drills are issued rather than bundled. When
  the server is unreachable the panel says so in plain words instead of echoing
  a browser's "Failed to fetch".
- Coaching is never on the critical path: a failed stream leaves the scored
  result in place and says so in one line.
- Each drill takes focus when it appears and the target text is also exposed as
  a hidden plain paragraph, so a screen reader reads what to type while the
  colored, per-character drawing stays out of the announcement.
- The guide's accessible label names the next key and finger, and its fade plus
  the coach cursor stop moving under `prefers-reduced-motion`.
- Light and dark follow the operating system until the switch beside the tier
  name is pressed. That choice is remembered and applied before the first paint,
  so a dark session never flashes white.

## Stack

| Part     | Choice                                                        |
| -------- | ------------------------------------------------------------- |
| Backend  | Spring Boot 4.1, WebFlux, R2DBC, Flyway, Spring AI             |
| Frontend | React 19, Vite 8, Tailwind 4, Lucide                           |
| Database | PostgreSQL 18                                                  |
| Optional | OpenAI-compatible chat model for drills and coaching           |

Java 17+ and Node 20.19+ are required.

## Quick start

```bash
# 1. Postgres
docker compose up -d postgres

# 2. Backend on http://localhost:8080
cd backend
./mvnw spring-boot:run          # Windows: .\mvnw.cmd spring-boot:run

# 3. Frontend on http://localhost:5173
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. Vite proxies `/api` to port 8080, and the backend
allows that exact origin, so use `localhost:5173` rather than `127.0.0.1:5173`.

The defaults in `compose.yaml` match the backend's defaults
(`0error` / `0error_dev` on port 5432). Flyway creates the schema on first
start. If another Postgres already owns 5432, choose a host port:

```bash
POSTGRES_PORT=55432 docker compose up -d postgres
DB_PORT=55432 ./mvnw spring-boot:run
```

On Windows PowerShell, set `$env:POSTGRES_PORT='55432'` before `docker compose`.
If startup says `role "0error" does not exist`, the backend reached a different
Postgres on 5432. Move both compose and the backend to 55432 together.

## Configuration

Copy `.env.example` values into the backend process environment as needed.

| Variable                     | Default                 | Purpose                                      |
| ---------------------------- | ----------------------- | -------------------------------------------- |
| `DB_HOST` / `DB_PORT`        | `localhost` / `5432`    | Postgres location                            |
| `DB_NAME` / `DB_USER`        | `0error` / `0error`     | Database and role                            |
| `DB_PASSWORD`                | `0error_dev`            | Database password                            |
| `SERVER_PORT`                | `8080`                  | Backend port                                 |
| `CORS_ALLOWED_ORIGINS`       | `http://localhost:5173` | Browser origin allowed to call the API       |
| `AI_API_KEY`                 | unset                   | Enables generated drills and coaching        |
| `AI_BASE_URL`                | `https://api.openai.com/v1` | Primary OpenAI-compatible endpoint        |
| `AI_MODEL`                   | `gpt-4.1-mini`          | Primary chat model                           |
| `AI_FALLBACK_API_KEY`        | unset                   | Enables the fallback provider                |
| `AI_FALLBACK_BASE_URL`       | `https://integrate.api.nvidia.com/v1` | Fallback endpoint             |
| `AI_FALLBACK_MODEL`          | `google/gemma-4-31b-it` | Fallback chat model                          |
| `DRILL_AI_ENABLED`           | `true`                  | Background drill prefetch                    |
| `TELEMETRY_RAW_RETENTION_DAYS` | `30`                  | Raw keystroke retention                      |
| `TELEMETRY_MAX_BATCH_SIZE`   | `500`                   | Events accepted per telemetry request        |
| `TREND_BACKFILL_CRON`        | `0 45 3 * * *`          | Daily repair of per-session trend rows       |
| `TREND_BACKFILL_LIMIT`       | `1000`                  | Sessions repaired per run                    |

The frontend takes one optional variable, `VITE_API_BASE_URL`. Leave it empty in
development so the Vite proxy is used; set it when the API lives on another
origin.

GitHub Actions runs the same gates on every push to `main` and every pull
request: backend tests against a Postgres service, then frontend lint, unit tests,
and production build. On `main`, a publish job then builds the backend image and
pushes `ghcr.io/<owner>/0error-backend:latest` plus a short-SHA tag using the
built-in `GITHUB_TOKEN`. GHCR packages start private even on a public repo, so
either switch the package to public under the repository's Packages settings or
authenticate before pulling:

```bash
docker login ghcr.io
docker pull ghcr.io/<owner>/0error-backend:latest
```

### Backend image

`backend/Dockerfile` builds with the Maven wrapper, then runs the jar as a
non-root user on a Java 17 JRE. Secrets are never baked in; pass the same
variables the local run uses.

```bash
docker build -t 0error-backend ./backend
docker run --rm -p 8080:8080 \
  -e DB_HOST=postgres -e DB_PORT=5432 -e DB_NAME=0error \
  -e DB_USER=0error -e DB_PASSWORD=0error_dev \
  -e CORS_ALLOWED_ORIGINS=https://your-frontend.example \
  -e DRILL_AI_ENABLED=false \
  0error-backend
```

On the compose network, `DB_HOST=postgres`. From the host, use `host.docker.internal`
or the managed database host. The image was built and answered `/actuator/health`
plus a guest drill against compose Postgres on 2026-12-05.

### Deploying the frontend

Vercel uses `frontend/vercel.json`: Vite build, `dist` output, SPA rewrite that
leaves `/assets` alone, baseline security headers, and immutable caching for
hashed assets. Set the production API origin in Vercel:

```bash
VITE_API_BASE_URL=https://api.your-domain.example
```

Then set the backend `CORS_ALLOWED_ORIGINS` to the exact Vercel domain. CORS uses
exact origins, so each preview domain needs adding, or use one stable preview
domain. Call the API directly rather than through a rewrite, so SSE is not
buffered. Copy `.env.production.example` as a local reminder; never commit real
keys.

The AI variables name the model, not the vendor. They work with any
OpenAI-compatible endpoint, and a second provider can sit behind the first:

```bash
AI_BASE_URL=https://integrate.api.nvidia.com/v1
AI_MODEL=nvidia/nemotron-3-ultra-550b-a55b
AI_FALLBACK_BASE_URL=https://integrate.api.nvidia.com/v1
AI_FALLBACK_MODEL=google/gemma-4-31b-it
```

The fallback is tried when the primary errors, times out, or returns nothing;
the deterministic text remains the last resort. For Gemini, use
`https://generativelanguage.googleapis.com/v1beta/openai` and a model the key can
access, such as `gemini-3.8-flash`.

The keys come from `AI_API_KEY` and `AI_FALLBACK_API_KEY`
(`OPENAI_API_KEY` is still accepted for the primary) and are never written into
the repository. Without them, everything still runs: drills fall back to the
static pool and coaching to `FallbackFeedback`.

## Rules the server enforces

**Scoring.** Only `KEY` events count, and warmup keys never score. Accuracy is
first-attempt per position, so a correction cannot erase an error. Cadence is the
gap between consecutive scored keys; gaps over 1500 ms are excluded and counted
as hesitations.

**Closed sessions are final.** Telemetry is accepted only while a session is
`ACTIVE`. A batch that arrives after completion gets `409`, and the client drops
it rather than retrying forever, so the stored aggregates can never drift away
from the gate decision that was made from them. Completion also stores that
decision (`gate_passed`), so the history list reports the gate as it was judged
rather than re-judging an old attempt against thresholds that later eased. Rows
completed before the column existed read as unknown, not as a failure.

**Completion is idempotent.** The scored response is stored with the session in
the same transaction that marks it `COMPLETED`. A retried `POST /complete` —
what a lost response produces — returns that stored answer instead of scoring
again, and pair or finger aggregates are still merged only once. A session
completed before the stored answer existed has nothing to replay and still
answers `409`.

**Unlock gate.** Accuracy at least 96%, median inter-key gap at most 450 ms, p95
at most 900 ms, at least 120 scored keystrokes, and two consecutive passes. Every
third failed attempt relaxes both cadence thresholds by 15%. An unlocked tier is
never revoked.

**Tiers.** Home row, Top row, Bottom row, Punctuation, Full sentences. Tier 0 is
always open; the rest need an unlock row.

**Drills.** 40–60 characters drawn only from the tier's charset. A static pool
always answers the request. Generated drills are prefetched in the background
and cached by tier plus focus pairs and weak reach, so the model is never on the
request path.

**Issued text.** Every served drill is stored with a short-lived issuance id.
A session can only cite owned, unexpired, unconsumed ids from one tier, and each
id works once. The session keeps the composed text, so a client cannot change
the target, the charset, the length, or the expected characters it is scored
against.

**Adaptive targeting.** Consecutive expected characters form a pair keyed by the
second key. A pair or finger is weak when it has at least two attempts and a
score of 0.1 or more, where score is `0.55 × error rate + 0.30 × pause rate +
0.15 × normalized latency`. Pair focus wins over finger focus; a missing
curated drill is replaced by a deterministic drill composed from the target.

**Coaching.** The SSE stream always emits text: generated tokens when a model is
configured, deterministic sentences otherwise. The prompt sees the session
metrics, the focus pairs, and the weak reach.

**Retention.** Raw keystrokes are purged after 30 days. Session aggregates, pair
aggregates, per-session pair and finger counts, and finger aggregates are kept
indefinitely. A daily sweep marks
sessions untouched for a day as `ABANDONED`, with `ended_at` set to the last
activity, so `ACTIVE` keeps meaning "still open". A second sweep removes guests
that have no session at all and no activity for 30 days: sign-in writes a row,
and a browser opened once should not stay in the table forever. Guests that ever
started a drill keep their row, because their session carries aggregates.

## API

All `/api/v1` endpoints except guest token creation require
`Authorization: Bearer <guest token>`. Sessions and reports are scoped to the
guest that owns them. The actuator probes are public.

**Guest sign-in is paced.** A new guest writes a row, so one address may create
30 in a burst and then one every two seconds. Over that, the endpoint answers
`429` with `Retry-After` and the browser asks the visitor to wait. Rotating an
existing guest's token is never limited. The counter lives in the process: it
resets on restart and does not coordinate across instances, which is enough to
stop a trivial loop without adding a dependency. Behind a proxy every client
shares the proxy's address, so the burst is sized for a room rather than one
person.

| Method | Path                                   | Purpose                                             |
| ------ | -------------------------------------- | --------------------------------------------------- |
| POST   | `/api/v1/auth/guest`                   | Create or rotate a guest token; `429` when paced    |
| GET    | `/api/v1/drills/next?tier=&focus=&finger=&exclude=` | Next drill; one pair or one finger may be requested; `403` when locked |
| POST   | `/api/v1/sessions`                     | Start from drill ids; idempotent per client id      |
| POST   | `/api/v1/sessions/{id}/telemetry`      | Append raw keystrokes; `200`, or `409` if all known |
| POST   | `/api/v1/sessions/{id}/complete`       | Score once; a retry replays the stored answer       |
| GET    | `/api/v1/sessions/recent?limit=`       | Own completed drills, newest first; 1–20, default 5 |
| GET    | `/api/v1/sessions/active`              | Open drill for a returning tab, or `204`; cursor, sequence, clock, counts |
| POST   | `/api/v1/sessions/{id}/abandon`        | Close an open drill; `204`, or `409` if already closed |
| GET    | `/api/v1/sessions/{id}/feedback`       | SSE coaching: `token` events, then `done` `[DONE]`  |
| GET    | `/api/v1/progress`                     | Tiers, effective thresholds, unlock timestamps      |
| GET    | `/api/v1/progress/weak-pairs?tier=`    | Pair aggregates, weakest first                      |
| GET    | `/api/v1/progress/weak-pairs/trend?tier=&pair=&limit=` | One pair across recent sessions, oldest first; 1–10, default 5 |
| GET    | `/api/v1/progress/fingers?tier=`       | Per-finger aggregates, weakest first                |
| GET    | `/api/v1/progress/fingers/trend?tier=&finger=&limit=` | One reach across recent sessions, oldest first; 1–10, default 5 |
| GET    | `/actuator/health`                     | Liveness and readiness probes                       |

A telemetry batch carries `{ batchId, sessionId, sentAt, events[] }`; each event
is `{ seq, position, kind, expected, actual, correct, t, displayMs, warmup }`.
The server ignores `expected` and `correct` and reads both from the session's
issued text. The unique `(session_id, seq)` constraint makes retried batches
safe.

## Tests

Backend unit suite:

```bash
cd backend
./mvnw test
```

Database-backed suites, including the end-to-end
`TypingLoopAcceptanceTest` (guest → drill → telemetry → completion → analysis →
coaching → next targeted drill → unlock):

```bash
cd backend
RUN_INTEGRATION_TESTS=true ./mvnw test
```

PowerShell:

```powershell
$env:RUN_INTEGRATION_TESTS = 'true'
.\mvnw.cmd test
```

The integration run expects Postgres at `DB_HOST`/`DB_PORT` (default
`localhost:5432`) with the configured credentials.

Frontend:

```bash
cd frontend
npm run lint
npm test
npm run build
npm run test:e2e   # Playwright; starts Vite and the backend
```

Playwright uses Chromium and expects the Postgres from `compose.yaml` on port
55432. Its web server entries start Vite and `mvnw spring-boot:run` with AI
disabled. The specs cover one full drill, a synchronous key burst, a 360px
viewport, reload resume, and "Start over".

Most frontend tests are pure functions rendered to static markup. The `App` flow
tests and the keystroke capture test run in jsdom and dispatch real `keydown`,
`blur`, and `paste` events. `App.test.tsx` covers the happy loop, the raw events
that reach the server, and a telemetry outage where the result is held back until
the queued batch is retried.

## Project layout

```text
backend/
  src/main/java/com/rho/backend/
    identity/    guest tokens and bearer authentication
    sessions/    session lifecycle, completion transaction, tier gating
    telemetry/   raw keystroke ingest, scoring, retention
    drills/      tier catalogue, static pool, focused builder, AI cache
    progress/    tier state and unlock rules
    analysis/    weak-pair and per-finger aggregates
    feedback/    SSE coaching and its fallback
  src/main/resources/db/migration/   Flyway schema
frontend/
  src/features/   typing loop, drills, progress, feedback, identity
```

## Notes

- There are no accounts, emails, or passwords. Identity is a random guest token;
  supplying `X-Guest-Id` and `X-Guest-Token` to the guest endpoint rotates that
  same guest's token.
- The server stores single expected/actual characters per keystroke, never the
  typed text. It re-derives each keystroke's correctness from those characters
  and never trusts client-calculated aggregates.
- Without `AI_API_KEY` the app is fully functional: drills come from the static
  pool and coaching from the deterministic fallback.
- Postgres is the only service required to run. Nothing is cached out of process.

The build history, the reasoning behind each decision, and the remaining work
live in [WORKLOG.md](WORKLOG.md).
