# Raspberry Pi Home Server

A self-hosted home server running on a Raspberry Pi: photos, files, and backups under my control. This README tells the story behind the project and documents the setup.

## Why This Project

I have an IoT and hardware background and have been tinkering with boards and small computers since school. I always wanted to turn that into a real project, something useful and under my own roof—but it took a concrete problem to push me over the edge.

That problem was storage. In 2021, Google ended free unlimited storage for Google Photos and folded everything into a 15 GB cap shared with Gmail and Drive. Beyond that, you pay. The change highlighted what had been true all along: my photos and files lived on someone else’s servers, under someone else’s rules. Data ownership was an illusion; privacy depended on a single company’s policies and pricing. I didn’t want to rent space for my own memories or worry about caps and price hikes.

So I decided to self-host. I’d keep my photos and files at home, on hardware I control, with backups I design. For photos I chose **Immich**—a self-hosted photo and video library with face detection, albums, and mobile apps that can replace Google Photos. For general file sync and sharing I added **Nextcloud**, so I have a Dropbox/Drive-style experience without sending everything to a third party. The rest of this document is the technical side: what runs, how it’s wired, and what I learned getting it there.

## Overview

This server replaces cloud photo and file services with self-hosted alternatives. The goal is data ownership, fewer subscriptions, and learning how to run and maintain real services at home. It is a self-hosted alternative to Google Photos, cloud file sync, and similar products, with everything under my control.

## Hardware

- **Raspberry Pi 5** (4-core ARM Cortex-A76, 8 GB RAM)
- **OS**: Debian 13 (Trixie)
- **Boot / system**: ~120 GB SD card (root and boot partition)
- **Bulk storage**: 5 TB external HDD (single partition, mounted for photos and file storage)

The large drive holds Immich’s library and Nextcloud’s data; the SD card runs the OS and Docker.

## Services

- **Immich** – Self-hosted photo and video library with face detection, albums, and mobile apps. Replaces Google Photos and similar services. Runs with PostgreSQL, Redis (Valkey), and a separate machine-learning container for face recognition and smart search.
- **Nextcloud** – File storage, sync, and sharing (like Dropbox/Google Drive). Runs with MariaDB as the database.
- **Pairdrop** – Quick device-to-device file sharing on the local network (optional extra).
- **Beszel** – Lightweight monitoring dashboard and agent. Tracks Raspberry Pi CPU, memory, network, Docker container stats, and disk usage (including the 5 TB drive) so I can see how the server is behaving over time.

All services run in Docker and are managed with Docker Compose.

The Beszel services look like this (keys/tokens omitted here on purpose):

```yaml
services:
  beszel:
    image: henrygd/beszel:latest
    container_name: beszel
    restart: unless-stopped
    environment:
      APP_URL: http://localhost:8090
    ports:
      - 8090:8090
    volumes:
      - ./beszel_data:/beszel_data
      - ./beszel_socket:/beszel_socket

  beszel-agent:
    image: henrygd/beszel-agent:latest
    container_name: beszel-agent
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./beszel_socket:/beszel_socket
      - ./beszel_agent_data:/var/lib/beszel-agent
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /mnt/disk1/.beszel:/extra-filesystems/sda1__5TB:ro
    environment:
      LISTEN: /beszel_socket/beszel.sock
      KEY: "<public key>"
      TOKEN: "<token>"
      HUB_URL: "http://localhost:8090"
```

## Migration

I moved my photos off Google Photos and Snapchat Memories into Immich. The process was high-level: export from each source (Google Takeout for Google Photos, in-app export for Snapchat), then bulk upload/import into Immich. No automation with tokens or custom scripts—just export from the origin, organize as needed, and import into Immich. It took a while but was straightforward once the exports were downloaded.

## Backup Strategy

Backups are automated with cron and [restic](https://restic.net/) to a remote, S3-compatible backend so data survives device failure or loss.

- **Daily (early AM)**  
  - Database dumps for Immich (PostgreSQL) and Nextcloud (MariaDB), then restic backup of those dumps.  
  - Separate job backs up configs and Docker Compose files (so the server can be rebuilt).
- **Weekly (Sunday)**  
  - Full incremental backup of the storage pool (the 5 TB volume) with restic.  
  - Optional OS/image backup for disaster recovery.  
  - Snapshot verification to ensure backups are readable and consistent.
- **Retention**  
  - Restic forget/prune: keep 2 daily, 2 weekly, and 6 monthly snapshots.  
  - Old backup logs are cleaned up on a schedule.

So: databases and configs daily, full data weekly, with retention and verification so nothing grows forever and backups stay restorable.

## What I Learned

- **Linux administration** – Debian, mounts, users, cron, and basic troubleshooting on a headless box.
- **Docker and Compose** – Running multiple services in containers, wiring them with networks and volumes, and keeping them up with `docker compose`.
- **Self-hosting tradeoffs** – Uptime, backups, and updates are on me; the upside is full control and no vendor lock-in.
- **Data migration** – Export formats, storage layout, and the patience required to move years of photos and files.
- **Networking and access** – Exposing services safely (reverse proxy, TLS, firewall) and accessing them from phones and other devices.
- **Backup design** – Why “just copy files” isn’t enough: incremental backups, retention, off-site storage, and verification so restores actually work.

## Repo Contents

- This README (overview, hardware, services, migration, backups, learnings).
- `docs/architecture.md` – Short description of how the services and storage fit together.
- No `docker-compose` or `.env` files are committed; they may contain secrets. Use the official Immich and Nextcloud Docker/Compose docs and add your own config locally.

## License

Documentation only; use and adapt as you like. The services (Immich, Nextcloud, etc.) have their own licenses.
