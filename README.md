# IWM$

Private, local-first market intelligence platform. A market intelligence
system that happens to generate trades — it knows when not to trade, and
cannot accidentally trade when it is not safe.

**Status:** Design V2 approved and Phase 1 specification merged
(27 Dec 2026). Foundation core, Phase 2 data layer, and Phase 3 intelligence
layer (scanners, opportunity engine, backtester, journal) merged.
Phase 4 terminal UI (React + TypeScript, dark institutional theme)
added under `frontend/` — see [frontend/README.md](frontend/README.md).
Phase 5 wires the terminal to real engine output computed on a
deterministic **synthetic** dataset (`GET /research/sample`,
`POST /research/run`), clearly labelled SYNTHETIC — pipeline
validation only, not market data or evidence of edge. When Upstox
credentials/entitlements are configured, the same engines consume
provider candles instead of `src/iwm/sample_data.py`. Phase 6 adds
operations hardening: IST session manager, failure state machine,
alerts, observability, and checksum-verified backup/restore. Phase 7
adds durable paper state (SQLite at `IWM_STATE_PATH`, default
`data/paper-state.db`): positions/orders/PnL/kill-switch/failure
state survive restarts, restart enters Recovery and blocks entries
until reconciliation passes, and corrupt state halts fail-closed —
see [docs/OPERATIONS.md](docs/OPERATIONS.md). **Paper only** — no broker connection, no live trading, and
the live adapter is technically disabled in code.

## Prerequisites

Install these before setup:

| Requirement | Version | Needed for |
| --- | --- | --- |
| Git | any recent | cloning and feature-branch workflow |
| Python | 3.12 or newer | backend, tests, tooling |
| pip / venv | bundled with Python | isolated environment |
| Docker + Compose | recent (optional) | local PostgreSQL/TimescaleDB + Redis |
| Make | any (optional) | shortcut commands; every step also works manually |
| Node.js + npm | 20+ (optional) | terminal UI in `frontend/` |

Check your versions:

```bash
git --version
python3 --version        # must be 3.12+
docker --version         # optional
docker compose version   # optional
```

No broker account, API key, or market-data subscription is needed to
run the current paper-only foundation. Do not add broker credentials
yet — live execution is disabled by design.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/aaahsheeesh/IWM.git
cd IWM
```

### 2. Create your local environment file

All secrets and machine-specific configuration come from environment
variables. Nothing secret is hardcoded, and `.env` is git-ignored.

```bash
cp .env.example .env
```

Then edit `.env` and set at least a strong local database password:

```bash
# .env (local only — never commit this file)
POSTGRES_PASSWORD=<your-strong-local-password>
```

`.env.example` documents every supported variable with safe paper-mode
defaults (paper capital, risk percentages, loss limits, position caps,
database/Redis URLs). Leave broker/data credentials out entirely for
now.

### 3. Install dependencies

Using Make:

```bash
make install
```

Or manually:

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
```

On Windows, use `.venv\Scripts\pip` and `.venv\Scripts\python` in
place of the `.venv/bin/...` paths below.

### 4. (Optional) Start local infrastructure

Only needed when working on persistence/streaming features; the paper
core and tests run without it.

```bash
make infra        # or: docker compose up -d
docker compose ps # db (TimescaleDB) + redis, bound to 127.0.0.1 only
```

Requires `POSTGRES_PASSWORD` set in `.env` (step 2). Stop it with
`docker compose down` (add `-v` only if you intend to delete local
data volumes).

## Verify the setup

Run the full local quality gate before running the app:

```bash
make ci
```

That runs Ruff lint, mypy strict type-checking, and the pytest suite
with coverage. Expected: all checks pass. Individually:

```bash
make lint         # ruff check
make typecheck    # mypy src (strict)
make test         # pytest with coverage
```

## Run it

Start the API locally:

```bash
make dev
# or: .venv/bin/uvicorn iwm.api:app --reload --host 127.0.0.1 --port 8000
```

Then check it is up:

```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/system/state
```

Interactive API docs are at <http://127.0.0.1:8000/docs>. The paper
proposal endpoint (`POST /paper/proposals`) routes through the risk
engine and Guardian into the paper engine — there is no live-trading
endpoint. Stop the server with `Ctrl+C`.

