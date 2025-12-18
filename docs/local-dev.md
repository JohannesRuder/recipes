# Local development (Windows + VS Code)

Kurz: entwickle backend (Django) und frontend (Vue 3) lokal in zwei Terminals. Nutze `.env` für Konfiguration.

1. Voraussetzungen

- Python 3.11+ (3.13 is OK)
- Node 18+ and npm or Yarn
- VS Code (Python extension recommended)

2. Erste Schritte (PowerShell)

```powershell
# im Projekt-Root
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

3. .env einrichten

- Kopiere `.env.example` nach `.env` und passe `SECRET_KEY` (generieren: `python -c "import secrets; print(secrets.token_urlsafe(50))"`) und `ALLOWED_HOSTS` an.

4. Frontend (hot reload während der Entwicklung)
   In einem separaten Terminal:

```powershell
# im Projekt-Root
cd vue3
# npm (oder yarn) install
npm ci
npm run dev
# oder mit yarn
# yarn install --force
# yarn dev
```

Der Vite dev server läuft standardmäßig auf `http://localhost:5173` und django-vite wird automatisch HMR erkennen.

5. Backend starten

```powershell
# im Projekt-Root (venv aktiv)
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 0.0.0.0:8000
```

6. Zugriff

- Öffne http://localhost:8000 — die Frontend-Assets werden entweder vom Vite dev server (HMR) oder aus `cookbook/static/vue3/` geliefert.

7. Nützliche VS Code Tasks / Launch

- In VS Code: Run Task -> "Run Dev Server (PowerShell)" startet Django
- Run Task -> "Yarn Dev" startet den Vue dev server
- Debug: Wähle "Python Debugger: Django" zum Starten mit Debugger (env aus `.env` wird geladen)

---

## Docker development (recommended if your local Python / npm are problematic)

We provide a Docker Compose file `docker-compose.dev.yml` that runs Postgres, the Django backend and the Vite frontend. It mounts your source tree into the containers so code changes are visible instantly.

Start the full dev stack:

```powershell
# from project root
docker compose -f docker-compose.dev.yml up --build
```

Stop and remove volumes:

```powershell
docker compose -f docker-compose.dev.yml down -v
```

The Django backend will be available on `http://localhost:8000` and the Vite dev server on `http://localhost:5173`.

Notes:

- The `web` container runs `python manage.py migrate` on startup so the DB schema is ready automatically.
- If you change Python requirements, rebuild the `web` image with `docker compose -f docker-compose.dev.yml up --build --no-deps web`.
- If Postgres data needs resetting, remove the named volume with `docker compose -f docker-compose.dev.yml down -v`.

### Troubleshooting Docker
- If `docker compose up` fails with server or API errors (500), verify Docker Desktop / Docker Engine is running.
- Check Docker daemon status: `docker info` — it should print Server details without errors.
- If the Server/API returns 500, try `docker context use default`, restart Docker Desktop (or the Docker Windows service), and re-run `docker compose -f docker-compose.dev.yml up --build`.
- If pulling images fails due to network or registry issues, try `docker pull node:18` and `docker pull postgres:15` to get detailed errors.

Tipps:

- Für produktive Builds: `npm run build` (im `vue3` Ordner) und `python manage.py collectstatic --noinput`.
- Bei Problemen mit Abhängigkeiten (C-Bibliotheken): prüfe die Dockerfile oder installiere die benötigten Devlibs (z.B. for Pillow, lxml).

Wenn du willst, kann ich jetzt die `README.md` aktualisieren oder ein PowerShell Startskript anlegen, das alle Schritte ausführt.
