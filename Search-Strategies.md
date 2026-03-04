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

## Clone Queue

*Added in v0.2.1*

Click "Clone" on any queue card to create a copy with the same settings. The Create modal opens pre-filled — change the instance or name and submit.
