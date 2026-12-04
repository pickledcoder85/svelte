# Relish architecture

How Relish is built, why it is built that way, and how the pieces fit together. Written for the
owner and for anyone (or any agent) picking up the code. Current as of December 2026.

Relish is a private, single-user nutrition and exercise tracker. It runs as an installable web app
on the owner's iPhone (added to the Home Screen), talks to one small server on the owner's private
Tailscale network, and uses **Gus the Gherkin**, an AI coach, for meal ideas, plans, and scans.

---

## 1. The big picture

```
 iPhone (Home Screen web app)                         Owner's Google Cloud VM (e2-micro)
 ┌──────────────────────────────┐   HTTPS over        ┌──────────────────────────────────────────┐
 │ Expo / React Native Web app  │   Tailscale         │ Tailscale Serve  (TLS, adds identity)    │
 │  • screens, sheets, charts   │ ◀──────────────────▶ │        │ loopback only                    │
 │  • service worker (sw.js)    │   (no public ports) │        ▼                                  │
 │  • local day keys, offline   │                     │ FastAPI (uvicorn, 1 worker)              │
 │    tick queue, auto-update   │                     │  routes → services → repositories        │
 └──────────────────────────────┘                     │        │                                  │
            ▲                                         │        ▼                                  │
            │ Web Push (encrypted)                    │ SQLite (WAL) /var/lib/relish/relish.db    │
            │                                         │  + startup snapshot, nightly backup → GCS │
 ┌──────────┴──────────┐                              └──────────────────────────────────────────┘
 │ Apple push service  │ ◀──── reminders ────────────────────────┤ outbound HTTPS only:
 └─────────────────────┘                                          │  OpenAI (Gus text, vision, speech)
                                                                  │  USDA FoodData Central
                                                                  │  Open Food Facts
                                                                  │  Garmin Connect (owner's data)
```

- **One codebase, one origin.** FastAPI serves both the API (`/api/...`) and the built web app,
  so the phone only ever talks to one HTTPS address.
- **No public internet exposure.** The VM has no open ports. Only devices on the owner's tailnet
  can reach it, and Tailscale tells the server who the user is.
- **Relish does the numbers; Gus picks foods.** AI is used for judgement (what to eat, what a photo
  shows, what was said). Nutrition always comes from USDA, Open Food Facts, labels, or the owner's
  own foods, and Relish's code sizes portions to the targets.

---

## 2. Stack and why

| Layer | Choice | Why | Trade-off accepted |
|---|---|---|---|
| App | Expo SDK 54, React Native Web, TypeScript | One codebase that runs as a web app today and can become an App Store app later | Some iOS web limits (permission prompts per launch, no haptics) until it goes native |
| Delivery | Installable web app (PWA) with a service worker | No App Store review; instant updates; works on the owner's iPhone | Web Push and mic/camera follow iOS web-app rules |
| Backend | Python 3, FastAPI, Pydantic | Fast to build, typed request/response models, easy testing | Single process; fine for one user |
| Database | SQLite in WAL mode, raw SQL | One file, zero admin, fast for one user, easy to back up | Not for many concurrent writers (not needed) |
| Data access | Repository package of per-domain mixins | Plain SQL kept close to the domain; one lock guards every connection use | No ORM conveniences |
| Migrations | Numbered `.sql` files, applied at startup | Forward-only, reviewed in git, no tool to install | Rollback means restoring the startup snapshot |
| Network & auth | Tailscale (Serve + identity header) | No passwords, no public ports, device-level trust | Owner needs Tailscale on the phone; deploys need Tailscale SSH checks |
| Hosting | Google Cloud e2-micro VM, systemd | Free tier, always on, simple | Small machine; one worker |
| AI | OpenAI (Responses API for text/vision, `gpt-transcribe` for speech) | Good vision and JSON output; one key for all AI | Calls cost money; prompts carry meal preferences (never name, email, or body details) |
| Nutrition data | USDA FoodData Central, Open Food Facts | Free, broad, trustworthy per-100 g data; barcodes | Some products are missing; matching needs care |
| Workouts | Garmin Connect personal API | The owner's own activities, pulled every 30 min | Personal key in the server's secret env file |
| Notifications | Web Push (VAPID, aes128gcm) with `py-vapid` + `http-ece`, sent by `httpx` | Works for iPhone Home Screen apps since iOS 16.4; 5 small packages instead of 17 | Apple refuses some VAPID contacts (`.invalid`); a generic `example.com` is used |
| Translation | In-house typed `t()` with `en.ts` / `es.ts` | No dependency; TypeScript refuses a missing Spanish entry | Plurals and formats are hand-wired (Intl APIs) |

