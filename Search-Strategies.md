# Search Strategies

When creating a search queue, you choose a strategy that determines what content is searched.

## Missing

Searches for content that doesn't exist on disk. Uses Sonarr's `/api/v3/wanted/missing` or Radarr's equivalent.

**Best for:** Filling gaps in your library — episodes never downloaded, movies not yet grabbed.

**Caveat:** Includes intentionally deleted content unless you unmonitor it in Sonarr/Radarr or exclude it in Splintarr.

## Cutoff Unmet

Searches for content that exists but is below the quality profile cutoff. Only upgrades quality — never re-downloads deleted content.

**Best for:** Quality upgrades — replacing 720p copies with 1080p, or HDTV with Bluray.

**Caveat:** Generates more indexer API calls per item (searching for better releases when one already exists).

## Recent

Same as Missing, but sorted by air date (Sonarr) or added date (Radarr) descending, and typically run with a higher frequency. With v0.3.0 scoring, the "recent" strategy uses a 2.0x recency weight, making it aggressive about newly aired content.

**Best for:** Catching newly aired episodes quickly, before they disappear from indexers.

## Custom

*Added in v1.2.0*

A fully configurable strategy that lets you target specific content with dropdown filters. Unlike the other strategies, Custom can combine Missing and Cutoff Unmet searches in a single queue.

### Available Filters

| Filter | Options | Description |
|--------|---------|-------------|
| **Year range** | Start year, end year | Only search content from a specific year range |
| **Quality profile** | Dropdown (auto-populated) | Target a specific quality profile from your library |
| **Series status** | Continuing, Ended, Upcoming | Filter by series production status |

### Combined Strategy

Custom is the only strategy that allows combining Missing + Cutoff Unmet. This is an explicit opt-in exception to the strategy isolation principle — useful for targeted "fix everything in this category" queues.

### Quality Profile Auto-Population

Quality profiles in the filter dropdown are populated from your actual library data (distinct profiles found across your library items), not from Sonarr's profile list. This means you only see profiles that are actually in use.

### Preview Integration

Custom filters integrate with the Preview/Dry Run feature (v1.1.0). Click "Preview Next Run" to see exactly which items match your filters before executing.

---

## Queue Presets

*Added in v0.2.1*

The Create Queue modal offers three built-in presets:

| Preset | Strategy | Recurring | Interval | Use Case |
|--------|----------|-----------|----------|----------|
| **Aggressive Missing** | missing | Yes | 1 hour | Fast gap-filling |
| **Weekly Cutoff Unmet** | cutoff_unmet | Yes | 168 hours (7 days) | Gradual quality upgrades |
| **New Releases** | recent | Yes | 4 hours | Catch newly aired content |

Presets pre-fill the form — you can override any field before creating.

## Per-Queue Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `max_items_per_run` | 50 | How many items to search per execution (1-500) |
| `cooldown_mode` | adaptive | `adaptive` (tiered by age) or `flat` (fixed hours) |
| `cooldown_hours` | — | Fixed cooldown when mode is `flat` (1-336 hours) |
| `interval_hours` | varies | How often the queue runs (1-168 hours) |
| `schedule_mode` | interval | `interval` (every N hours), `daily` (specific time), or `weekly` (specific days + time) |
| `schedule_time` | — | Time of day (HH:MM) for daily/weekly modes |
| `schedule_days` | — | Days of the week for weekly mode (e.g., Mon, Wed, Fri) |
| `jitter_minutes` | 0 | Random delay (0-15 min) added to scheduled runs to prevent thundering herd |
| `budget_aware` | false | When enabled, auto-sizes batch based on remaining indexer budget |

## Schedule Modes

*Added in v1.3.0*

Queue scheduling supports three modes, selectable in the Create/Edit Queue modal:

### Every N Hours (Interval)

The default mode. The queue runs on a fixed interval (1-168 hours). This is the same behavior as all previous versions.

### Daily at Specific Time

The queue runs once per day at a specific time (HH:MM, 24-hour format). Useful for off-peak searches -- schedule heavy queues for overnight when indexer load is low.

### Weekly on Specific Days

The queue runs on selected days of the week at a specific time. Choose one or more days (e.g., Monday, Wednesday, Friday). Good for cutoff unmet queues that only need to run a few times per week.

### Jitter

All three modes support a jitter setting (0-15 minutes). When jitter is enabled, a random delay up to the configured minutes is added before each run. This prevents multiple queues from hitting indexers at exactly the same time (thundering herd).

### Budget-Aware Toggle

When `budget_aware` is enabled, the queue automatically adjusts its `max_items_per_run` based on remaining indexer budget. If indexer usage is high, the batch size is reduced. This integrates with the Indexer Budget Visibility feature (v1.3.0) to avoid exceeding indexer rate limits.

## Clone Queue

*Added in v0.2.1*

Click "Clone" on any queue card to create a copy with the same settings. The Create modal opens pre-filled — change the instance or name and submit.
