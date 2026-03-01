# Architecture

## System Overview

```
┌─────────────────────────────────────────────────────┐
│                    User Browser                      │
└────────────────────────┬────────────────────────────┘
                         │ HTTP (port 7337)
┌────────────────────────┴────────────────────────────┐
│                  FastAPI Application                  │
│                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │  Web UI       │  │  REST API    │  │ Scheduler │ │
│  │  (Jinja2)     │  │  (JSON)      │  │(APSched)  │ │
│  └──────┬───────┘  └──────┬───────┘  └─────┬─────┘ │
│         └──────────┬──────┘                │        │
│              ┌─────┴─────┐          ┌──────┴──────┐ │
│              │  Services  │          │  Background │ │
│              │            │          │    Jobs     │ │
│              └─────┬─────┘          └──────┬──────┘ │
│              ┌─────┴─────┐                 │        │
│              │   Models   ├─────────────────┘        │
│              └─────┬─────┘                           │
└────────────────────┼─────────────────────────────────┘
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
│   └── scheduler.py   → APScheduler management
├── models/        → SQLAlchemy ORM models
├── core/          → Cross-cutting: auth, security, SSRF protection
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
| Scheduler | APScheduler | SQLAlchemy job store, async execution, misfire handling |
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

## Background Jobs

| Job | Trigger | Interval | Purpose |
|-----|---------|----------|---------|
| Search queue | Interval/date | Per-queue (1-168h) | Execute search strategies |
| Library sync | Interval | 6 hours (configurable) | Sync *arr library data |
| Health check | Interval | 5 minutes (configurable) | Monitor instance connectivity |
| Feedback check | One-shot | 15 min after search | Poll command statuses for grabs |
