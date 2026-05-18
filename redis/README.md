# Redis with Commander

Redis cache with web-based management interface.

## Services

- **Redis 7** - Port 6379
- **Redis Commander** - Port 8081

## Setup

```bash
cp .env.example .env
docker-compose up -d
```

## Access

- **Redis Commander**: http://localhost:8081

## Connect via CLI

```bash
docker exec -it redis redis-cli -a redis123
```

## Data Persistence

Data stored in `redis_data` volume.
