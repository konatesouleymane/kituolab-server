# Networking

This document describes the network architecture and remote connectivity configuration of Kituolab Server.

## Network Overview

Kituolab Server is connected to a local network through Wi-Fi and uses Tailscale for private remote connectivity.

The infrastructure combines local networking, secure remote access, and external application access.

## Network Components

| Component | Purpose |
|---|---|
| Wi-Fi | Local network connectivity |
| Tailscale | Private remote connectivity |
| Cloudflare Tunnel | External access to hosted applications |
| Nginx | HTTP reverse proxy |
| UFW | Network traffic filtering |
| Docker Bridge Networks | Container network communication |

## Remote Access

Tailscale provides private connectivity between the server and authorized devices.

It allows remote server administration without requiring direct exposure of SSH to the public internet.

## External Access

Cloudflare Tunnel provides an external access mechanism for hosted applications.

It establishes an outbound connection from the server to Cloudflare, avoiding the need to expose application ports directly to the internet.

## Reverse Proxy

Nginx is installed as the web server and reverse proxy.

It receives HTTP requests and forwards them to backend services according to its configuration.

## Network Ports

The following services use local ports on the server:

| Service | Port | Exposure |
|---|---:|---|
| SSH | 22 | Server network interfaces |
| Nginx | 80 | Server network interfaces |
| Crop Yield API | 8002 | Localhost |
| PyShort | 8001 | Localhost |
| PostgreSQL | 5432 | Localhost |

## Network Security

The network configuration follows these principles:

- Use Tailscale for private remote connectivity.
- Restrict direct access to backend application ports.
- Keep PostgreSQL bound to localhost.
- Use Cloudflare Tunnel for external application access.
- Apply firewall rules through UFW.
- Avoid unnecessary public service exposure.

## Documentation Notes

Private IP addresses, authentication credentials, access tokens, and other sensitive network information are intentionally excluded from this repository.
