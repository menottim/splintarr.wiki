# Release History

## [v0.5.1](https://github.com/menottim/splintarr/releases/tag/v0.5.1) — UX Bugfixes (2026-03-01)

- Fixed setup wizard progress bars on Welcome/Admin/Instance pages (4 steps -> 6 steps)
- Fixed footer version display in Docker ("vdev" -> reads from pyproject.toml)

## [v0.5.0](https://github.com/menottim/splintarr/releases/tag/v0.5.0) — UX Overhaul (2026-03-01)

Expanded setup wizard, guided onboarding, search history filters.

- **Setup wizard** — 6 steps: Welcome, Admin, Instance, Notifications (optional), Prowlarr (optional), Complete with configuration summary
- **Guided onboarding** — workflow tracker on empty-state pages, contextual Quick Actions on dashboard
- **Search history filters** — inline filter bar (instance, strategy, status), fixed status rendering
- **Login hint** — password reset CLI command

**760 tests passing. 16 new onboarding tests.**

## [v0.4.1](https://github.com/menottim/splintarr/releases/tag/v0.4.1) — Bug Fixes + UX Polish (2026-03-01)

Fixes from hand-testing on Windows deployment.

- **Scheduler fix** — MemoryJobStore replaces SQLAlchemyJobStore (closure serialization failure)
- **Database locking fix** — PRAGMA busy_timeout=5000 prevents cascade during library sync
- **Library sync overlay** — persistent loading animation with polling, auto-refreshes on completion
- **Preset default** — Weekly Cutoff Unmet instead of Custom
- **Adaptive cooldown help text** — explains the adaptive mode behavior
- **Auto-save before test** — Discord and Prowlarr test buttons save config first
- **Search terminology** — "eligible" / "searched" / "grabbed" instead of confusing "found"
- **Indexer health widget** — clearer columns (Query Limit, Queries Used), truncation to 5

**744 tests passing (13 pre-existing failures resolved by scheduler fix).**

## [v0.4.0](https://github.com/menottim/splintarr/releases/tag/v0.4.0) — External Integrations (2026-03-01)

Prowlarr integration and season pack intelligence — completing the search intelligence stack.

- **Prowlarr Integration** (PR #89) — ProwlarrConfig model, ProwlarrClient, IndexerRateLimitService (tag-based app matching, per-indexer budgets, circuit-breaker exclusion), dashboard indexer health widget
- **Season Pack Intelligence** (PR #89) — Per-queue toggle + threshold, groups missing episodes by season, issues SeasonSearch when threshold met (Sonarr only)

**69 new tests. 731 total tests passing.**

## [v0.3.1](https://github.com/menottim/splintarr/releases/tag/v0.3.1) — Code Quality (2026-03-01)

Comprehensive codebase simplification across all layers.

- **Services** (PR #82) — extracted shared filter helper, fixed SQLAlchemy boolean comparisons, simplified returns
- **API** (PR #83) — extracted `_user_to_response`, `_history_to_response`, `_validate_instance_access` helpers (-91 lines)
- **Core** (PR #84) — deduplicated JWT blacklisting/decode/verify helpers, removed dead code and empty placeholders
- **Models + Schemas** (PR #85) — shared validators for password, instance, search name; fixed missing common_passwords check in PasswordChange
- **Config** (PR #86) — consolidated secret getters/validators, extracted file handler helper (-107 lines)

**Net: -387 lines removed. Zero test regressions.**

## [v0.3.0](https://github.com/menottim/splintarr/releases/tag/v0.3.0) — Search Intelligence (2026-03-01)

The core differentiator: making searches smarter, not just scheduled.

- **Adaptive Search Prioritization** (PR #78) — scoring engine with recency/attempts/staleness factors, strategy-aware weights, batch limits
- **Search Cooldown Intelligence** (PR #79) — DB-backed tiered cooldowns (6h-7d by age), exponential backoff, per-queue adaptive/flat mode
- **Search Result Feedback Loop** (PR #80) — post-search command polling, grab detection, dashboard grab rate metric
- **Search Intelligence UI** (PR #81) — scores in search logs, search stats on library detail, cooldown config in queue modal

**99 new tests.**

## [v0.2.1](https://github.com/menottim/splintarr/releases/tag/v0.2.1) — Health Monitoring & UX (2026-02-28)

Operational improvements and UX polish.

- **Health Monitoring & Auto-Recovery** (PR #74) — periodic health checks, auto-pause/resume queues, Discord notifications on transitions
- **Clone Queue & Presets** (PR #75) — clone button, 3 built-in presets (Aggressive Missing, Weekly Cutoff, New Releases)
- **Config Export & Integrity Check** (PR #76) — JSON config download, PRAGMA integrity check, settings accordion, UX polish
- **Enhanced Activity Polling** (PR #77) — live-updating activity table (15s), clear filters on Library/Exclusions

**55 new tests.**

## v0.2.0 — Core Features (2026-02-28)

First feature release with exclusions and notifications.

- **Content Exclusion Lists** (PR #63) — per-item exclusions with expiration, bulk exclude, library badges
- **Discord Notifications** (PR #62) — webhook notifications for search results, queue failures, instance health
- **Gold/Maroon Rebrand** (PR #69) — new logo and color scheme
- **Bug Fixes** (PRs #70, #72) — setup wizard login, mobile sidebar, notification 404

## v0.1.0 — Foundation

Initial release with core search functionality.

- **Library Overview** (PRs #37-40) — poster grid, missing content view, episode breakdown, background sync
- **Search Execution** — 4 strategies (missing, cutoff_unmet, recent, custom), search history tracking
- **Authentication** — JWT with 2FA (TOTP), account lockout, token rotation
- **Security** — SQLCipher encryption, Argon2id passwords, Fernet-encrypted API keys, SSRF protection
- **Infrastructure** — Docker-first, APScheduler background jobs, Pico CSS dashboard
