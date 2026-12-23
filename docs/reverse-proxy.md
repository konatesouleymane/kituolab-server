# Reverse Proxy and External Access

This document describes how Nginx and Cloudflare Tunnel provide access to applications hosted on Kituolab Server.

## Nginx

Nginx is installed as a reverse proxy and listens on port `80` on all network interfaces.

- **Configuration directory:** `/etc/nginx/`
- **Enabled site:** `default`
- **Configuration file:** `/etc/nginx/sites-available/default`
- **Listening port:** `80`
- **Static files:** `/opt/pyshort/app/staticfiles/`

### Current Routing Configuration

The active Nginx configuration defines two locations:

| Location | Destination |
|---|---|
| `/static/` | PyShort static files |
| `/` | `http://127.0.0.1:8000` |

Nginx forwards the original host, client IP, forwarding chain, and protocol through HTTP headers.

The application behind port `8000` is PyShort, served by Gunicorn.

## Cloudflare Tunnel

Cloudflare Tunnel provides external access to hosted applications without requiring direct inbound access to the server.

### Service Configuration

| Component | Configuration |
|---|---|
| Service | `cloudflared` |
| Service manager | systemd |
| Startup | Enabled |
| Restart policy | On failure |
| Authentication | Token file |
| Transport observed | QUIC |

The service is started through systemd using a token stored outside the project repository.

### Service Management

```bash
sudo systemctl status cloudflared
sudo systemctl restart cloudflared
sudo journalctl -u cloudflared -n 50 --no-pager
```

Cloudflare Tunnel routing rules are managed separately from the local Nginx configuration.

## Network Architecture

- Nginx listens on port `80`.
- PyShort is served locally by Gunicorn on port `8000`.
- Docker-hosted applications expose their services on localhost ports `8001` and `8002`.
- Cloudflare Tunnel establishes outbound connections to Cloudflare's network.

## Operational Notes

- Nginx configuration is validated with `nginx -t`.
- Cloudflare Tunnel runs as a systemd service.
- Tunnel logs may contain connection timeouts and automatic reconnection attempts.
- Authentication tokens and private credentials must never be committed to this repository.

## Security

- Application ports are bound to localhost where configured.
- Cloudflare Tunnel avoids the need to expose application ports directly to the public internet.
- Sensitive authentication files remain outside the Git repository.
