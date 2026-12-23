# Game Server Docker Templates (`game-server-docker-compose`)

Reproducible Docker Compose stacks for self-hosted dedicated game servers, emphasizing explicit port mappings, persistent host volumes, non-root/container isolation, and JVM memory tuning.

## Stacks Included

| Directory | Engine / Image | Ports | Persistence |
| :--- | :--- | :--- | :--- |
| `minecraft-forge/` | Forge (`itzg/minecraft-server`, Aikar flags) | `25565/tcp` | `./data` |
| `cod4x/` | Call of Duty 4X (`qmcgaw/cod4`) | `28960/udp`, `28960/tcp`, `8000/tcp` | `./main`, `./zone`, `./mods`, `./usermaps`, `./logs` |

## Prerequisites

- **Docker Engine** (24+) and **Docker Compose v2** (`docker compose version`).
- **CoD4X base assets**: Copy retail `main/` (`.iwd` files) and `zone/` files from a licensed CoD4 install into `cod4x/main` and `cod4x/zone`. Ensure ownership matches the container's non-root UID (`1000:1000` for `qmcgaw/cod4` if you hit permission errors).
- **Firewall / NAT**: Forward game ports (`25565/tcp` for Minecraft; `28960/udp` + optional `8000/tcp` FastDL for CoD4X). Behind CGNAT, expose via your tunnel or VPN overlay rather than direct port forwarding.

## Quick Start (Spin Up & Stop)

