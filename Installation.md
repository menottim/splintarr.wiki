# Installation

## Requirements

- Docker and Docker Compose
- A running Sonarr and/or Radarr instance
- Network access from the Splintarr container to your *arr instances

## Quick Start

### 1. Generate secrets

```bash
git clone https://github.com/menottim/splintarr.git
cd splintarr
bash scripts/generate-secrets.sh
```

This creates three secret files in `secrets/`:
- `db_key.txt` — database encryption key (SQLCipher AES-256)
- `secret_key.txt` — JWT signing key
- `pepper.txt` — password hashing pepper (Argon2id)

### 2. Start with Docker Compose

```bash
docker-compose up -d
```

### 3. Access the setup wizard

Open `http://localhost:7337` in your browser. The setup wizard will guide you through:

1. Creating an admin account
2. Adding your first Sonarr or Radarr instance
3. Configuring your first search queue

### 4. Verify health

```bash
curl http://localhost:7337/health
```

## Docker Compose Configuration

The default `docker-compose.yml` includes:

| Setting | Value | Notes |
|---------|-------|-------|
| Port | `127.0.0.1:7337:7337` | Localhost-only binding for security |
| Volumes | `./data:/data` | Database, posters, logs |
| Secrets | `./secrets/*.txt` | Mounted to `/run/secrets/` |
| Memory limit | 1 GB | With 256 MB reservation |
| CPU limit | 2 cores | With 0.5 core reservation |
| Restart | `unless-stopped` | Auto-restart on failure |
| Security | `no-new-privileges:true` | Prevent privilege escalation |

## Environment Variables

See [[Configuration]] for all available settings. Key variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `ALLOW_LOCAL_INSTANCES` | `false` | Set `true` for homelab (allows local IPs in instance URLs) |
| `SECURE_COOKIES` | `true` | Set `false` if not using HTTPS |
| `ENVIRONMENT` | `production` | Set `development` for debug mode |

## Upgrading

```bash
docker-compose pull
docker-compose up -d
```

The database schema updates automatically on startup. Your data is preserved in the `./data` volume.
