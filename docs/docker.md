# Docker Infrastructure

This document describes the Docker environment running on Kituolab Server.

## Overview

Docker is used to containerize and run backend applications and database services.

Docker Compose is used to manage multi-container application environments.

## Installed Versions

| Component | Version |
|---|---|
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |

## Active Containers

The following containers are currently running:

| Container | Image | Status | Local Port |
|---|---|---|---|
| crop-yield-api-api-1 | crop-yield-api-api | Running | 8002 |
| pyshort-docker | pyshort:1.1 | Running | 8001 |
| kituolab-postgres | postgres:17 | Healthy | 5432 |

## Containerized Applications

### Crop Yield Prediction API

- **Image:** `crop-yield-api-api:latest`
- **Container:** `crop-yield-api-api-1`
- **Internal port:** 8000
- **Host binding:** 127.0.0.1:8002
- **Application:** FastAPI

### PyShort

- **Image:** `pyshort:1.1`
- **Container:** `pyshort-docker`
- **Internal port:** 8000
- **Host binding:** 127.0.0.1:8001

### PostgreSQL

- **Image:** `postgres:17`
- **Container:** `kituolab-postgres`
- **Host binding:** 127.0.0.1:5432
- **Health status:** Healthy

## Docker Images

The following images are present on the server:

- `crop-yield-api-api:latest`
- `postgres:17`
- `postgres:latest`
- `pyshort:1.0`
- `pyshort:1.1`

Some images are not currently used by running containers.

## Docker Networks

The server uses the following Docker networks:

| Network | Driver |
|---|---|
| bridge | bridge |
| crop-yield-api_default | bridge |
| host | host |
| none | null |
| postgresql_default | bridge |

Docker networks provide communication between containers and isolate application environments.

## Docker Volumes

Two local Docker volumes are currently listed:

- `postgresql_postgres_data`
- An automatically generated volume identifier.

Docker volumes provide persistent storage independently of container lifecycles.

## Port Binding Strategy

Application and database containers are bound to the server's loopback interface (`127.0.0.1`).

This prevents direct access to their published ports through external network interfaces.

## Container Management

Useful commands for managing the Docker environment:

```bash
# List running containers
docker ps

# List all containers
docker ps -a

# List available images
docker images

# List Docker networks
docker network ls

# List Docker volumes
docker volume ls

# Display Docker Compose version
docker compose version
```

## Infrastructure Notes

- Applications run in isolated containers.
- Docker Compose manages application environments.
- PostgreSQL uses persistent Docker storage.
- Container ports are bound to localhost.
- Unused images and stopped containers may remain on the server for maintenance purposes.</Writing