---

## 3. Repository layout

```
backend/app/
  main.py            create_app(): settings, lifespan background tasks, error translation, routers
  config.py          Settings (env vars), startup safety checks
  dependencies.py    session (Tailscale identity or local session), repository, settings
  web.py             serves frontend/dist with cache rules and security headers
  i18n.py            server text in the app's language (Accept-Language)
  routes/            thin HTTP layer: validation, status codes, calls a service
  services/          business logic (Gus, planning, portions, scans, reminders, food bank...)
  services/calculations/  energy (BMR/TDEE), targets, macros, exercise, MET
  integrations/      USDA, Open Food Facts, Garmin, barcodes (outbound HTTP)
  repositories/sqlite/    SQLiteRepository = per-domain mixins on SQLiteRepositoryBase
  db/migrations/     001_baseline.sql … 016_push_language.sql
frontend/
  App.tsx            app state, effects, handlers, shell (header, tabs), overlays (sheets)
  src/screens/       one component per screen (Today and its parts, Trends, Plan, Profile, ...)
  src/components/    sheets and widgets (Add food, Gus suggests, Create a Meal Plan, charts...)
  src/lib/           pure, unit-tested logic (dates, trends, portions, recent meals, api client)
  src/i18n/          en.ts, es.ts, typed t(), LanguageProvider
  src/theme/         palette tokens as CSS variables (light and dark)
  public/            index.html, manifest, icons, sw.js (service worker)
scripts/             deploy.sh, dev/prod backend runners, one-off repair and key scripts
deploy/              systemd units, backup timer, env template
docs/                setup, deploy, roadmap, calculation strategy, this file
tests/               pytest suite (backend)
```

---

## 4. Frontend

**Shape.** `App.tsx` holds the app's state, effects, and handlers, and renders the shell (header,
sub-tabs, tab bar) plus the overlays (sheets). Each screen lives in `src/screens/` and gets what it
needs as typed props. Logic that can be tested without a screen lives in `src/lib/` (about 70
modules, each with a test file). Moving state into per-domain hooks is the next refactor (stage B).

**Navigation.** Bottom tabs: **Today · Trends · 📷 · Weigh in · Plan**. The avatar opens Profile,
Food bank, Shopping lists, and Settings. Adding things happens in bottom sheets (add food, scan,
quick calories, add workout, Gus suggests, repeat a meal, weigh-in).

**Key behaviours**

- **Local days.** "Today" and every log/plan date use the phone's calendar day (`lib/dates.ts`),
  never UTC.
- **Service worker** caches only the app shell and content-hashed files, never `/api`.
- **Auto-update.** iOS resumes Home Screen apps from memory, so on returning to the app (and hourly)
  it compares its running script hash with the one in a fresh `index.html` and reloads, but only on
  Today or Trends with nothing open or being typed (`lib/app-update.ts`).
- **Offline ticks.** Shopping-list ticks made without signal are kept in `localStorage` and retried
  in the background until saved (`lib/shopping-queue.ts`).
- **Language.** `LanguageProvider` holds English or Spanish (Colombian, "usted"). It follows the
  phone until the owner picks one; the API client sends `Accept-Language: es-CO` so the server
  answers in Spanish too.
- **Theme.** Colours are CSS variables (`theme/palette.ts`), so light/dark switches without
  re-rendering; SVG charts read real values from `usePalette()`.
