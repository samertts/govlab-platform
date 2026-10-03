# GovLab Platform - Desktop Productionization Layer

This repository keeps the existing TypeScript/React/Express architecture intact and adds a **non-destructive Windows desktop production layer**.

## What was added
- Python desktop bootstrap entrypoint: `main.py`
- Resilience modules under `app/` (logging, recovery, validation, compatibility, diagnostics, SQLite bootstrap)
- Storage structure under `storage/`
- PyInstaller-compatible dependency manifest: `requirements.txt`
- Inno Setup installer script: `installer/setup.iss`
- GitHub Actions build workflow: `.github/workflows/build.yml`
- Basic smoke test: `tests/test_startup.py`

## Build locally (Windows)
1. `py -3.11 -m venv .venv`
2. `.venv\Scripts\activate`
3. `pip install -r requirements.txt`
4. `pyinstaller --noconfirm --clean --onefile --windowed --name Application main.py`
5. `iscc installer/setup.iss`

Artifacts:
- `dist/Application.exe`
- `installer/Output/ApplicationSetup.exe`

## Compatibility promise
The existing backend/frontend modules are not replaced. The new layer validates their presence and records diagnostics in `storage/logs/startup_diagnostics.json`.

## Run the web platform locally

1. Copy `.env.example` to `.env` and replace every placeholder with local-only values.
2. Start PostgreSQL and create the database named by `DATABASE_URL`.
3. Apply the development schema with `npm run db:push`.
4. Run `npm run dev` for development or `npm run build && npm start` for production mode.

The endpoints have separate meanings:

- `GET /api/healthz` is a liveness check: the Node process is responding.
- `GET /api/readyz` is a readiness check: required configuration is present and PostgreSQL answers `SELECT 1`.

Docker and Compose use `/api/readyz` so a container is not marked healthy while its database is unavailable. The readiness response never returns secret values. Use synthetic credentials and synthetic data for local/demo work; do not place real provider tokens or PHI in `.env`, logs, fixtures, or commits.
