# Kituolab Server

Personal self-hosted infrastructure built to learn and practice Linux system administration, networking, containerization, backend deployment, and server security.

## Overview

Kituolab Server is a personal home server running Debian GNU/Linux 13 (Trixie).

It provides an environment for hosting backend applications, managing databases, experimenting with deployment workflows, and developing practical infrastructure administration skills.

## Hardware

| Component | Specification |
|---|---|
| Device | HP EliteBook 840 G2 |
| Processor | Intel Core i7-5600U |
| CPU | 2 Cores / 4 Threads |
| Memory | 8 GB RAM |
| Storage | 160 GB HDD |
| Architecture | AMD64 |
| Operating System | Debian GNU/Linux 13 |

## Technology Stack

- **Operating System:** Debian 13
- **Containerization:** Docker
- **Container Management:** Docker Compose
- **Web Server:** Nginx
- **Database:** PostgreSQL 17
- **Backend:** FastAPI
- **Remote Access:** Tailscale
- **External Access:** Cloudflare Tunnel
- **Firewall:** UFW
- **Task Automation:** Cron

## Hosted Applications

### Crop Yield Prediction API

A machine learning prediction API developed with FastAPI and deployed on Kituolab Server.

### PyShort

A URL shortening application hosted on Kituolab Server.

Each application is maintained in its own repository, where its source code and technical documentation are managed.

## Infrastructure Features

- Remote server administration.
- Containerized application deployment.
- PostgreSQL database management.
- Automated database backups.
- Remote connectivity through Tailscale.
- External application access through Cloudflare Tunnel.
- Firewall configuration and network access control.
- Reverse proxy configuration with Nginx.
- Automated backup synchronization to a remote computer.

## Repository Structure

```text
kituolab-server/
├── docs/
│   ├── hardware.md
│   ├── networking.md
│   ├── security.md
│   ├── docker.md
│   ├── database.md
│   ├── backups.md
│   ├── reverse-proxy.md
│   └── maintenance.md
├── scripts/
│   └── README.md
├── services/
│   ├── README.md
│   ├── pyshort.md
│   └── crop-yield-api.md
└── README.md
```

## Documentation

The `docs/` directory contains technical documentation covering:

- Server hardware and specifications.
- Network configuration and remote access.
- Security and firewall configuration.
- Docker infrastructure.
- PostgreSQL database management.
- Database backup and synchronization.
- Nginx reverse proxy and external access.
- Server maintenance and monitoring.

## Security

Security measures and configurations documented in this project include:

- UFW firewall configuration.
- Tailscale for private remote connectivity.
- PostgreSQL bound to localhost.
- Cloudflare Tunnel for external application access.
- Network restrictions on application and database services.

Sensitive credentials, private keys, access tokens, and environment variables are never stored in this repository.

## Project Goals

- Improve Linux system administration skills.
- Understand networking and remote access.
- Practice Docker-based application deployment.
- Learn infrastructure security.
- Build reliable backend hosting environments.
- Develop practical DevOps and MLOps skills.

## Status

Personal infrastructure project — actively maintained.

## Author

**Souleymane Konaté**

GitHub: [konatesouleymane](https://github.com/konatesouleymane)
