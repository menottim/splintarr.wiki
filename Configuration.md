# Configuration

All configuration is via environment variables or Docker secret files.

## Secrets (Required)

These must be set via Docker secrets (`/run/secrets/`) or environment variables. Minimum 32 characters each.

| Secret | Env Var | Secret File | Purpose |
|--------|---------|-------------|---------|
| JWT key | `SECRET_KEY` | `SECRET_KEY_FILE` | Signs authentication tokens |
| Pepper | `PEPPER` | `PEPPER_FILE` | Password hashing salt |
| DB key | `DATABASE_KEY` | `DATABASE_KEY_FILE` | SQLCipher database encryption |

Generate all three with: `bash scripts/generate-secrets.sh`

## Application Settings

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| `ENVIRONMENT` | `production` | development/production/test | App environment |
| `LOG_LEVEL` | `INFO` | DEBUG/INFO/WARNING/ERROR | Logging verbosity |
| `HOST` | `0.0.0.0` | — | Server bind address |
| `PORT` | `7337` | 1-65535 | Server port |
| `WORKERS` | `1` | 1-8 | Worker processes (keep at 1) |

## Security Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `ALLOW_LOCAL_INSTANCES` | `false` | Allow private IPs in instance URLs (homelab mode) |
| `SECURE_COOKIES` | `true` | HttpOnly + Secure + SameSite=Strict cookies |
| `TRUSTED_HOSTS` | `localhost,127.0.0.1` | Comma-separated trusted hostnames |
| `CORS_ORIGINS` | `http://localhost:7337` | Allowed CORS origins |
| `MAX_FAILED_LOGIN_ATTEMPTS` | `5` | Attempts before account lockout |
| `ACCOUNT_LOCKOUT_DURATION_MINUTES` | `30` | Lockout duration (exponential tiers) |

## Token Settings

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `15` | 5-60 | JWT access token lifetime |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `30` | 1-90 | Refresh token lifetime |

## Rate Limiting

| Setting | Default | Description |
|---------|---------|-------------|
| `RATE_LIMIT_PER_MINUTE` | `60` | Global API rate limit per IP |
| `AUTH_RATE_LIMIT_PER_MINUTE` | `5` | Auth endpoint rate limit per IP |

## External API Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `API_REQUEST_TIMEOUT` | `30` | HTTP timeout for Sonarr/Radarr calls (seconds) |
| `API_MAX_RETRIES` | `3` | Retry attempts for failed API calls |

## Search Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `SEARCH_INTERVAL_HOURS` | `24` | Default search queue interval |
| `MAX_CONCURRENT_SEARCHES` | `5` | Max concurrent search operations |
| `LIBRARY_SYNC_INTERVAL_HOURS` | `6` | Hours between library syncs |
| `FEEDBACK_CHECK_DELAY_MINUTES` | `15` | Minutes before checking search results for grabs |

## Health Monitoring

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| `HEALTH_CHECK_INTERVAL_MINUTES` | `5` | 1-60 | Minutes between instance health checks |
| `HEALTH_CHECK_RECOVERY_THRESHOLD` | `2` | 1-10 | Consecutive healthy checks before resuming queues |

## Database Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `DATABASE_URL` | `sqlite:///./data/splintarr.db` | Database file path |
| `DATABASE_CIPHER` | `aes-256-cfb` | SQLCipher cipher algorithm |
| `DATABASE_KDF_ITER` | `256000` | Key derivation iterations (64K-10M) |
