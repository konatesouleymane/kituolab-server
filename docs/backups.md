# PostgreSQL Backup System

This document describes the automated PostgreSQL backup and synchronization system running on Kituolab Server.

## Overview

Kituolab Server uses automated PostgreSQL backups to protect database data and maintain a remote copy on a personal computer.

The backup process is implemented with Bash scripts, Docker, PostgreSQL tools, SSH, rsync, and Cron.

## Backup Configuration

| Component | Configuration |
|---|---|
| Database | `kituolab` |
| PostgreSQL Container | `kituolab-postgres` |
| Backup Format | Custom (`.dump`) |
| Local Backup Directory | `/opt/postgresql/backups` |
| Retention Policy | 7 latest backups |
| Backup Script | `/opt/postgresql/backup.sh` |
| Synchronization Script | `/opt/postgresql/sync-backups.sh` |

## Backup Process

The backup script performs the following operations:

1. Creates a timestamped backup filename.
2. Runs `pg_dump` inside the PostgreSQL container.
3. Exports the database using PostgreSQL Custom format.
4. Writes the backup to a temporary file.
5. Validates the backup using `pg_restore --list`.
6. Renames the temporary file after successful validation.
7. Removes older backups and keeps the 7 latest files.
8. Attempts to synchronize backups to the personal computer.

If the backup creation or validation fails, the backup is not finalized.

## Backup Schedule

Cron manages the automated backup tasks.

| Task | Schedule |
|---|---|
| PostgreSQL Backup | Every day at 02:00 |
| Remote Synchronization | Every 15 minutes |

## Remote Synchronization

Backups are synchronized to a personal computer using `rsync` over SSH.

- **Transfer protocol:** SSH
- **Synchronization tool:** rsync
- **Destination directory:** `~/backups/kituolab-postgresql/`
- **Remote connectivity:** Tailscale
- **Authentication:** SSH key-based authentication

The synchronization script uses a lock file to prevent multiple synchronization processes from running simultaneously.

## Logging

Cron redirects task output to log files:

- `backup.log` — backup execution logs.
- `sync.log` — synchronization logs.

Both files are stored in `/opt/postgresql/backups`.

## Security

- Backup files are created with restrictive permissions using `umask 077`.
- Remote transfers use SSH key-based authentication.
- Database credentials and private SSH keys are not stored in this repository.
- Backup traffic is transmitted through the private Tailscale network.

## Recovery

PostgreSQL Custom-format backups can be inspected and restored using PostgreSQL's `pg_restore` utility.

A recovery procedure should be tested separately to verify that backups can successfully restore the database.

## Infrastructure Notes

The backup system provides local database backups and a remote copy on a separate computer.

The retention policy limits the number of local backup files to seven. Remote retention is not automatically limited by the synchronization script.
