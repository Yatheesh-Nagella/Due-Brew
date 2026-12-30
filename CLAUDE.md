# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Due and Brew is a self-hosted app for two housemates: a shared grocery/inventory list, plus house bills with email reminders. It runs in Docker on a Raspberry Pi 5, reachable only over Tailscale.

- `docs/SPEC.md` is the owner's spec. Read the relevant section before building or changing a feature.
- `TASKS.md` tracks progress, maps tests to requirements, and has a numbered table of decisions made where the spec was silent or was overridden. Check it before "fixing" a mismatch with the spec, and update it as work lands.
- `DEPLOY.md` covers the Pi.

## Rules from the owner

- Never run commands on the Pi, and never push to the `caddy-config` repo. Changes to Caddy or the systemd timer are delivered as files or instructions for the owner to apply.
- The repo is public: never commit `.env`, credentials, real email addresses or Tailscale logins. Use placeholders in examples and tests.
- Email is the only notification channel. No SMS, WhatsApp or push code paths.
- Never fall back to a default user when the identity header is missing in production.
- Work milestone by milestone, finishing one's acceptance criteria with tests passing before starting the next.
- Where the spec is silent, follow the recipe-box repo's patterns. When one of the spec's open decisions blocks you, ask the owner instead of guessing.
- Prefer boring, well-known libraries, and ask before adding any service or container beyond `web`, `api`, `notifier` and `db`.

## Commands

Everything runs in Docker, from the repo root in Git Bash. Don't use `npm run ...` on the Windows host: the `&` in the folder name breaks it.

```bash
bash scripts/test-backend.sh                  # ruff check + format check + pytest (Python 3.12, throwaway Postgres 16)
bash scripts/test-backend.sh tests/test_notifier.py             # one file; extra args go to pytest
bash scripts/test-backend.sh tests/test_health.py::test_health_reports_heartbeat_age   # one test
FIX=1 bash scripts/test-backend.sh            # ruff format + autofix first
bash scripts/test-frontend.sh                 # oxlint, tsc, production build (there are no component tests)
bash scripts/run-local.sh                     # app at http://localhost:8080/due-brew/ as Alice; rerun after code changes
bash scripts/run-local.sh --as bob            # also: logs | stop | reset (reset deletes local data)
bash scripts/e2e-local.sh                     # smoke test of the full stack behind Caddy; KEEP=1 leaves it on :8088
```

- Extra pytest args are re-split by the shell, so `-k "a and b"` doesn't work; use a single `-k` word or a test path.
- Local email lands in Mailpit at http://localhost:8025. If the gitignored `ops/local/smtp.env` exists, `run-local.sh` sends **real** email and stops the notifier.
- CI (`.github/workflows/ci.yml`) also shellchecks `deploy/` and `scripts/`, runs `deploy/test/test_deploy.sh` (Linux only), and builds the images for arm64. The Pi deploys `main` only after every check passes, polling every 6 hours (not the spec's 5 minutes).

## Architecture

**Request path.** `tailscale serve` → Caddy → `due-brew-api:8000` or `due-brew-web:80`. Caddy **strips `/due-brew`**, so FastAPI routes live at `/api/*` and nginx serves the SPA at `/`. The prefix exists only in uvicorn's `--root-path`, Vite's build `base`, and what the frontend derives from `import.meta.env.BASE_URL`. The local scripts mount the same `ops/caddy/due-brew.caddy` snippet the Pi uses.

**Backend (`backend/due_brew`).** One package and image; `api` and `notifier` differ only by command. The api container runs migrations, then the insert-only `SEED_USERS` seed, then uvicorn; the notifier waits for it to be healthy.

- `identity.py` is the only code that reads identity headers. Missing login is 401, unknown is 403. `test_routes_require_identity.py` fails for any new route without `get_current_user` (only `/api/health` is exempt).
- `clock.py` is the only place that reads the time. Use `clock.now()` / `clock.today()`, never `datetime.now()`, or `NOW_OVERRIDE` and the TZ rules break.
- `config.py` caches settings with `lru_cache`. An unset `APP_ENV` counts as production.
- `recurrence.py` (due dates) and `notifier/planner.py` (which emails are owed) are pure logic with no database. Put rule changes there.
- `bills.sync_occurrences` reconciles `bill_occurrences` with a bill's schedule: it adds missing rows and deletes unpaid ones the schedule no longer has, never paid ones. It runs on bill save, when bills are listed, and on each tick. A NULL occurrence `amount` means "use the bill's amount".

**Notifier.** `tick.py` orchestrates: sync occurrences → `plan()` → claim → `dispatch.deliver`. In `dispatch.py`, every email is first a committed `notification_log` row; partial unique indexes plus `ON CONFLICT DO NOTHING` decide who owns a send, and stale or failed rows are re-claimed with an atomic `UPDATE ... RETURNING`. Reminder and overdue rows carried by a digest point to it through `digest_id` and share its outcome, so the reclaim queries exclude them. Beyond the spec, `kind` also includes `overdue` and `test`.

**Frontend (`frontend/src`).** `api.ts` holds all fetch calls and hand-written response types, so keep it in step with `schemas.py`. Pages load data with `useLoad` and call `reload()` after a mutation; there is no state library. `App.tsx` renders routes only once `useMe` has identified the housemate.

## Migrations and tests

- Migrations are numbered by hand (`0005_...`, `revision = "0005"`). `test_migrations.py` fails if the models and migrations differ.
- Tests build the schema with Alembic and truncate every table after each test, so don't rely on the seeded categories. The suite refuses a database whose name doesn't end in `_test`.
- Act as a housemate with the `as_user(alice)` fixture, and set environment variables with the `env(...)` fixture, which also clears the settings cache.