- **Device features.** Live barcode scanning (zxing WASM, self-hosted), camera photos for labels,
  packages, plates, and fridges, the microphone for "Tell Gus what you have", and Web Push.

---

## 5. Backend

**Request path.** Tailscale Serve terminates TLS and adds `Tailscale-User-Login`. Uvicorn listens
on `127.0.0.1` only (one worker, `--no-proxy-headers`). The session dependency trusts the header
only on loopback and only for `OWNER_EMAIL`. Every write must carry `X-Relish-Request: 1` and must
not be cross-site. Routes validate input with Pydantic, call a service, and return typed models.

**Layers**

- `routes/` — HTTP only. Errors are `HTTPException`s with English text; a global handler translates
  them with `i18n.translate()` when the app asked for Spanish.
- `services/` — the product logic: Gus (`meal_suggest`, `meal_planner`), portions and counted
  foods (`portions`), scans (`vision`, `package_match`, `plate_match`), the food bank, workouts
  (`manual_workout`, `garmin_sync`, `workout_import`), reminders and Web Push, transcription.
- `services/calculations/` — targets and macros (see `docs/CALCULATION_STRATEGY.md`).
- `integrations/` — outbound clients for USDA, Open Food Facts, Garmin.
- `repositories/sqlite/` — `SQLiteRepository` composes 12 mixins (`users`, `goals`, `foods`,
  `food_logs`, `meal_plans`, `recipes`, `exercise`, `integrations`, `ingestion`, `water`,
  `notifications`, `shopping`) on `SQLiteRepositoryBase` (connection, re-entrant lock, durability
  pragmas, migrations, seeding). A test checks that every connection use holds the lock, and
  another refuses a method defined in two mixins.

**Background tasks** (started in the app's lifespan): Garmin sync every 30 minutes (when a key is
set) and the reminder check every minute (when VAPID keys are set).

---

## 6. Data model

SQLite, one file, 36+ tables. The main groups:

| Area | Tables (main) | Notes |
|---|---|---|
| People | `users`, `user_profiles`, `user_goals`, `weight_entries` | Profile holds body details, targets, preferences (meal balance, water goal, language, workout share) |
| Foods | `food_catalog`, `user_food_bank`, `saved_favorites` | Catalog of USDA / Open Food Facts / label / custom foods with serving weight and portions; the bank ranks usual foods |
| Logging | `food_logs`, `food_log_entries`, `water_entries` | Entries carry meal slot and counted-food labels |
| Workouts | `exercise_entries`, `exercise_source_records`, planned workout tables | Imported records kept as received; Relish's interpretation stored alongside |
| Planning | `meal_plan_days`, `meal_plan_slots`, `meal_prep_tasks`, `shopping_lists`, `shopping_list_items` | Plans from Gus or copied meals; shopping lists ticked off in store |
| Recipes | `recipes`, `recipe_steps`, `recipe_ingredients`, `recipe_assets`, `meal_templates` | |
| Scans | `ingestion_jobs`, `ingestion_outputs` | Every scan is reviewed before it becomes a food |
| Integrations | `integration_sync_state`, `push_subscriptions`, `reminders` | |

Migrations (`backend/app/db/migrations`) are forward-only and run at startup inside per-migration
transactions, after a snapshot of the database file.

---

## 7. Gus, the AI coach

**Principle: the AI chooses, Relish calculates.**

1. Relish works out the meal's budget: its share of the day (the owner's meal balance), capped by
   what is left today (allowance with workouts, minus eaten, minus meals planned for later).
   Workout days grow the macro targets by the same rules as setup.
2. Gus is asked for foods only (names, rough grams, an English `usda_query`, counted units). The
   prompt carries diet, nutrition style, allergies, cooking time, foods to use, and the budget —
   never name, email, or body details.
3. Each ingredient is resolved: the owner's food bank first, then USDA generic foods, then all of
   USDA, then a simpler name; safe matching rejects the wrong state or product (cooked vs raw,
   breaded, deli, fried) unless asked for.
