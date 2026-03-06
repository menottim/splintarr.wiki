# Release History

## [v1.3.2](https://github.com/menottim/splintarr/releases/tag/v1.3.2) — Windows Docker Fix (2026-03-06)

**Theme:** Fix Windows Docker crash-restart loop caused by log directory permissions.

### Bug Fixes
- Windows Docker crash: `PermissionError` on `/app/logs/all.log` — entrypoint now chowns writable dirs before privilege drop
- Dockerfile creates `/app/logs` with correct ownership at build time
- Healthcheck switched from httpx to stdlib urllib.request (faster, lighter)

---

## [v1.3.1](https://github.com/menottim/splintarr/releases/tag/v1.3.1) — Security Hardening & Bug Fixes (2026-03-05)

**Theme:** Resolve security assessment findings, fix scheduling bugs, launch project website.

### Security (4 Advisories Resolved)
- GHSA-x58h: Container drops to non-root user via gosu
- GHSA-9wq6: SSRF blocklist split (cloud metadata always blocked)
- GHSA-j98q: Validation errors no longer leak input values
- GHSA-g27f: WebSocket Origin header validation
- Plus: read_only filesystem, cap_drop ALL, WS connection limit, config import size limit, registration race check, webhook SSRF validation, CodeQL 0 open alerts

### Bug Fixes
- "Every Noneh" display for daily/weekly queues (3 templates fixed)
- Queue API response missing schedule_mode/time/days fields (edit modal showed wrong mode)
- Docker read_only compatibility (symlink at build time)

### Documentation
- GitHub Pages landing page at menottim.github.io/splintarr
- Huntarr security lessons comparison document
- Universal security assessment prompt template

---

## [v1.3.0](https://github.com/menottim/splintarr/releases/tag/v1.3.0) — Polish & Reach (2026-03-04)

**Theme:** Broaden appeal. Smarter budgets, better scheduling, richer library views, config backup/restore.

### Indexer Budget Visibility (PR #123)
- Visual progress bars on dashboard indexer widget (green/gold/red by usage %)
- Budget alert Discord notifications at 80%+ usage with dedup
- Smart batch auto-sizing via `budget_aware` queue toggle

### Series Completion Cards (PR #124)
- Dashboard "Completion Progress" card with 3 tabs
- Library page collapsible section with scrollable cards
- Demo data for new installs

### Queue Scheduling Improvements (PR #125)
- Daily mode (HH:MM every day) and Weekly mode (select days + time)
- Jitter (0-15 min) to prevent thundering herd
- Schedule mode selector in queue modal, updated presets

### Config Import (PR #126)
- Upload JSON to restore instances, queues, exclusions, notifications
- Preview modal with conflict detection and API key re-entry
- Atomic import with rollback, SSRF protection on URLs

### Code Quality & Security
- 12→6 DB queries on dashboard, N+1 elimination
- SSRF check on imported URLs, field allowlists
- 39 new tests

---

## [v1.2.1](https://github.com/menottim/splintarr/releases/tag/v1.2.1) — Notifications & Polish (2026-03-04)

### Discord Notification Enhancements (PR #120)
- Fix library_sync toggle (bug — existed but had no handler)
- Add update_available and grab_confirmed notification types
- Search summaries now sent even with zero results
- 6 total notification event types, 2 new Settings toggles

### Bug Fix: "Unknown" Series in Analytics (PR #121)
- Add `includeSeries=true` to Sonarr API calls
- Regex-based series name extraction (fixes titles with capital-S words)

### Auto Library Sync on Instance Add (PR #122)
- Instance add triggers sync immediately in background
- Setup wizard defers sync until first dashboard visit

---

## [v1.2.0](https://github.com/menottim/splintarr/releases/tag/v1.2.0) — Smart Searching (2026-03-04)

**Theme:** Search smarter, not harder. Target specific content with custom filters.

### Custom Strategy Filters (PR #119)
- New "Custom" strategy with dropdown filters: year range, quality profile, series status
- Combined Missing + Cutoff Unmet (explicit opt-in exception to strategy isolation)
- Quality profiles auto-populated from library data
- Integrates with dry run/preview mode, edit modal pre-populates existing settings
- 72 new tests (unit + integration)

---

## [v1.1.1](https://github.com/menottim/splintarr/releases/tag/v1.1.1) — Update Checker (2026-03-04)

### Automatic Update Checker (PRs #117, #118)
- Background job checks GitHub Releases API every 24 hours for new versions
- Dismissible gold banner on dashboard when newer version available
- Per-version dismissal, Settings page toggle, "Check Now" button
- 4 new API endpoints, 38 tests
- Fix: correctly shows failure message when GitHub unreachable

---

## [v1.1.0](https://github.com/menottim/splintarr/releases/tag/v1.1.0) — Visibility (2026-03-03)

