# Nginx Reverse Proxy

Nginx web server and reverse proxy with SSL support.

## Services

- **Nginx** - Ports 80, 443

## Setup

```bash
cp .env.example .env
docker-compose up -d
```

## Access

- **Web**: http://localhost

## Configuration

- `nginx.conf` - Main configuration
- `conf.d/` - Site configurations
- `html/` - Static files
- `ssl/` - SSL certificates

## Add SSL

Place certificates in `ssl/` directory and update `conf.d/default.conf`.
