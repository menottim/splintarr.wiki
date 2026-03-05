# API Reference

Splintarr exposes a REST API for all operations. The web UI uses these same endpoints.

API docs are available at `/api/docs` (Swagger UI) in development mode.

## Authentication

All API endpoints require authentication via httpOnly JWT cookie (`access_token`). Tokens expire after 15 minutes and are refreshed automatically via the `refresh_token` cookie (30-day lifetime).

## Endpoints

### Auth (`/api/auth`)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | First-run only; creates admin account |
| POST | `/api/auth/login` | Login; returns JWT tokens as cookies |
| POST | `/api/auth/logout` | Logout; blacklists tokens |
| POST | `/api/auth/refresh` | Rotate access token |
| POST | `/api/auth/password/change` | Change password |
| POST | `/api/auth/2fa/setup` | Generate TOTP secret + QR code |
| POST | `/api/auth/2fa/verify` | Confirm and enable 2FA |
| POST | `/api/auth/2fa/login-verify` | Complete 2FA login |
| POST | `/api/auth/2fa/disable` | Disable 2FA (requires password + code) |

### Instances (`/api/instances`)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/instances` | Create instance (auto-tests connection) |
| GET | `/api/instances` | List all instances (API keys never exposed) |
| GET | `/api/instances/{id}` | Get instance details |
| PUT | `/api/instances/{id}` | Update instance |
| DELETE | `/api/instances/{id}` | Delete instance (cascades queues/history) |
| POST | `/api/instances/{id}/test` | Test instance connection |
| GET | `/api/instances/{id}/quality-profiles` | Quality profiles from library (v1.2.0) |

### Search Queues (`/api/search-queues`)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/search-queues` | Create search queue |
| GET | `/api/search-queues` | List all queues |
| GET | `/api/search-queues/{id}` | Get queue details |
| PUT | `/api/search-queues/{id}` | Update queue |
| DELETE | `/api/search-queues/{id}` | Delete queue |
| POST | `/api/search-queues/{id}/start` | Trigger immediate search |
| POST | `/api/search-queues/{id}/pause` | Pause queue |
| POST | `/api/search-queues/{id}/resume` | Resume queue |
| POST | `/api/search-queues/{id}/clone` | Clone queue with same settings |
| GET | `/api/search-queues/{id}/status` | Get queue performance metrics |

### Search History (`/api/search-history`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/search-history` | Filterable, paginated history |
| DELETE | `/api/search-history` | Cleanup old records by age |
| GET | `/api/search-history/stats` | Aggregated search metrics |

### Library (`/api/library`)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/library/sync` | Trigger library sync (background) |
| GET | `/api/library/stats` | Library statistics |
| GET | `/api/library/items` | Paginated, filterable item list |
| GET | `/api/library/completion` | Completion progress lists (v1.3.0) |

### Exclusions (`/api/exclusions`)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/exclusions` | Create exclusion |
| POST | `/api/exclusions/bulk` | Bulk create (max 100) |
| DELETE | `/api/exclusions/{id}` | Remove exclusion |

### Notifications (`/api/notifications`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/notifications/config` | Get config (webhook masked) |
| POST | `/api/notifications/config` | Save/update config |
| POST | `/api/notifications/test` | Send test notification |

### Config (`/api/config`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/config/export` | Download config as JSON (secrets redacted) |
| POST | `/api/config/integrity-check` | Run database integrity check |
| POST | `/api/config/import/preview` | Preview config import with conflict detection (v1.3.0) |
| POST | `/api/config/import/apply` | Apply config import atomically (v1.3.0) |

### Updates (`/api/updates`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/updates/status` | Update checker status (v1.1.1) |
| POST | `/api/updates/check` | Trigger update check (v1.1.1) |
| POST | `/api/updates/dismiss` | Dismiss update banner for current version (v1.1.1) |

### Health

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/health` | No | Health check (used by Docker) |
