# Library Overview

*Added in v0.1.0*

The Library page shows a read-only mirror of your Sonarr and Radarr libraries inside Splintarr.

## Features

- **Poster grid** with series/movie artwork (cached locally)
- **Missing content view** filtered to show only items with missing episodes/files
- **Per-item detail** with episode breakdown by season (Sonarr) or file status (Radarr)
- **Search stats** showing search attempts, grabs confirmed, last searched date (v0.3.0+)
- **Exclusion badges** on items excluded from searches
- **Instance filter** to view one instance at a time
- **Clear filters** link to reset all active filters

## Library Sync

Splintarr pulls data from your *arr instances every `LIBRARY_SYNC_INTERVAL_HOURS` (default 6). The sync:

1. Fetches all series (Sonarr) or movies (Radarr) from the instance API
2. Upserts `LibraryItem` records with title, year, status, quality profile, episode counts
3. For Sonarr: fetches all episodes per series, upserts `LibraryEpisode` records with air dates and file status
4. Downloads poster images to local cache (`data/posters/{instance_id}/{content_type}/{external_id}.jpg`)
5. Cleans up items removed from the instance (with safety check — skips cleanup if API returns empty)

## Content Exclusions

*Added in v0.2.0*

Exclude specific items from all search queues:

- **Permanent** or **temporary** (7, 30, or 90 day) exclusions
- Exclude from library detail page or via bulk select on the grid
- Excluded items show a badge but remain visible
- Manage all exclusions on the dedicated Exclusions page