4. Relish fits the portions to the budget (calories, then protein), keeps counted foods whole
   ("2 large eggs") using USDA household measures, and only offers complete meals.

Modes: let Gus choose; a photo of the fridge or pantry (only foods seen, plus basics); **Tell Gus
what you have** by voice or text (only foods listed, any subset, plus basics); Create a Meal Plan
(per meal type, step by step, then a saved shopping list). In Spanish, Gus writes names, reasons,
and prep in Colombian Spanish while lookups stay in English.

**Scanning.** One vision call decides what the camera sees (nutrition label, package front,
plate, unreadable) and reads it. Labels become reviewable foods; package fronts are matched to
Open Food Facts / USDA by name; plates are split into foods with USDA nutrition per item.

---

## 8. Calculations (summary)

- **Targets:** Mifflin-St Jeor BMR × activity level = maintenance; the goal and pace set a daily
  deficit or surplus, with a recommended floor (warned, never forced).
- **Macros:** protein per kg body weight; fat as a share of calories with a per-kg floor; carbs
  get the rest. Workout days: protein stays, fat grows by its share of the extra, carbs take the
  rest.
- **Workouts:** imported totals have Relish's resting calories removed; hand-entered workouts use
  (MET − 1) × kg × hours. A configurable share (default 75%) is added to the day's allowance.
- **Trends:** an exponentially smoothed weight trend, a projection against the planned pace,
  daily allowance bars, macro bars, and water.

Details: `docs/CALCULATION_STRATEGY.md`.

---

## 9. Security and privacy

- Single owner; identity from Tailscale; no passwords; email sign-up only in local development.
- Startup refuses unsafe combinations (production without Tailscale auth, dev auto-login in
  production, missing owner email).
- Secrets live in `/etc/relish/relish.env` (root only, mode 600), loaded by systemd; never in git.
- API responses are `no-store`; every response is `nosniff`, `no-referrer`, frame-denied.
- What leaves the server: meal preferences, ingredient lists, photos, and voice clips to OpenAI;
  barcodes and food names to Open Food Facts / USDA; encrypted reminder text to Apple's push
  service; the owner's Garmin data is only pulled. Push endpoints are allow-listed to known push
  services.

---

## 10. Deploy and operations

`scripts/deploy.sh` (from `main`, clean tree): run backend and frontend tests → build the web app
→ rsync to the VM → keep the previous release → `pip install -e` → restart (the service snapshots
the database on start) → health check → **automatic rollback** if the check fails. After a
successful deploy `main` is pushed to GitHub.

- **Backups:** a snapshot before each start, a nightly backup timer, and copies in a private
  Google Cloud Storage bucket (restore drill done).
- **Updates on the phone** arrive by the auto-update check described above.
- **Logs:** `journalctl -u relish`; refused pushes log the push service's reason.

---

## 11. Quality and process

- Backend: `pytest` (≈460 tests). Frontend: `npm run check` (TypeScript, also with
  `--noUnusedLocals`), `npm test` (Vitest, ≈300 tests), `npm run build:web`.
- Work happens on `feature/*`, `fix/*`, `chore/*`, `docs/*` branches, merged `--no-ff` into `main`,
  deployed, and pushed. Larger changes get an independent review before merging.
- Every user-visible change updates `CHANGELOG.md`; direction changes update
  `docs/DEPLOYMENT_ROADMAP.md`; calculation changes update `docs/CALCULATION_STRATEGY.md`.

---

## 12. Known limits and next steps

- iOS web-app limits: permission prompts can repeat after relaunch; no haptics; Safari names the
  site in prompts. A native App Store build would lift these.
- `App.tsx` still owns most state (stage B: per-domain hooks).
- Roadmap highlights: edit a saved workout, Gus coaching check-ins through notifications, adaptive
  expenditure, nutrition style shaping macros. See `docs/DEPLOYMENT_ROADMAP.md`.
