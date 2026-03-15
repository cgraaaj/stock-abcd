# Split: Data Collection vs Analysis/Backtest

## Goal

- **Project A (data_collection):** Fetch market data (Upstox, etc.) and write to TimescaleDB. Runs on a schedule (e.g. cron). No analysis or backtest code.
- **Project B (analysis_backtest):** OI analysis, ranking, Phase 1–3 backtest. Reads data via **TickerFlow API** (and optionally from DB for legacy/analysis paths). No data ingestion.

---

## Why split?

| Benefit | Detail |
|--------|--------|
| **Clear ownership** | One repo = one concern; easier to deploy and permission (e.g. data_collection on a DB host, analysis elsewhere). |
| **Dependencies** | data_collection: Upstox, SQLAlchemy, heavy I/O. analysis_backtest: TickerFlow client, pandas, no direct DB in the main backtest path. |
| **Release cadence** | Deploy collection pipeline and analysis/backtest independently. |
| **Reuse** | analysis_backtest can be used against any TickerFlow instance (different envs/regions). |

## What to watch

- **Single source of truth:** DB is written only by data_collection; TickerFlow (your API) reads from that DB. Keep schema and API contract in sync.
- **Config:** Each project needs its own `.env` (and optionally its own `db_config` in data_collection). Document required vars.
- **No shared code:** After split, no Python imports between the two repos. Contract = **HTTP API (TickerFlow)** + **DB schema** (if analysis ever reads DB directly).

---

## Contract between the two projects

1. **Data flow**  
   data_collection → writes to **TimescaleDB** (options.stock, options.instrument, options.ticker_ts, etc.).  
   TickerFlow API (separate service) reads from that DB and exposes stocks, instruments, ticks, candles.

2. **Analysis/backtest**  
   - Uses **TickerFlow API only** for the main pipeline (Phase 1–3).  
   - Optionally: some analysis code (e.g. `DatabaseService`) may read from the same DB; then Project B needs read-only DB config and the same schema.

3. **Env / config**  
   - **Data collection:** `DB_*`, Upstox (if any), and any ingestion-specific vars.  
   - **Analysis/backtest:** `TICKERFLOW_URL`, `TICKERFLOW_API_KEY`; optionally `DB_*` for read-only.

---

## Current layout (before restructure)

```
cgr-trades/
├── db_config.py              # DB URL (used by data_collection + analysis DB path)
├── .env
├── src/
│   ├── data_collection/      # Upstox → DB scripts
│   ├── analysis/             # Config, models, services, controllers
│   └── backtest/             # Phase 1–3 runners (2025, 2026, utils, archive)
├── python/                   # NSE.json (used by collection?)
├── logs/
└── ...
```

---

## Target layout (after restructure)

So that each side can be copied to its own repo and run standalone:

```
cgr-trades/
├── .env                      # Shared for monorepo; each project gets its own when split
├── db_config.py              # Used by data_collection (and by analysis if DB read needed)
├── data_collection/          # Standalone: can become repo "cgr-data-collection"
│   ├── README.md
│   ├── requirements.txt      # Subset: requests, aiohttp, sqlalchemy, tenacity, ...
│   ├── daily_data_collector.sh
│   ├── opt_stk_data_to_db_upstox.py
│   └── opt_stk_data_to_db_upstox_nosync.py
├── analysis_backtest/        # Standalone: can become repo "cgr-analysis-backtest"
│   ├── README.md
│   ├── requirements.txt      # Subset: pandas, httpx, dotenv, ...
│   └── src/
│       ├── analysis/         # Unchanged package layout
│       └── backtest/         # Unchanged package layout
├── logs/
└── docs/
    └── SPLIT_DESIGN.md       # This file
```

- **data_collection:** Scripts and shell live under `data_collection/`. They resolve `db_config` from the **parent directory** when run from repo root (so monorepo works). When split, copy `db_config.py` (or equivalent) into the new repo and point scripts at it.
- **analysis_backtest:** All of `src/` (analysis + backtest) lives under `analysis_backtest/src/`. From repo root you run with `PYTHONPATH=analysis_backtest python -m src.backtest.2025.run_gradeA_10l ...`. When split, the new repo root is `analysis_backtest/` and you run the same module path from that root.

---

## How to run (monorepo after restructure)

- **Data collection**  
  From repo root:  
  `python data_collection/opt_stk_data_to_db_upstox_nosync.py <date>`  
  (scripts add parent dir to `sys.path` to load `db_config`.)

- **Backtest / analysis**  
  From repo root:  
  `PYTHONPATH=analysis_backtest python -m src.backtest.2025.run_gradeA_10l [results_dir]`  
  Same for `src.backtest.2026.*`, `src.analysis.main`, etc.

---

## Steps to create two separate repos later

1. **Repo 1 – data_collection**  
   - Copy `data_collection/` and `db_config.py` (or merge into a single config module).  
   - Copy `.env.example` with `DB_*` (and any Upstox vars).  
   - Copy `data_collection/requirements.txt`, add a small README with run + cron instructions.  
   - No dependency on `analysis_backtest`.

2. **Repo 2 – analysis_backtest**  
   - Copy `analysis_backtest/` (entire folder).  
   - Copy `.env.example` with `TICKERFLOW_URL`, `TICKERFLOW_API_KEY`; if you keep DB read: `DB_*`.  
   - Copy `analysis_backtest/requirements.txt`, add README with run instructions and env vars.  
   - No dependency on `data_collection`; only on TickerFlow API (and optionally DB).

3. **CI/deploy**  
   - data_collection: run on schedule, ensure DB is reachable.  
   - analysis_backtest: run on demand or on schedule; ensure TickerFlow API is reachable.

---

## Summary

- **Restructure** = move code into `data_collection/` and `analysis_backtest/src/` so boundaries are clear and each tree can become a separate repo.
- **Contract** = TickerFlow API + optional shared DB read; no shared Python code between the two projects.
- **Config** = each project has its own `.env` (and optional `db_config` in data_collection) when split.
