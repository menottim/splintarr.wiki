# Discord Notifications

*Added in v0.2.0*

Splintarr sends Discord webhook notifications for meaningful events — not routine empty searches.

## Setup

1. Create a Discord webhook in your server (Server Settings → Integrations → Webhooks)
2. Copy the webhook URL
3. In Splintarr, go to Settings → Notifications
4. Paste the webhook URL and enable the events you want
5. Click "Test" to verify connectivity

## Event Types

Each event type can be independently enabled or disabled:

| Event | Trigger | Content |
|-------|---------|---------|
| **Search Completed** | Search run completes (including zero results) | Summary embed: items searched, items found, strategy, duration. Green/orange/red by result. |
| **Queue Failed** | Queue execution fails | Error details, consecutive failure count |
| **Instance Health** | Instance goes down or recovers | Status change with error message |
| **Library Sync** | Library sync completes | Instances synced, items synced, error count |
| **Update Available** | Update checker detects new version (once per version) | Current vs latest version, release URL |
| **Grab Confirmed** | Feedback check completes | Items checked, grabs confirmed count |
| **Budget Alert** | Indexer usage exceeds 80% threshold (per-period dedup) | Indexer name, usage %, alert threshold |

## Notification Design

- **Rich embeds** with poster thumbnails, item titles, quality profiles
- **Color coded**: green (success), orange (partial), red (failure)
- **Batched**: one summary per search run, not per item (prevents spam)
- **Fire-and-forget**: notification failures never block search execution

## Configuration

The webhook URL is **Fernet-encrypted** in the database — it is never stored in plaintext.

Settings are in the Notifications section of the Settings page (collapsible accordion).
