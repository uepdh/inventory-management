# Agent instructions (Factory Inventory Management demo)

Use this file when working in **inventory-management** with Claude Code or similar tools. [CLAUDE.md](CLAUDE.md) holds the tool-usage rules (subagents, MCP) and the key patterns; [client/CLAUDE.md](client/CLAUDE.md) and [server/CLAUDE.md](server/CLAUDE.md) hold the per-side conventions.

> This repository and any fork of it are **public**. Never commit credentials, internal hostnames or private registry URLs. `client/.npmrc` pins the public npm registry and `client/package-lock.json` is gitignored; leave both in place.

## What it is

Demo full-stack application for a Claude Code workshop: Vue 3 (Composition API) + Vite frontend on port 3000, Python FastAPI backend on port 8001, in-memory mock data loaded from JSON files, no database. Pages: dashboard, inventory, orders, demand forecasting, backlog, spending analytics.

## Layout

| Path | Role |
|------|------|
| `client/src/views/*.vue` | Pages |
| `client/src/api.js` | API client (filters travel as query params) |
| `client/src/App.vue` | Global styles and design system |
| `server/main.py` | FastAPI app and endpoints |
| `server/mock_data.py`, `server/data/*.json` | Mock data; `server/generate_data.py` regenerates it |
| `server/pyproject.toml` | Dependencies, managed with `uv`; the dev group holds pytest |
| `tests/backend/` | pytest + FastAPI TestClient suite; configuration in `tests/pytest.ini` |
| `scripts/start.sh`, `scripts/stop.sh` | One-command start/stop on macOS/Linux; on Windows run the two sides by hand |
| `docs/` | `architecture.html`, dashboard screenshot |

## Run

```bash
cd server && uv venv && uv sync && uv run python main.py    # http://localhost:8001, API docs at /docs
cd client && npm install && npm run dev                     # http://localhost:3000
cd client && npm run build                                  # production build into client/dist/
```

## Tests

```bash
cd tests && uv run --project ../server pytest -v
```

`--project ../server` is needed: `tests/` has no project of its own, so a bare `uv run pytest` there fails with "Failed to spawn: pytest". Backend only; there are no frontend unit tests. Browser checks use Playwright against `http://localhost:3000` and `http://localhost:8001`, as CLAUDE.md says.

## Key patterns

- Four filters (Time Period, Warehouse, Category, Order Status) apply through query params; inventory has no time dimension, so no month filter.
- Raw data lives in refs, derived data in computed properties. Use unique `v-for` keys (`sku`, `month`), never the index. Validate dates before calling `getMonth()`.
- Change the Pydantic models whenever the JSON data structure changes.
- Design system: slate/gray palette, status colours green/blue/yellow/red, custom SVG charts, CSS Grid layouts, no emojis in the UI.

## Deploy

None. This is a demo with in-memory data and is not production-ready (no database, authentication or hardening).

## Git

- `origin` is GitHub `uepdh/inventory-management`, default branch `main`.
- Never commit or push to `main`. Every change goes on a branch (`<type>/<JIRA-KEY>-<slug>`) and into a pull request (`gh pr create`) approved by someone other than the author. Commit only when Devrim asks, staging files by name.
- No secrets, hostnames or private data in commits: the repository is public.
