# Relish

A private nutrition and exercise tracker, with **Gus the Gherkin** as its mascot and AI coach.
Relish runs as an installable web app on the owner's iPhone and talks to one small server on the
owner's private Tailscale network.

**Start here:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) explains how it is built and why.
There is also an interactive version, [docs/architecture.html](docs/architecture.html), and a
printable [docs/architecture.pdf](docs/architecture.pdf).

## What it does

- **Today:** calories left (with workouts added back by a chosen share), macro rings that grow on
  workout days, water, workouts, and meals grouped as breakfast, lunch, dinner, and snack.
  Planned meals tick off with one tap; logged foods can be edited by weight.
- **Adding food:** live barcode scanning, photos of nutrition labels, package fronts, or a plate,
  food search with your usual foods first, quick calories, and repeating a recent meal.
- **Gus:** suggests meals sized to what's left today ("let Gus choose", a photo of the fridge, or
  "Tell Gus what you have" by voice), builds multi-day meal plans with a shopping list you can tick
  off in the store, and counts foods like eggs as whole items.
- **Workouts:** Garmin sync, or add one by hand with a MET estimate or your watch's number.
- **Trends:** weight trend with a projection to your goal, daily calorie and macro bars, water,
  and history.
- **Plan:** meal plans (Create a Meal Plan), meal prep, and planned workouts.
- **Reminders:** water reminders as phone notifications.
- **Languages:** English and Spanish (Colombian, "usted"), including Gus and server messages.

## Stack

- **App:** Expo SDK 54 / React Native Web, TypeScript, served as an installable web app (PWA) with
  a service worker.
- **Server:** Python FastAPI on a Google Cloud e2-micro VM, behind Tailscale Serve (no public
  ports). SQLite in WAL mode with numbered SQL migrations applied at startup.
- **Sign-in:** single owner. Production trusts Tailscale's identity header for `OWNER_EMAIL`
  (`AUTH_MODE=tailscale`); local development uses email sessions or `DEV_AUTO_LOGIN`.
- **Outside services:**
  - OpenAI (`OPENAI_API_KEY`): Gus's text, image reading (`VISION_MODEL`, default `gpt-6-luna`), and
    speech-to-text for "Tell Gus what you have" (`TRANSCRIBE_MODEL`, default `gpt-transcribe`; the
    recording is not stored). Prompts never include name, email, or body details.
  - USDA FoodData Central (`USDA_API_KEY`): nutrition for generic and branded foods.
  - Open Food Facts (no key; ODbL data, attributed in the app): barcode and product lookups. Only
    the barcode or product name is sent.
  - Garmin Connect personal API (`GARMIN_PERSONAL_API_KEY`): the owner's own activities, pulled
    every 30 minutes (`GARMIN_BACKGROUND_SYNC`).
  - Web Push (`VAPID_PRIVATE_KEY`, `VAPID_PUBLIC_KEY`, optional `VAPID_SUBJECT`): reminder
    notifications, encrypted for the phone and delivered by its push service (Apple's for an
    iPhone). Make the keys once with `python -m scripts.generate_vapid_keys`. The contact sent to
    push services is generic (`mailto:relish@example.com`), never personal; Apple refuses reserved
    `.invalid` domains. `REMINDERS_BACKGROUND=false` turns off the minute-by-minute check.
  - Google Cloud Storage: off-machine database backups.

## Development

Backend (from the repo root):

```
conda activate svelte
pip install -e ".[dev]"
python -m backend.app.db.bootstrap --reset --seed-dev
scripts/dev-backend.sh        # http://localhost:8000/api/health
pytest
```

Frontend (from `frontend/`):

```
npm install
npm run web                   # browser preview
npm run check                 # TypeScript (also: npm run check -- --noUnusedLocals)
npm test                      # Vitest
npm run build:web             # production web build in frontend/dist
```

Copy `.env.example` to `.env` at the repo root and set the keys you need. Environment variables
and setup details: [docs/PROJECT_SETUP.md](docs/PROJECT_SETUP.md). Use the npm scripts rather than
bare `npx`, which can install packages without asking.

## Deploying

`RELISH_DEPLOY_TARGET=<user>@relish scripts/deploy.sh` from a clean `main`: runs the tests, builds
the web app, copies it to the VM, installs, restarts, health-checks, and rolls back automatically
if the check fails. Server setup, systemd units, secrets, and backups:
[docs/DEPLOY.md](docs/DEPLOY.md).

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — architecture and design choices (also
  [interactive HTML](docs/architecture.html) and [PDF](docs/architecture.pdf))
- [docs/PROJECT_SETUP.md](docs/PROJECT_SETUP.md) — environment, variables, local setup
- [docs/DEPLOY.md](docs/DEPLOY.md) — server, Tailscale, systemd, backups
- [docs/CALCULATION_STRATEGY.md](docs/CALCULATION_STRATEGY.md) — targets, macros, workouts
- [docs/DEPLOYMENT_ROADMAP.md](docs/DEPLOYMENT_ROADMAP.md) — roadmap and follow-ups
- [CHANGELOG.md](CHANGELOG.md) — what changed
- `AGENTS.md` — engineering process for contributors and agents

## Limits

- iOS web-app rules apply: camera and microphone permission may be asked again after a relaunch,
  and there are no haptics. A native App Store build would lift these.
- Single owner by design.
