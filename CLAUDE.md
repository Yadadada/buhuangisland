# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This repo contains two distinct, loosely coupled parts:

- **WeChat Mini Program** (root): WXML/WXSS/JS pages under `pages/`, app shell at `app.js` / `app.json`, shared assets in `images/`, and the `glass-easel` component framework. AppID `wxa64525495cf75f64` is set in `project.config.json`.
- **`backend/`**: A FastAPI + SQLAlchemy + MySQL backend (`Habit Growth API`) that serves the mini program. It is self-contained — its own `.gitignore`, `.env.example`, `requirements.txt`, and `docker-compose.yml`.

The mini program does not yet wire up the backend (see `app.js` — the `wx.login` callback is a stub). When connecting them, the API base is `/api/v1` and the auth scheme is `Authorization: Bearer <JWT>`.

## Backend (FastAPI) commands

All commands run from `backend/`.

```bash
# 1. Start MySQL 8 (creates DB habit_app, user habit_user / password habit_password on :3306)
docker compose up -d

# 2. Create venv and install deps
python -m venv .venv
.venv\Scripts\activate          # Windows (this repo)
pip install -r requirements.txt

# 3. Run the API with hot reload
uvicorn app.main:app --reload
# Swagger docs: http://127.0.0.1:8000/docs
```

Configuration is loaded from `backend/.env` via `python-dotenv` (see `backend/app/core/config.py`); copy `.env.example` to `.env` to start. There is no test runner or linter wired up — `requirements.txt` only lists runtime deps.

On startup (`backend/app/main.py` lifespan), the app:
1. Pings MySQL up to 10× (2s sleep) before giving up — relevant when the DB container is still booting.
2. Calls `Base.metadata.create_all` to auto-create tables (so `sql/schema.sql` is for fresh-install / GitHub-restore scenarios, not for migrations).
3. Seeds default growth themes and a hardcoded test user via `store.seed_themes` / `store.seed_test_user`.

There are no migrations (no Alembic). Schema changes require either dropping tables or hand-editing `sql/schema.sql` AND the SQLAlchemy models in `backend/app/models/entities.py` together.

## Backend architecture

The backend is deliberately flat — three concept layers:

- **`app/api.py`** — every route in one file, prefixed `/api/v1`. Routes are thin: they call `store.<method>` and wrap the result in `APIResponse(data=...)` (the `{code, message, data}` envelope all clients expect, defined in `app/schemas.py`). Auth-required routes take `CurrentUser = Annotated[int, Depends(get_current_user_id)]`.
- **`app/store.py`** — `DatabaseStore` singleton (`store`) holds *all* business logic. Both `api.py` and `main.py` (for seeding) call into it. When adding behavior, add a method here, not a new service module.
- **`app/models/entities.py`** — every SQLAlchemy ORM model. `app/models/__init__.py` re-exports them.

Auth flow (see `app/deps.py` + `app/core/security.py`):
- `POST /api/v1/auth/login` accepts `{login_code, nickname, avatar_url}`. The code is **not validated against WeChat** — the user is looked up / created by `nickname`. This means the seeded `测试用户` account is reachable by anyone sending that nickname.
- The returned JWT is HS256-signed with `JWT_SECRET_KEY` and lasts `JWT_EXPIRE_MINUTES` (default 7 days).
- `get_current_user_id` accepts both `Authorization: Bearer <token>` and bare `Authorization: <token>` — keep both code paths working.

Domain model (in `entities.py`): a user has many `Habit`s; each habit has one `HabitSchedule`, many `HabitDayRecord`s (one per day), many `HabitCheckin`s (linked to a day record), many `HabitGrowthLayer`s (one per check-in, the visual "layer" stacked on the island), and one `HabitGrowthState` (denormalized progress summary). `MediaAsset` holds proof images. `GrowthTheme` is the visual theme bound to a habit.

## Mini program architecture

- Pages registered in `app.json`: `pages/index/index`, `pages/logs/logs`, `pages/home/home`. Each page is a 4-file unit (`.js` / `.json` / `.wxml` / `.wxss`).
- `pages/home/home.js` is the load-bearing screen. It builds the 2.5D isometric island by reading a Tiled-format map at `images/Sample1.js` (a `module.exports = { width, layers: [{ data: [...] }] }` object). `tileWidth` / `tileHeight` (256 × 128) and `offsetX` / `offsetY` are tuned to the current sprites — re-tune when swapping art. The "stack a layer when a habit is checked in" mechanic in `completeHabit` works by matching `block.x` to find the column and stepping `y` by `blockThickness` (30) — adjust if seams or overlaps appear.
- `utils/util.js` is the only shared helper (a `formatTime`).
- Use the WeChat DevTools (project loaded via `project.config.json`) to run / preview — no npm or build step.

## Where to find docs

- `backend/README.md` — bootstrap instructions and the test-user shortcut.
- `backend/API_DOCUMENTATION.md` — full request/response shapes for every endpoint, the canonical reference when wiring the mini program to the backend.
- `backend/sql/schema.sql` + `backend/sql/seed.sql` — for restoring a fresh DB outside the auto-create-on-startup path.
