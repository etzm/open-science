# HedgeDoc for OpenScience-Foundation

Collaborative real-time Markdown editor for the OpenScience-Foundation community.

## Quick Start

### Prerequisites

- Docker and Docker Compose installed on your server
- A domain name pointing to your server (e.g. `pad.example.org`)
- TLS certificates (e.g. via Let's Encrypt)

### 1. Configure

```bash
cd hedgedoc
cp .env.example .env
```

Edit `.env` and fill in:
- `DB_PASSWORD` — a strong random password
- `HEDGEDOC_DOMAIN` — your domain (e.g. `pad.yourorg.org`)
- `SESSION_SECRET` — generate with `openssl rand -hex 32`
- `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` — from GitHub OAuth app (see below)

### 2. Create GitHub OAuth App

1. Go to **GitHub > Organization Settings > Developer settings > OAuth Apps**
   (https://github.com/organizations/OpenScience-Foundation/settings/applications)
2. Click **New OAuth App**
3. Fill in:
   - **Application name:** `HedgeDoc`
   - **Homepage URL:** `https://pad.yourorg.org`
   - **Authorization callback URL:** `https://pad.yourorg.org/auth/github/callback`
4. Copy the **Client ID** and **Client Secret** into your `.env` file

### 3. Start

```bash
docker compose up -d
```

HedgeDoc will be available at `http://localhost:3000` (or behind your reverse proxy).

### 4. Reverse Proxy (production)

An example Nginx config is provided in `nginx/hedgedoc.conf`. Adjust the `server_name` and SSL certificate paths, then:

```bash
sudo cp nginx/hedgedoc.conf /etc/nginx/sites-available/hedgedoc
sudo ln -s /etc/nginx/sites-available/hedgedoc /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

## Maintenance

```bash
# View logs
docker compose logs -f hedgedoc

# Stop
docker compose down

# Update to a new version (edit image tag in docker-compose.yml first)
docker compose pull && docker compose up -d

# Backup database
docker compose exec database pg_dump -U hedgedoc hedgedoc > backup.sql
```
