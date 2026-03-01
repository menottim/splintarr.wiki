# Health Monitoring

*Added in v0.2.1*

Splintarr monitors the health of your Sonarr and Radarr instances and automatically manages search queues based on instance availability.

## How It Works

A background job runs every `HEALTH_CHECK_INTERVAL_MINUTES` (default 5) and pings each active instance's `/api/v3/system/status` endpoint.

### When an Instance Goes Down

1. Health check detects failure
2. All active queues for that instance are **automatically paused**
3. Queue error message set to "Paused: instance '{name}' unhealthy"
4. Discord notification sent (if enabled for `instance_health` events)
5. Dashboard shows red indicator with error details

### When an Instance Recovers

Recovery requires `HEALTH_CHECK_RECOVERY_THRESHOLD` (default 2) consecutive successful health checks to prevent flapping:

```
t=0   unhealthy → queues stay paused
t=5   healthy (1/2) → still paused (recovering)
t=10  healthy (2/2) → queues resumed ✓
```

If the instance flaps (goes down again during recovery), the counter resets.

### Dashboard Indicators

The System Status panel shows per-instance:
- Green dot = healthy (with response time in ms)
- Red dot = unhealthy (with error message on hover)
- Grey dot = never tested
- Failure count shown in tooltip

### Instance Cards

The Instances page shows:
- Response time (when healthy)
- Last error message (when unhealthy)
- Last checked timestamp

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `HEALTH_CHECK_INTERVAL_MINUTES` | `5` | How often to check each instance |
| `HEALTH_CHECK_RECOVERY_THRESHOLD` | `2` | Consecutive successes needed before resuming queues |

## Relationship to Queue Failsafe

Health monitoring works **alongside** the existing queue auto-deactivation:

- **Health monitoring** catches connectivity issues (instance down, network unreachable) and pauses queues **before** they try to search
- **Queue failsafe** catches API-level issues (bad API key, Sonarr internal errors) after 5 consecutive execution failures

Two layers, each catching different failure modes.
