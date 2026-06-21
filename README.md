# Home Lab 🏗️

This is the write-up for my self-hosted home lab — the small fleet of Linux machines and Raspberry Pis where I run my own production web apps, game servers, and media services. It's where I taught myself server administration, networking, and DevOps by keeping real services online, not by following a tutorial.

> **Security note:** This document intentionally omits internal IP addresses, VPN addresses, tunnel identifiers, port mappings, account emails, disk identifiers, and any other operational secrets. It describes the architecture and the engineering — not the attack surface.

---

## The Fleet

### 🖥️ Sketchy ("Frankenstein") — Central Server
A salvaged **HP Z230 SFF** desktop turned into the backbone of the whole operation — hence the nickname.

- **CPU:** Intel i5-4590 (4 cores / 4 threads, Haswell, x86-64)
- **RAM:** 16GB DDR3-1600
- **Storage:** 1TB SSD
- **GPU:** NVIDIA GTX 750 (used for media transcoding)
- **OS:** Ubuntu Server 26.04 LTS — headless, SSH only

**Runs (PM2-managed):** WorkRecord (frontend + backend), AcornGames portal (frontend + API), PostgreSQL, Jellyfin media server, and the Cloudflare tunnels that expose the public apps.

### 🎮 EliteGaming — Dedicated Game / Media Server
A refurbished **HP EliteDesk 800 G4 SFF**, added in 2026 to take the game-server and media load off the central box.

- **CPU:** Intel i7-8700 (6 cores / 12 threads, Coffee Lake, up to 4.6GHz)
- **RAM:** 16GB DDR4-2666 (upgrade to 32GB planned)
- **Storage:** NVMe SSD (OS/apps) + HDD (media library)
- **iGPU:** Intel UHD 630 (Quick Sync hardware transcoding)
- **OS:** Ubuntu Server 26.04 LTS

**Runs:** dedicated game servers; media transcoding via Quick Sync. The design splits responsibilities — game servers live here, while the management portal and monitoring stay on the central server.

### 🪞 Mirror Pi — Raspberry Pi Smart Mirror
A Raspberry Pi (64-bit Raspberry Pi OS) running **MagicMirror²** behind two-way glass. An ongoing hardware + software build; planned additions include voice control, music display, and facial-recognition profiles.

### 🖨️ Ender Pi — Raspberry Pi 4 Print Server
A Raspberry Pi 4 running **OctoPrint** for a Creality Ender 3 Pro, with a BLTouch auto-bed-leveling sensor and a USB webcam for remote monitoring and timelapse.

---

## How it fits together

| Concern | Approach |
|---------|----------|
| Operating system | Ubuntu Server (x86-64 hosts) / Raspberry Pi OS (Pis) |
| Process management | PM2 — keeps apps and APIs alive, handles restarts |
| Private connectivity | Tailscale mesh VPN linking every machine securely |
| Public access | Cloudflare Tunnels — HTTPS to home-hosted services without exposing the home IP |
| TLS | Let's Encrypt certificates |
| Builds & deploys | Vite production builds with scripted deploys pulling from Git |
| Database | PostgreSQL |
| Media | Jellyfin with GPU/Quick Sync transcoding |

The two servers are intentionally specialized: the central box handles the web apps, database, and tunnels; the newer box handles the resource-hungry game and media workloads. Splitting them keeps a heavy game server from starving the apps people actually depend on.

---

## Engineering lessons that stuck

- **Read the logs, isolate variables, test one thing at a time.** The hardest problems here had no clean error message — connections dropping at a fixed interval, duplicate packets from a double-NAT setup, a stale tunnel daemon silently intercepting traffic. The fix always came from methodical elimination, not guessing.
- **Networking is its own discipline.** DNS, reverse proxying, NAT behavior, port forwarding, VPN meshes, and certificate validation are all things I understand now because a service broke and I had to fix it.
- **Specialize the hardware.** Moving the game server to its own box was a capacity decision, not a cosmetic one — shared resources were the bottleneck.
- **Keep it reproducible.** Scripted deploys and a written reference beat remembering what you did at 2 a.m.

> A separate Windows 11 recovery + secure-boot rebuild is documented in my [windows-boot-repair notes](https://github.com/KD-Acorn/windows-boot-repair-trouble-shooting-notes).

---

## Roadmap

**✅ Shipped**
- [x] Built the central Linux server (Sketchy / Frankenstein)
- [x] Deployed WorkRecord to production (live, public)
- [x] Built and deployed the AcornGames game-server portal (live)
- [x] Stood up a Jellyfin media server with hardware transcoding
- [x] Self-hosted a personal budget dashboard
- [x] Acquired and provisioned a dedicated game/media server (EliteGaming)
- [x] Linked the whole fleet over a Tailscale mesh VPN
- [x] Migrated the game server onto dedicated hardware

**🔜 Planned**
- [ ] Upgrade EliteGaming RAM (16GB → 32GB)
- [ ] Off-site database backups (Backblaze B2 / Cloudflare R2) — current disaster-recovery gap
- [ ] Migrate Jellyfin onto the dedicated server
- [ ] Add game servers: Palworld, Valheim, Minecraft, 7 Days to Die, Project Zomboid
- [ ] Centralized health/resource monitoring across the fleet
- [ ] Formalize CI/CD for the deploy pipeline
- [ ] Finish the smart-mirror feature build-out (voice, music, profiles)

---

Maintained by [Kennedy Durham](https://github.com/KD-Acorn). See also: [AcornGames](https://github.com/KD-Acorn/AcornGames).
