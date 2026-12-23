# PostgreSQL Database

This document describes the PostgreSQL database service running on Kituolab Server.

## Overview

PostgreSQL is used as the relational database management system for applications hosted on the server.

It runs inside a Docker container and provides persistent database storage.

## Installation

| Component | Configuration |
|---|---|
| Database System | PostgreSQL |
| Version | 17 |
| Deployment | Docker |
| Container | `kituolab-postgres` |
| Image | `postgres:17` |
| Host Port | 5432 |
| Binding Address | `127.0.0.1` |

## Database Configuration

The main application database is:

- **Database name:** `kituolab`
- **Database system:** PostgreSQL 17

The PostgreSQL service is published on the server's loopback interface.

This restricts direct access to the database port from external network interfaces.

## Persistent Storage

PostgreSQL data is stored using a Docker volume.

- **Volume:** `postgresql_postgres_data`
- **Driver:** `local`

Docker volumes allow database files to persist independently of the container lifecycle.

## Container Health

The PostgreSQL container uses Docker health checks.

The current observed status is `healthy`.

## Database Management

Useful commands for managing the database container:

```bash
# Check PostgreSQL container status
docker ps

# View PostgreSQL container logs
docker logs kituolab-postgres

# Open a PostgreSQL shell inside the container
docker exec -it kituolab-postgres psql -U postgres

# List databases from the PostgreSQL shell
\l
```

## Security

- PostgreSQL is bound to `127.0.0.1`.
- Database access is not directly exposed through the server's public network interfaces.
- Database credentials must remain outside the repository.
- Database backups are handled separately.

## Notes

Database configuration, credentials, backup procedures, and recovery operations are documented separately where necessary.
