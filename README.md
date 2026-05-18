# Docker Compose Templates

A collection of production-ready Docker Compose templates for common development services.

## Available Templates

- **PostgreSQL** - Database with pgAdmin
- **MySQL** - Database with phpMyAdmin
- **MongoDB** - NoSQL database with Mongo Express
- **Redis** - In-memory cache with Redis Commander
- **Nginx** - Reverse proxy with SSL support
- **Full Stack** - Complete MERN/PERN stack

## Quick Start

```bash
# Clone the repository
git clone https://github.com/fxm1618/docker-compose-templates.git
cd docker-compose-templates

# Choose a template
cd postgresql

# Start services
docker-compose up -d

# Stop services
docker-compose down
```

## Template Structure

Each template includes:
- `docker-compose.yml` - Service configuration
- `.env.example` - Environment variables template
- `README.md` - Specific usage instructions

## Usage

1. Copy `.env.example` to `.env`
2. Customize environment variables
3. Run `docker-compose up -d`

## Requirements

- Docker 20.10+
- Docker Compose 2.0+

## License

MIT
