# Architecture (High-Level)

How the Pi home server is laid out: one small system disk, one large data disk, and everything else in Docker. This doc is a reference for the layout and service roles; the root README has the story and day-to-day usage.

## Storage Layout

- **Root (SD card)**  
  - OS (Debian), Docker, and system files.  
  - Boot partition and root filesystem live here.

- **Bulk storage (external HDD)**  
  - One large partition used for user data.  
  - Mounted and (optionally) exposed to the host under a single mount point used by Docker.  
  - Holds Immich’s photo/video library and Nextcloud’s data directories.

So: “system on SD, data on big disk.” Backups target both config/DBs (from the system) and the bulk storage.

## Services (Containers)

Everything runs in Docker. From the running stack:

| Role | Image / stack | Purpose |
|------|----------------|--------|
| Immich server | `immich-server` | Web and API for the photo library |
| Immich ML | `immich-machine-learning` | Face detection, embeddings, search |
| Immich DB | PostgreSQL (with vector extension) | App + metadata and vector search |
| Immich cache | Valkey (Redis-compatible) | Sessions and cache |
| Immich partner sharing | Custom / partner-sharing | Optional sharing feature |
| Nextcloud | `nextcloud:latest` | File sync and sharing app |
| Nextcloud DB | MariaDB 10 | Nextcloud database |
| Pairdrop | `pairdrop` | Local file transfer between devices |
| Beszel hub | `henrygd/beszel` | Web UI and time-series store for metrics |
| Beszel agent | `henrygd/beszel-agent` | Runs on the Pi, reads Docker stats and disks (root and `/mnt/disk1`) |

So in practice: **Immich** = server + ML + Postgres + Valkey (and optionally partner-sharing). **Nextcloud** = app + MariaDB. **Pairdrop** = standalone. **Beszel** = hub + agent for monitoring the Pi and its containers.

