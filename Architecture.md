# Architecture

## System Overview

```
┌─────────────────────────────────────────────────────┐
│                    User Browser                      │
└──────────┬─────────────────────────┬────────────────┘
           │ HTTP (port 7337)        │ WebSocket /ws/live
┌──────────┴─────────────────────────┴────────────────┐
│                  FastAPI Application                  │
│                                                      │
│  ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌─────────┐ │
│  │ Web UI   │ │ REST API │ │Scheduler│ │   WS    │ │
│  │ (Jinja2) │ │ (JSON)   │ │(APSched)│ │ Manager │ │
│  └────┬─────┘ └────┬─────┘ └────┬────┘ └────┬────┘ │
│       └──────┬─────┘            │            │      │
│        ┌─────┴─────┐     ┌─────┴─────┐ ┌────┴────┐ │
│        │  Services  │     │ Background│ │ Event   │ │
│        │            │     │   Jobs    │ │  Bus    │ │
│        └─────┬─────┘     └─────┬─────┘ └────┬────┘ │
│        ┌─────┴─────┐          │              │      │
│        │   Models   ├──────────┘──────────────┘      │
│        └─────┬─────┘                                 │
└──────────────┼───────────────────────────────────────┘
               │
  ┌────────────┴────────────┐
  │  SQLCipher (AES-256)    │
  └─────────────────────────┘
```

## Layer Structure

```
src/splintarr/
├── api/           → FastAPI route handlers (thin controllers)
├── schemas/       → Pydantic request/response models
├── services/      → Business logic + external API clients
│   ├── scoring.py     → Search prioritization engine
│   ├── cooldown.py    → Tiered cooldown logic
│   ├── feedback.py    → Grab detection feedback loop
│   ├── health_check.py → Instance health monitoring
│   ├── discord.py     → Discord webhook notifications
│   ├── search_queue.py → Search execution engine
│   ├── library_sync.py → Library data sync
│   ├── sonarr.py      → Sonarr API client
│   ├── radarr.py      → Radarr API client
│   ├── demo.py        → Synthetic demo data + simulation loop
│   └── scheduler.py   → APScheduler management
├── models/        → SQLAlchemy ORM models
├── core/          → Cross-cutting: auth, security, events, WebSocket
├── templates/     → Jinja2 HTML templates
└── static/        → CSS, JS, images
```

## Key Architectural Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | Python 3.13 | Security library ecosystem, development velocity |
| Framework | FastAPI | Async, automatic validation, dependency injection |
| Database | SQLite + SQLCipher | Zero admin, encrypted at rest, file-based backup |
| Frontend | Jinja2 SSR + Pico CSS | No build pipeline, minimal JS, works without JS |
| Scheduler | APScheduler | Memory job store, async execution, misfire handling |
| HTTP client | httpx | Async, connection pooling, retry with backoff |
| Auth | JWT (HS256) + httpOnly cookies | Stateless, token rotation, algorithm confusion prevention |
| Password hashing | Argon2id | Winner of Password Hashing Competition, memory-hard |
| Field encryption | Fernet (AES-128-CBC + HMAC) | API keys, TOTP secrets, webhook URLs |

## Security Layers

1. **Transport** — Secure cookies (HttpOnly, SameSite=Strict, Secure)
2. **Network** — Rate limiting (slowapi), CORS, CSP headers with nonces
3. **Authentication** — Argon2id passwords, JWT tokens, optional TOTP 2FA
4. **Authorization** — Ownership isolation (all queries scoped by user_id)
5. **Data** — Fernet-encrypted API keys, SQLCipher-encrypted database
6. **Input** — Pydantic validation, SSRF protection with DNS rebinding prevention
7. **Output** — Jinja2 auto-escaping, textContent-only JS DOM manipulation

## Real-Time Communication

```
Services (emit) → EventBus (pub/sub) → WebSocketManager (broadcast) → Browser
```

- **EventBus** (`core/events.py`) — in-process pub/sub singleton. Both sync and async handlers.
- **WebSocketManager** (`core/websocket.py`) — maintains active connections, broadcasts `{type, data, timestamp}` JSON.
- **WebSocket endpoint** (`api/ws.py`) — `/ws/live`, cookie-based JWT auth on upgrade. Dead connections auto-removed.
- **Event types:** `search.started`, `search.item_result`, `search.completed`, `search.failed`, `stats.updated`, `activity.updated`, `status.updated`, `indexer_health.updated`, `sync.progress`, `sync.completed`
- **Fallback:** Browser auto-reconnects (1s/2s/4s backoff). After 3 failures, falls back to polling.

## Background Jobs

| Job | Trigger | Interval | Purpose |
|-----|---------|----------|---------|
| Search queue | Interval/CronTrigger | Per-queue (interval/daily/weekly) | Execute search strategies |
| Library sync | Interval | 6 hours (configurable) | Sync *arr library data |
| Health check | Interval | 5 minutes (configurable) | Monitor instance connectivity |
| Feedback check | One-shot | 15 min after search | Poll command statuses for grabs |
| Update checker | Interval | 24 hours | Check GitHub Releases for newer version |
| Demo simulation | asyncio task | ~2 min cycle | Emit synthetic WS events (auto-stops when user has instance + queue) |

## Config Import/Export

*Added in v1.3.0*

Config export (`GET /api/config/export`) downloads a JSON snapshot of instances (API keys redacted), queues, exclusions, and notification settings. Config import validates the JSON, shows a preview with conflict detection (`POST /api/config/import/preview`), requires re-entry of API keys and webhook URLs, and applies atomically with rollback on failure (`POST /api/config/import/apply`). SSRF protection validates all imported instance URLs.
