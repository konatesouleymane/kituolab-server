# Security

This document describes the security measures implemented on Kituolab Server.

## Security Overview

Kituolab Server uses several security mechanisms to control network access, protect hosted services, and reduce unnecessary exposure.

The security configuration combines firewall rules, private remote connectivity, restricted service bindings, and secure external access.

## Firewall

UFW (Uncomplicated Firewall) is used to manage incoming and outgoing network traffic.

Current configuration:

| Setting | Configuration |
|---|---|
| Firewall | UFW |
| Status | Active |
| Default incoming policy | Deny |
| Default outgoing policy | Allow |
| SSH | TCP port 22 allowed |
| HTTP | TCP port 80 allowed |
| Routed traffic | Deny |

## Remote Access Security

Tailscale provides private connectivity between authorized devices.

It is used for remote server administration and communication between devices without relying exclusively on public IP access.

SSH is also permitted by the firewall on TCP port 22. Therefore, SSH access is not restricted exclusively to the Tailscale interface.

## Service Isolation

Backend applications and the PostgreSQL database use localhost port bindings.

This prevents direct access to these service ports through the server's external network interfaces.

| Service | Port | Binding |
|---|---:|---|
| Crop Yield API | 8002 | 127.0.0.1 |
| PyShort | 8001 | 127.0.0.1 |
| PostgreSQL | 5432 | 127.0.0.1 |

## External Access

Cloudflare Tunnel provides an external access mechanism for hosted applications.

It avoids the need to expose backend application ports directly to the public internet.

## Database Security

PostgreSQL is configured to listen through a localhost port binding.

This limits direct network access to the database from other machines.

Database credentials must be stored outside the public repository.

## Sensitive Information

The following information must never be committed to this repository:

- Passwords and database credentials.
- API keys and access tokens.
- SSH private keys.
- Secret environment variables.
- Private configuration files containing credentials.

## Security Principles

The infrastructure follows these security principles:

- Minimize unnecessary network exposure.
- Restrict access to internal services.
- Use private connectivity for remote administration.
- Apply firewall rules.
- Keep sensitive information outside version control.
- Review service configurations regularly.

## Future Improvements

Potential security improvements include:

- Reviewing SSH authentication settings.
- Implementing more restrictive SSH access rules.
- Monitoring system logs.
- Regularly updating system packages and containers.
- Reviewing firewall rules and exposed services.
- Implementing automated security checks.
