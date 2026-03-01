# Search Intelligence

*Added in v0.3.0*

Search Intelligence is Splintarr's core differentiator — making searches smarter, not just scheduled. It consists of three integrated features:

## Adaptive Search Prioritization

Every search run scores all wanted items before deciding what to search. Items are scored 0-100 based on three factors:

### Scoring Factors

| Factor | Range | Description |
|--------|-------|-------------|
| **Recency** | 0-40 | How recently the content aired or was added |
| **Attempts** | 0-30 | How many times it's been searched (fewer = higher) |
| **Staleness** | 0-30 | Time since last search (longer = higher) |

### Recency Tiers

| Content Age | Score |
|-------------|-------|
| < 24 hours | 40 |
| < 7 days | 30 |
| < 30 days | 20 |
| < 1 year | 10 |
| > 1 year | 5 |

### Strategy Weights

Different search strategies emphasize different factors:

| Strategy | Recency | Attempts | Staleness | Rationale |
|----------|---------|----------|-----------|-----------|
| **Missing** | 1.5x | 0.8x | 0.7x | Fresh content is most likely available on indexers |
| **Cutoff Unmet** | 0.7x | 0.8x | 1.5x | Spread upgrade searches over time |
| **Recent** | 2.0x | 0.5x | 0.5x | Heavily prioritize recently aired |

### Batch Limits

Each queue has a `max_items_per_run` setting (default 50, range 1-500). Only the top N items by score are searched each run. This ensures API calls are spent on the highest-priority items.

### Transparency

Every search log entry shows the item's score and the dominant factor:

```
✔ Breaking Bad S05E12 — Score: 82 (recently aired) • Searched
⏭ Breaking Bad S01E01 — Score: 12 (searched 15x, low results) • Skipped: cooldown
```

## Tiered Cooldowns

Replaces the old flat 24-hour cooldown with age-aware variable cooldowns.

### Adaptive Mode (default)

| Content Age | Base Cooldown |
|-------------|--------------|
| < 24 hours | 6 hours |
| < 7 days | 12 hours |
| < 30 days | 24 hours |
| < 1 year | 72 hours |
| > 1 year | 7 days |

### Exponential Backoff

Each search that doesn't result in a grab doubles the effective cooldown:

```
Base cooldown: 24 hours
After 1 miss:  48 hours
After 2 misses: 96 hours
After 3 misses: 192 hours (8 days)
...
Capped at 14 days
```

Backoff resets when a grab is confirmed.

### Flat Mode

Per-queue override: set `cooldown_mode = flat` and `cooldown_hours` to use a fixed cooldown for all items regardless of age.

### Persistence

Cooldown data is stored in the database (LibraryItem.last_searched_at), so it survives container restarts. The old in-memory cooldown was lost on every restart.

## Search Result Feedback Loop

After each search run, Splintarr schedules a follow-up check (default 15 minutes later) to see if any of the triggered searches actually resulted in downloads.

### How It Works

1. Search run completes, triggering N search commands in Sonarr/Radarr
2. A one-shot scheduled job fires after `FEEDBACK_CHECK_DELAY_MINUTES` (default 15)
3. For each command, polls `GET /api/v3/command/{id}` to check completion status
4. For completed commands, checks if the item now has a file
5. Updates `LibraryItem.grabs_confirmed` and `last_grab_at`
6. Enriches the search log with `grab_confirmed: true/false`

### Impact on Scoring

Grab data feeds back into the scoring and cooldown systems:
- Items with high grab rates maintain their priority
- Items with many searches but no grabs get deprioritized (via the attempts factor)
- Exponential cooldown backoff uses `consecutive_failures = search_attempts - grabs_confirmed`

### Dashboard Metric

The dashboard shows a **grab rate** percentage: `total grabs / total searches triggered` across all library items.