**Theme:** See what's happening, what will happen, and what has happened. Six features, code quality, and security hardening.

### WebSocket Real-Time Activity Feed (PR #111)
- Single WebSocket connection at `/ws/live` replaces all dashboard polling
- In-process event bus, JWT cookie auth, auto-reconnect with exponential backoff, polling fallback

### Synthetic Demo Mode (PR #112)
- Dashboard shows synthetic data before users connect real instances
- 13 WS events per ~2-minute cycle, auto-disables when user has instance + queue, gold banner

### Search Progress & Live Queue View (PR #113)
- Live progress panel on queue detail page with progress bar and streaming results
- Gold "currently running" banner on dashboard with queue name and item count

### Search Dry Run / Preview Mode (PR #114)
- "Preview Next Run" button runs scoring/filtering without executing searches
- Shows items with scores, reasons, season pack groupings, and summary stats

### Search History Analytics (PR #115)
- "Last 7 Days" dashboard card with trend arrows and top 3 most-searched series

### Bulk Queue Operations (PR #116)
- Multi-select checkboxes with bulk pause/resume/run/delete and confirmation dialogs

### Code Quality & Security
- Code simplification: -34 lines across 6 files
- Security audit: 0 Critical, 0 High, 3 Medium (all addressed)
- WebSocket user-active check, error logging, single-admin broadcast documentation

---

## [v1.0.2-alpha](https://github.com/menottim/splintarr/releases/tag/v1.0.2-alpha) — Code Quality & Security (2026-03-02)

Code simplification, security hardening, and UI polish.

### Code Simplification (PR #109)
- Consolidated two grab-rate DB queries into a single query
- Simplified `get_scheduler_status()` with early return pattern
- Deduplicated integration template rows with Jinja2 loop

### Security Hardening (PR #110)
- Removed dead `?next=` redirect parameter (server + client) — latent open redirect risk
- Replaced `innerHTML` with DOM construction in setup password meter

### UI Fixes
- Dashboard stat card detail text bottom-aligned across all cards
- Grab rate moved inline with search stats

---

## [v1.0.1-alpha](https://github.com/menottim/splintarr/releases/tag/v1.0.1-alpha) — Dashboard Polish (2026-03-02)

Bug fixes and dashboard improvements building on v1.0.0-alpha.

### Dashboard
- **System Status redesign** (PR #108) — reorganized into three labeled sections: Instances, Integrations (Discord, Prowlarr), Internal Services (Database, Scheduler)
- **Cutoff unmet count** in library stats card
- **Recent search activity** limited to 5 items
- **All-time stats per strategy** on queue detail page
- **Hover tooltips** on non-obvious table headers

### Bug Fixes
- Indexer health table tooltips no longer clipped by overflow wrapper
- Tooltip text styling fixed across pseudo-elements
- Docker footer version displays actual version instead of "vdev"
- Library sync progress no longer stuck on "Preparing sync"
- Poster images persist across container rebuilds

### Infrastructure
- Rate limiting added to system-status API endpoint (30/min)
- Poster-missing log level bumped to INFO
- Documentation screenshots regenerated

---

## [v1.0.0-alpha](https://github.com/menottim/splintarr/releases/tag/v1.0.0-alpha) — Alpha Release (2026-03-02)

First alpha release — ready for testing. **Sonarr only** (Radarr planned). Tested on Docker Desktop for Windows.

### Bug Fixes
- Fixed database locking during library sync (removed per-connection auto_vacuum PRAGMA)
- Fixed raw JSON 401 errors in browser (redirects to login)
- Fixed library detail page crash (missing Jinja endblock + unregistered filters)
- Fixed sync overlay showing no progress (stages, item counts, elapsed time)
- Fixed search queue repeatedly searching same episodes (per-episode tracking)
- Fixed season pack search blocking individual episode fallback
- Fixed onboarding "Sync now" link not triggering sync

### New Features
- Edit active search queues
- "Run Now" with cooldown override option
- Cutoff Unmet library filter page
- Quality profile names from Sonarr
- Click-to-copy URL suggestions for Prowlarr
- Linux/macOS setup script (`setup.sh`)
- Search results update to "grabbed"/"no grab" after feedback

### UX Polish
- Compact setup wizard progress indicator
- Updated welcome/complete page content for alpha
- Disabled Radarr in UI with future release notes
- Dashboard reorder (Recent Activity first)
- Getting Started shown on Dashboard
- Tooltips for searched/eligible counts
- Clickable search history entries
- UTC timezone on all datetimes
- Friendly error messages for Prowlarr/Discord URLs

### Security
- Pre-alpha audit: 0 Critical, 2 High (1 fixed, 1 documented)
- Sync status response limited for unauthenticated users

### Infrastructure
- Logging overhaul: truncation, dedup, reduced rotation
- Code simplification: shared Jinja filters, extracted components
- generate-secrets.sh parity with Windows version

---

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
