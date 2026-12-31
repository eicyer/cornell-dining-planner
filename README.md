# Cornell Dining

A food diary for Cornell's all-you-care-to-eat dining halls. Students log what they ate from today's real menus in a couple of taps, and see it against a daily calorie and macro budget. Suggested plates (Crafted Meals) are a secondary feature.

- `CONTEXT.md`: domain vocabulary
- `docs/adr/`: architecture and product decisions, indexed in `docs/adr/README.md`
- `frontend/Design.md`: the Editorial design system

## Local dev setup

Copy `.env.example` to `.env.local` (root) and fill in real values — that file documents every var the backend reads, including which ones are required before `ENVIRONMENT=production` will boot (see `backend/app/core/config.py`).

Ports are non-default on this machine because 5432 and 8000 are already taken by another project (`nabiz-kargo-db-1`, OrbStack) — don't reuse those.

### Backend (FastAPI)

```bash
docker compose up -d              # Postgres on localhost:5433
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head               # create/update schema
uvicorn app.main:app --port 8001 --reload
curl http://localhost:8001/health
```

To pull real menu data (10 AYCE dining halls only, see `docs/adr/0005-eatery-scope.md`) and enrich it with nutrition/diet data (USDA + Claude, see `docs/adr/0001`/`0002`), run in order:

```bash
python -m app.jobs.scrape_menus     # raw menus into Postgres
python -m app.jobs.enrich_items     # USDA + LLM enrichment, only for items not already cached
python -m app.jobs.craft_daily_meals # precompute Crafted Meals for onboarded users
curl http://localhost:8001/menus/today | python3 -m json.tool
```

All three are idempotent, so they are safe to re-run daily. `scripts/daily_refresh.sh` runs them in order; its header has the launchd install steps, and output goes to `logs/`. `enrich_items` needs `ANTHROPIC_API_KEY` and `USDA_API_KEY` set in `.env.local`. Note: USDA's free-tier API is occasionally flaky (transient 400s) — the client retries and falls back to LLM-only estimation automatically, so this shouldn't block the pipeline.

Google OAuth requires filling in `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` in `.env.local` — create credentials at https://console.cloud.google.com/apis/credentials (OAuth client, type "Web application", redirect URI `http://localhost:8001/auth/callback`). Without them, `/auth/login` will fail but the rest of the API still works. After login, the callback redirects to `FRONTEND_URL` (defaults to the Expo web dev server).

**Testing auth-required endpoints (`/preferences`, `/menus/today/crafted`) without real OAuth credentials**: use `TestClient` with a dependency override instead of going through a real login —

```python
from fastapi.testclient import TestClient
from app.main import app
from app.core.deps import get_current_user
from app.db.models import User
from app.db.session import SessionLocal

db = SessionLocal()
test_user = db.query(User).filter(User.google_sub == 'local-test').one_or_none()
if test_user is None:
    test_user = User(google_sub='local-test', email='local-test@example.com')
    db.add(test_user)
    db.commit()
app.dependency_overrides[get_current_user] = lambda: test_user
client = TestClient(app, base_url='http://localhost')
print(client.get('/preferences').status_code)  # 404 until this user saves preferences
```

### Frontend (Expo / React Native / React Native Web)

Needs Node 22.13+ (Expo SDK 58 requires it — `frontend/.nvmrc` pins this):

```bash
cd frontend
nvm use               # picks up .nvmrc
npm run web            # desktop, in browser — fetches from http://localhost:8001
npm run ios            # requires Xcode + iOS simulator; set EXPO_PUBLIC_API_BASE to your LAN IP first (frontend/.env.example)
```

The backend must be running with CORS enabled for `http://localhost:8081` (already configured in `app/main.py`) for the web app to fetch menus.

## What's in the app

| Tab | What it does | Backend | Decided in |
|---|---|---|---|
| Diary (home) | Four Meal Sections, Goal − Food + Exercise = Remaining, Add Food, Quick Add, Exercise, Logging Streak | `logged_meals.py`, `quick_add.py`, `exercise.py` | 0023–0025, 0030, 0032, 0034 |
| Menus | Today's halls, each with a suggested Crafted Meal; full menu and hand-built plate per hall | `menus.py`, `crafted_meals.py` | 0003, 0012, 0019, 0027 |
| Progress | Weigh-ins, week trend, consistency | `weight.py` | 0026 |
| More | Preferences & goals, two taste surveys, log out | `preferences.py` | 0011, 0020, 0031 |

New users go through a two-step Setup first (0031). There is also a single-operator `/admin` panel for correcting nutrition, portion units and the Common Food catalog, plus aggregate metrics at `/admin/api/metrics` (0016, 0020, 0022, 0028).

The backlog is in GitHub issues. #49 is the map for the tracking-first pivot.

## Deploying

Production is the Expo web build on Vercel, which proxies the API paths in `frontend/vercel.json` to the backend on Railway so both share one origin. **A new top-level API path needs a rewrite there**, or it works locally and fails in production. Merging to `main` deploys both, and Railway runs `alembic upgrade head` before each deploy. A second Railway service refreshes menus twice a day with `backend/scripts/refresh_production_menus.sh` (`docs/adr/0021`).

`backend/Dockerfile` builds the API as a non-root container (`docker build -t cornell-dining-backend backend`); every secret (`SESSION_SECRET`, `DATABASE_URL`, `GOOGLE_CLIENT_ID`/`SECRET`, `ANTHROPIC_API_KEY`, `USDA_API_KEY`, `CORS_ALLOWED_ORIGINS`, `ALLOWED_HOSTS`, `ENVIRONMENT=production`) is set at the hosting platform's env-var UI, never baked into the image — `.env.example` is the checklist. When setting up a new environment:

1. Keep the frontend and API on one origin (the Vercel proxy, with `OAUTH_REDIRECT_BASE_URL` set to the public URL) so `SameSite=Lax` session cookies work. See `docs/adr/0018-session-cookie-and-csrf-hardening.md`.
2. Confirm HTTPS termination in front of the backend, and that `Set-Cookie` on `/auth/callback` actually carries `Secure` against the real prod URL (it's gated on `ENVIRONMENT=production`, see `app/main.py`).
3. Confirm the backend tests and `pip-audit`/`npm audit` are green in CI (`.github/workflows/ci.yml`) on the deploy branch.
4. Update the Google OAuth app's authorized redirect URI from `http://localhost:8001/auth/callback` to the production callback URL.

**Security hardening** (`docs/adr/0018-session-cookie-and-csrf-hardening.md`): fail-fast production config, session-cookie/CSRF hardening, env-driven CORS + `TrustedHostMiddleware`, CSP/security-headers middleware (nonce-based, no `unsafe-inline`), rate limiting on the OAuth and LLM-backed routes (plus a per-user daily cap on forced crafted-meal rebuilds — `app.routers.crafted_meals.MAX_BUILDS_PER_DAY`), bounded LLM-tag output, self-service account deletion (`DELETE /auth/me`), a `backend/tests/security/` regression suite, Dependabot, and a hash-pinned backend lockfile (`backend/requirements.in` → `requirements.txt`). One known, accepted-risk gap remains, documented rather than silently left: `frontend/package-lock.json` carries 12 `npm audit` findings (0 critical, as of 2026-12-31) confined to Expo/Metro's build tooling (image parsing, dev-server deps), whose only fixes are a semver-major Expo/React Native downgrade — left for Dependabot to propose as a reviewed PR rather than force-applied here. (`starlette`'s CVEs, previously the other accepted-risk gap here, were resolved by the `fastapi==0.141.1` upgrade — see `backend/requirements.in`.)
