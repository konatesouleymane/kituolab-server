# Kituolab Server Architecture

This diagram represents the currently deployed infrastructure and its verified network connections.

## Architecture Diagram

```mermaid
flowchart TB
    INTERNET["Internet"]

    subgraph SERVER["Kituolab Server - Debian 13"]
        direction TB

        subgraph ACCESS["External and Remote Access"]
            CF["Cloudflare Edge"]
            TUNNEL["Cloudflare Tunnel<br/>cloudflared service"]
            TS["Tailscale"]
            SSH["SSH Server<br/>Port 22"]
        end

        NGINX["Nginx<br/>Port 80"]

        GUNICORN["PyShort - Gunicorn<br/>127.0.0.1:8000"]

        STATIC["PyShort Static Files<br/>/opt/pyshort/app/staticfiles/"]

        subgraph DOCKER["Docker Infrastructure"]
            PYSHORT["PyShort Container<br/>127.0.0.1:8001"]
            API["Crop Yield API<br/>127.0.0.1:8002"]
            DB["PostgreSQL 17<br/>127.0.0.1:5432"]
        end
    end

    INTERNET <--> CF
    CF <--> TUNNEL

    TUNNEL -.-> ORIGIN["Tunnel origin<br/>Configured in Cloudflare Dashboard"]

    NGINX --> GUNICORN
    NGINX --> STATIC

    PYSHORT
    API
    DB

    TS <--> SSH

    classDef access fill:#e8f0fe,stroke:#3367d6,color:#172554
    classDef service fill:#e8f5e9,stroke:#388e3c,color:#14532d
    classDef database fill:#fff3e0,stroke:#ef6c00,color:#7c2d12
    classDef external fill:#f3e5f5,stroke:#8e24aa,color:#4a148c

    class CF,TUNNEL,TS,SSH access
    class NGINX,GUNICORN,PYSHORT,API service
    class DB database
    class INTERNET external
```

## Network Ports

| Service | Binding | Port |
|---|---|---|
| SSH | All interfaces | 22 |
| Nginx | All interfaces | 80 |
| PyShort Gunicorn | 127.0.0.1 | 8000 |
| PyShort Docker | 127.0.0.1 | 8001 |
| Crop Yield API | 127.0.0.1 | 8002 |
| PostgreSQL | 127.0.0.1 | 5432 |

## Notes

- Nginx currently forwards application requests to the host-based PyShort Gunicorn service.
- Nginx serves PyShort static files directly.
- The Docker applications expose their ports only on localhost.
- PostgreSQL is running in a Docker container.
- Cloudflare Tunnel runs as a systemd service.
- The Cloudflare Tunnel origin is managed through the Cloudflare dashboard and has not yet been verified.
- Tailscale provides private remote connectivity.
- No unverified application-to-database connections are represented.