## Configuration reference

Set these in `.env` (see `.env.example` for the full list):

| Variable | Default | Meaning |
| --- | --- | --- |
| `IWM_ENV` | `paper` | environment label; paper only for now |
| `IWM_PAPER_CAPITAL_PAISE` | `50000000` | paper capital (₹5,00,000, in paise) |
| `IWM_RISK_PER_TRADE_PCT` | `0.75` | max planned risk per trade (% of equity) |
| `IWM_DAILY_LOSS_LIMIT_PCT` | `2.0` | daily loss limit (% of equity) |
| `IWM_WEEKLY_LOSS_LIMIT_PCT` | `5.0` | weekly loss limit (% of equity) |
| `IWM_MAX_OPEN_POSITIONS` | `5` | maximum simultaneous positions |
| `DATABASE_URL` | empty | set in `.env` only if using the database |
| `REDIS_URL` | `redis://localhost:6379/0` | local Redis |
| `POSTGRES_PASSWORD` | empty | required in `.env` for Docker infra |
| `IWM_STATE_PATH` | `data/paper-state.db` | durable paper state SQLite file |

Secrets rule: real values live only in your local `.env` or a secret
store — never in code, commits, issues, or pull requests.

## Project structure

```text
src/iwm/          backend package (domain, config, risk, guardian,
                  reconciliation, paper, execution, api, data/,
                  scanners, opportunity, strategy, backtest, journal,
                  session, failure, alerts, observability, backup)
src/iwm/data/     Phase 2 data layer (providers, replay, candles,
                  quality, store, features, regime)
frontend/         React + TypeScript terminal UI (paper only)
tests/            pytest suite (risk/Guardian/paper/API)
docs/             Design V2, Phase 1 spec, ADRs
docker-compose.yml  local TimescaleDB + Redis (localhost only)
```

## Development workflow

- Work on feature branches (`feat/…`, `fix/…`, `docs/…`, `spec/…`);
  `main` only changes through reviewed pull requests.
- Conventional Commits, small reviewable changes, test evidence in
  every PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Long-Term Vision

The long-term goal of IWM is to develop a self-hosted market intelligence platform that combines quantitative research, systematic risk evaluation, and transparent decision-making.

Future development may explore:
- Integration with additional market-data providers.
- Advanced market regime and volatility analysis.
- Multi-strategy portfolio research.
- Improved research explainability and performance attribution.
- Expanded historical replay and stress-testing capabilities.
- More comprehensive monitoring and operational reporting.

Any future expansion toward live execution will require separate authorization, independent safety reviews, and empirical validation. Paper trading remains the only supported execution mode.

## Troubleshooting

- **`python3: command not found` / wrong version** — install Python
  3.12+ and re-run setup; the package requires `>=3.12`.
- **`.venv/bin/...: No such file`** — run `make install` first, from
  the repository root.
- **Port 8000 already in use** — stop the other process or run
  uvicorn with `--port 8001` and adjust the URLs above.
- **Docker infra fails to start** — check Docker is running and
  `POSTGRES_PASSWORD` is set in `.env`; see `docker compose logs`.
- **Tests fail after pulling** — reinstall deps with `make install`;
  dependencies are declared in `pyproject.toml`.

## Documents

- [Design V2 (approved, frozen)](docs/DESIGN_V2.md)
- [Phase 1 Technical Specification](docs/PHASE1_SPEC.md)
- [Contributing & engineering standards](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [ADR 0002: stack & Phase 1 defaults](docs/adr/0002-stack-and-phase1-defaults.md)
- [Terminal UI](frontend/README.md)
- [Data layer](docs/DATA_LAYER.md)
- [Opportunity engine & intelligence layer](docs/OPPORTUNITY_ENGINE.md)
- [Data layer (Phase 2)](docs/DATA_LAYER.md)
- [Operations runbook (Phase 6)](docs/OPERATIONS.md)

## Principles

- Private only, never public. No signals, subscriptions, or data redistribution.
- Local-first and self-hosted wherever practical.
- Capital preservation first; risk layer can veto any model or strategy.
- Paper trading isolated from live execution; live stays disabled until
  separately authorised after empirical validation.
- No guaranteed returns. AI output is probabilistic evidence, not fact.
