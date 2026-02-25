# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Aiogram 3.x Telegram bot using FastAPI, PostgreSQL (asyncpg), SQLAlchemy 2.0, Redis, and Fluent-based i18n. Python 3.12. Supports both polling and webhook modes.

## Commands

| Task | Command |
|------|---------|
| Install dependencies | `uv sync` |
| Run bot locally | `make run` (requires DB/Redis via `make app-run-db`) |
| Format code | `make reformat` (ruff format + check) |
| Type check | `make lint` (mypy) |
| Create migration | `make migration message="description"` |
| Apply migrations | `make migrate` |
| Extract i18n strings | `scripts/extract-ftl.sh` |
| Docker build | `make app-build` |
| Docker run | `make app-run` |
| Docker logs | `make app-logs` |
| Docker teardown | `make app-destroy` |

## Architecture

**Entry point**: `app/__main__.py` — sets up logger, creates AppConfig, Bot, Dispatcher, then runs polling or webhook.

**Layered architecture with Factory pattern**:

- **`app/factory/`** — Creates all dependencies (Bot, Dispatcher, Redis, session pool, services). `factory/telegram/dispatcher.py` wires all middlewares and routers.
- **`app/models/config/env/`** — Pydantic Settings classes for each config section (telegram, postgres, redis, server, common). `AppConfig` composes them all. Reads from `.env` file.
- **`app/services/`** — Business logic layer:
  - `crud/` — `CrudService` base → `UserService` (with Redis caching)
  - `postgres/` — Unit of Work (`uow.py`), `SQLSessionContext`, repositories (`users.py`, `general.py`)
  - `redis/` — `RedisRepository` for get/set/delete/cache, `@redis_cache` decorator
- **`app/telegram/`** — Bot-specific code:
  - `handlers/` — Organized by feature: `main/` (menu, greeting), `admin/`, `extra/`
  - `middlewares/` — `UserMiddleware` (auto-creates users), `MessageHelperMiddleware`, `EventTypedMiddleware`
  - `filters/` — Custom aiogram filters (e.g., admin filter)
  - `keyboards/` — Inline/reply keyboard builders with `callback_data/` structures
- **`app/runners/`** — App startup: `polling.py` and `webhook.py` modes, `lifespan.py` for FastAPI events
- **`app/endpoints/`** — FastAPI routes: `telegram.py` (webhook receiver), `healthcheck.py` (liveness/readiness)
- **`app/models/sql/`** — SQLAlchemy ORM models. `base.py` defines custom type mappings (Int16/32/64 → SQL types). Uses `TimestampMixin` for created_at/updated_at.
- **`app/models/dto/`** — Data Transfer Objects (e.g., `UserDto`)

**Localization**: Fluent (`.ftl`) files in `assets/messages/{locale}/`. `aiogram-i18n` with `FluentRuntimeCore`. Access via `i18n: I18nContext` in handlers. Supported locales defined in `app/enums/locale.py`.

**Database migrations**: Alembic in `migrations/`. Revision IDs are sequential (001, 002...) via `_get_revision_id.py`. Post-write hooks auto-format with ruff.

## Code Style

- Line length: 99 characters
- Ruff for formatting and linting; mypy with strict mode + SQLAlchemy/Pydantic plugins
- 4-space indentation (3 for YAML/JSON)
- mypy relaxed in `app/telegram/handlers/` (strict_optional=false, union-attr disabled)
- All async: handlers, DB operations, Redis calls
