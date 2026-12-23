# Server Maintenance

This document describes common maintenance and monitoring operations for Kituolab Server.

## System Services

The following system services are used by the infrastructure:

| Service | Purpose |
|---|---|
| Docker | Container management |
| Nginx | Reverse proxy |
| Cloudflared | Cloudflare Tunnel connectivity |
| Tailscaled | Private network connectivity |

### Check Service Status

Check whether all four services are running:

```bash
systemctl is-active docker nginx cloudflared tailscaled
```

Inspect an individual service:

```bash
sudo systemctl status docker
sudo systemctl status nginx
sudo systemctl status cloudflared
sudo systemctl status tailscaled
```

## Docker Monitoring

### List Running Containers

```bash
docker ps
```

### Monitor Resource Usage

```bash
docker stats
```

### Inspect Container Logs

```bash
docker logs --tail 50 kituolab-postgres
docker logs --tail 50 pyshort-docker
docker logs --tail 50 crop-yield-api-api-1
```

## System Resource Monitoring

### Memory Usage

```bash
free -h
```

### Disk Usage

```bash
df -h /
```

### System Uptime and Load

```bash
uptime
```

These commands help monitor memory consumption, available storage, and system load.

## System Updates

Check for available Debian package updates:

```bash
sudo apt update
sudo apt list --upgradable
```

Install available package updates:

```bash
sudo apt upgrade
```

After kernel updates, check whether a system reboot is required.

## Database Backup Maintenance

PostgreSQL backups are automated through Cron.

- Backup script: `/opt/postgresql/backup.sh`
- Synchronization script: `/opt/postgresql/sync-backups.sh`
- Local backup directory: `/opt/postgresql/backups`
- Backup frequency: Daily at 02:00
- Remote synchronization: Every 15 minutes

Inspect backup logs:

```bash
tail -n 50 /opt/postgresql/backups/backup.log
tail -n 50 /opt/postgresql/backups/sync.log
```

List available backups:

```bash
ls -lh /opt/postgresql/backups/
```

## Network and Access Monitoring

### Check Listening Ports

```bash
sudo ss -lntp
```

### Check Nginx Configuration

```bash
sudo nginx -t
```

### Inspect Cloudflare Tunnel Logs

```bash
sudo journalctl -u cloudflared -n 50 --no-pager
```

### Check Tailscale Status

```bash
tailscale status
```

## Maintenance Principles

- Monitor disk space and memory usage regularly.
- Check container and system service status.
- Review backup logs to detect failures.
- Verify that remote backup synchronization is working.
- Apply system security updates.
- Keep credentials and private configuration files outside the Git repository.
- Test database restoration separately from backup creation.

## Important Notes

Maintenance commands should be executed with appropriate privileges.

System updates and service restarts may temporarily interrupt hosted applications. Plan these operations accordingly.
