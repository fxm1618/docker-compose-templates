# PostgreSQL with pgAdmin

PostgreSQL database with web-based administration interface.

## Services

- **PostgreSQL 15** - Port 5432
- **pgAdmin 4** - Port 5050

## Setup

```bash
cp .env.example .env
docker-compose up -d
```

## Access

- **pgAdmin**: http://localhost:5050
  - Email: admin@admin.com
  - Password: admin123

## Connect to PostgreSQL

In pgAdmin, add new server:
- Host: postgres
- Port: 5432
- Username: admin
- Password: admin123
- Database: mydb

## Data Persistence

Data is stored in Docker volumes:
- `postgres_data` - Database files
- `pgadmin_data` - pgAdmin settings
