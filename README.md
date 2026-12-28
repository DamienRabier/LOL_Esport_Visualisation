# 🎮 LoL Esport — Debrief & Scouting

Pull League of Legends esports data from the [Leaguepedia](https://lol.fandom.com)
Cargo API (plus [Oracle's Elixir](https://oracleselixir.com) advanced stats),
store it in PostgreSQL, and explore it in an interactive **React** web app built
for **post-game debriefs** and **opponent scouting**.

```
Leaguepedia Cargo API ─┐
                       ├─► pandas ─► PostgreSQL ─► FastAPI ─► React SPA
Oracle's Elixir CSVs ──┘            (src/db)      (backend/)  (frontend/)
       (src/api, src/oracleselixir)        shared query layer: src/dashboard/
```

The app is a **React single-page app** (Vite + Recharts + a three.js landing
scene) talking to a **FastAPI** backend that wraps a shared Python query layer.
A legacy Streamlit version (`app.py`) is kept from the earlier iteration.

**Contents:** [Features](#features) · [Quick start](#quick-start) ·
[First-time setup](#first-time-setup) · [Loading data](#loading-data) ·
[Project layout](#project-layout) · [Notes](#notes) · [Roadmap](#roadmap)

---

## Features

- **📊 Overview** — tournament KPIs, most-picked and most-banned champions.
- **🎮 Games** — browse games; open any one for its full player scoreboard,
  team objectives, bans and picks.
- **🛡️ Teams** — a win-rate leaderboard, and a per-team scouting page (record,
  blue/red side win-rates, objective control, champion pool and bans).
- **🧍 Players** — a leaderboard, and a per-player page (KDA, win rate, champion
  pool, game log).
- **🚫 Draft** — pick / ban tables.
- **📈 Early-game trends** — Oracle's Elixir gold/xp/cs diffs at 10/15/20/25 min
  power trend charts and diff bars on the team and player pages.
- **➕ In-app ingestion** — load tournaments straight from the app, no command
  line required (works even on an empty database).
- **🔄 Auto-refresh** — on launch the backend refreshes a set of *tracked
  leagues* (LCK, LEC, LCS, LTA, LCP, CBLOL, First Stand, MSI, EWC, Worlds…) for
  the current year, in the background.
- **Win/loss & ban-rate bars** — champion charts show a green/red win-loss split
  and a ban-rate bar, with percentages on each segment.
- **Idempotent loads** — natural keys + `ON CONFLICT` upserts, so re-ingesting a
  tournament updates rows instead of duplicating them.

---

## Quick start

The app has **two processes** — the API and the web frontend. Run each in its
own terminal from the project root.

**1. Backend (FastAPI)** — in a **PowerShell** prompt:

```powershell
.\.venv\Scripts\Activate.ps1
uvicorn backend.main:app --reload --port 8000
```

On launch the backend kicks off a **background refresh of the tracked leagues**
(current year) and checks Oracle's Elixir freshness. Follow progress at
`GET /api/refresh/status`; re-trigger anytime with `POST /api/refresh`.

**2. Frontend (React)** — first time, install deps; then start the dev server:

```powershell
cd frontend
npm install        # first time only
npm run dev        # opens http://localhost:5173
```

Open **http://localhost:5173**. The Vite dev server proxies `/api` to the
backend on :8000.

- If the database is **empty**, the app opens on a welcome screen with the
  **➕ Add data** panel — load a tournament to unlock the other views.
- Otherwise, pick a tournament in the **sidebar** and browse the pages above.

> **Note (PowerShell):** if `Activate.ps1` is blocked by an execution-policy
> error, run once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. And
> `npm` requires **Node.js** on your PATH — open a fresh terminal after
> installing it.

<details>
<summary>Legacy Streamlit dashboard</summary>

The original single-file dashboard still works:

```powershell
.\.venv\Scripts\Activate.ps1
streamlit run app.py     # opens http://localhost:8501
```
</details>

---

## First-time setup

This repo was set up with **Python 3.12** (installed to
`%LOCALAPPDATA%\Programs\Python\Python312`), **PostgreSQL 14+** (service
`postgresql-x64-14`, listening on `localhost:5432`), and **Node.js LTS** (for the
React frontend). The virtualenv lives in `.venv`. To reproduce from scratch:

**1. Install dependencies**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**2. Configure the connection**

```powershell
copy .env.example .env   # then edit .env and set PGPASSWORD to your postgres password
```

**3. Create the database and tables**

`createdb` / `psql` ship with PostgreSQL but may not be on `PATH`, so the full
path is shown below (adjust the version folder to your install).

```powershell
& "C:\Program Files\PostgreSQL\14\bin\createdb.exe" -U postgres lol_esport
python -m src.etl.run init-db
```

**4. Install frontend dependencies**

```powershell
cd frontend
npm install
cd ..
```

**5. (Optional) Authenticate Oracle's Elixir downloads**

Oracle's Elixir CSVs live in a public Google Drive folder with a strict
anonymous download quota. For reliable downloads, authorize once:

```powershell
python -m src.etl.run oe-auth   # one-time Google OAuth consent
```

You're ready — jump to [Quick start](#quick-start) to launch the app.

> **Note (JupyterLab):** the `jupyter` mega-package is intentionally left out of
> `requirements.txt` because its bundled files overflow Windows' 260-char path
> limit. `ipykernel` (included) is enough to run notebooks inside VS Code. For
> classic JupyterLab, enable long paths in an **elevated** PowerShell, then
> `pip install jupyterlab`:
> ```powershell
> Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
>   -Name LongPathsEnabled -Value 1 -Type DWord
> ```

---

## Loading data

### Automatic (tracked leagues)

Every time the backend starts it refreshes the **tracked leagues** for the
current year in the background — so the major competitions stay current without
any action. Finished tournaments that are already loaded are skipped. Trigger it
by hand with `POST /api/refresh`; watch it with `GET /api/refresh/status`. The
tracked list lives in `src/etl/tracked.py`.

### From the app (recommended for one-offs)

Open the **➕ Add data** page. You can:

- **⚡ Load recent** — fetch the last few years of tournaments in one request,
  then filter by region / year and search for the one you want.
- **Type the name manually** — enter the exact Leaguepedia name (e.g.
  `MSI 2026`) for very new tournaments.

This works even when the database is empty.

> **⚠️ Leaguepedia credentials.** Anonymous access is heavily rate-limited, so
> add bot credentials to `.env` (`LEAGUEPEDIA_USERNAME` / `LEAGUEPEDIA_PASSWORD`).
> Create a bot password at
> [Special:BotPasswords](https://lol.fandom.com/wiki/Special:BotPasswords);
> the username must look like `YourFandomName@botlabel`.
> **Bot passwords expire / can be revoked** — if the refresh fails with
> *"The supplied credentials could not be authenticated"*, regenerate the bot
> password and update `.env`. Leaving the fields empty falls back to (slow)
> anonymous access.

### From the command line (advanced)

```powershell
# Ingest a tournament (metadata + games + players)
python -m src.etl.run tournament "MSI 2026"

# Ingest a team's entire game history (scouting)
python -m src.etl.run team "G2 Esports"

# Refresh reference tables
python -m src.etl.run leagues
python -m src.etl.run current-leagues

# Oracle's Elixir advanced stats for a year (gold/xp/cs diffs at 10/15/20/25, etc.)
python -m src.etl.run oe 2026          # add --force to re-download a cached year

# One-time Google OAuth consent for authenticated OE downloads
python -m src.etl.run oe-auth
```

### Using the client directly (e.g. in a notebook)

```python
from src.api import LeaguepediaClient

api = LeaguepediaClient()
games   = api.games_for_team("T1")              # full history, all pages
players = api.players_for_tournament("MSI 2026")
champs  = players.groupby("Champion").size().sort_values(ascending=False)
```

---

## Project layout

| Path | Purpose |
|------|---------|
| `config.py` | Loads settings from `.env` (DB credentials, optional Leaguepedia login). |
| `src/api/leaguepedia.py` | Paginated, parametrized Cargo client (auto-retries on rate limits). |
| `src/api/fields.py` | Cargo field lists, declared once. |
| `src/db/schema.sql` | PostgreSQL schema with natural keys + indexes. |
| `src/db/connection.py` | Connections + schema bootstrap. |
| `src/db/loader.py` | Idempotent, type-aware upserts (re-running won't duplicate rows). |
| `src/oracleselixir.py` | Oracle's Elixir loader (Drive download via gdown or Google OAuth). |
| `src/etl/run.py` | CLI: `init-db`, `tournament`, `team`, `leagues`, `current-leagues`, `oe`, `oe-auth`. |
| `src/etl/tracked.py` | Tracked-league definitions + the auto-refresh routine. |
| `src/dashboard/queries.py` | Shared SQL query layer (used by the API & Streamlit). |
| `src/dashboard/oe_queries.py` | Oracle's Elixir early-game queries. |
| `src/dashboard/catalog.py` | Tournament catalog for autocomplete. |
| `backend/main.py` | FastAPI app: query layer + ingestion + refresh, exposed as JSON `/api/*`. |
| `frontend/` | React + Vite + Recharts SPA (the main UI), with a three.js landing scene. |
| `app.py` | Legacy Streamlit dashboard (kept from the earlier iteration). |
| `notebooks/` | Analysis / visualization notebooks (debrief, scouting). |

---

## Notes

**Filtering key.** The app filters on `overviewpage` (the Leaguepedia page id),
not the `tournament` display column: Cargo leaves `ScoreboardPlayers.tournament`
empty, but both tables carry a populated `overviewpage`. The UI maps the friendly
tournament name to its `overviewpage`.

**Oracle's Elixir.** OE publishes one CSV per year in a public Google Drive
folder, refreshed daily. The loader downloads + caches it under
`data/oracleselixir/` and loads it into the `oe_match_data` table (reloading a
year replaces its rows). Drive enforces a per-file quota that can transiently
block anonymous downloads — authorize once with `oe-auth`, retry later, or drop
the CSV into `data/oracleselixir/` manually.

**Tracked leagues.** The auto-refresh resolves the current-year editions of the
leagues in `src/etl/tracked.py` via the catalog, skips finished+loaded ones, and
ingests the rest through the shared idempotent ETL path.

---

## Roadmap

- [ ] Deeper debrief analytics (draft tendencies, head-to-head).
- [ ] More visualization notebooks.
