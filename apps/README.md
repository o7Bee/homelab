# Apps and services

The applications in my lab, grouped by what they do. Most run in Docker on worker-bee; Nginx Proxy Manager runs in its own LXC.

[Home](../README.md) · [Network overview](../docs/network.md)

## Contents

- [Media](#media)
- [Music](#music)
- [Downloads](#downloads)
- [Dashboards and monitoring](#dashboards-and-monitoring)
- [Proxy and networking](#proxy-and-networking)
- [Game applications](#game-applications)

## Media

### Jellyfin

I run Jellyfin for my media library. It reads from the mergerfs media pool on worker-bee, and its hostname is configured through Nginx Proxy Manager.

[Project](https://github.com/jellyfin/jellyfin)

### Seerr

The media request and discovery service alongside the library tools.

[Project](https://github.com/seerr-team/seerr)

### Kavita and Kapowarr

Kavita provides a reading interface for books and comics. Kapowarr handles comic-library management. Both run on worker-bee.

### Supporting tools

| App | Role |
|---|---|
| Sonarr | TV-series library management |
| Radarr | Movie-library management |
| Bazarr | Subtitle management alongside Sonarr and Radarr |
| Prowlarr | Central indexer management |
| FlareSolverr | Browser-based helper for supported indexer requests |
| Unpackerr | Extracting downloads for the media tools |
| Tdarr | Media processing and transcoding |

## Music

### Navidrome

My self-hosted music server, running on worker-bee as part of the music stack.

[Project](https://github.com/navidrome/navidrome)

### DroppedNeedle

Music requests and discovery. It runs alongside Navidrome, with slskd also present in the lab.

[Project](https://github.com/DroppedNeedle/DroppedNeedle)

## Downloads

| App | Role in the setup |
|---|---|
| qBittorrent | Download client sharing Gluetun's network namespace |
| slskd | Soulseek client, also sharing Gluetun's network namespace |
| Gluetun | VPN container providing that shared network namespace |

The existing download-stack timer restarts Gluetun, waits for a healthy status, then restarts qBittorrent every four hours. It remains a workaround that I want to investigate further.

## Dashboards and monitoring

### Homepage

The dashboard for links to the lab's services.

[Project](https://github.com/gethomepage/homepage)

### Monitoring and management tools

| App | Role |
|---|---|
| Uptime Kuma | Service availability monitoring |
| Netdata | Host and system metrics |
| WUD | Tracking container image updates |
| Portainer | Docker management through a web interface |
| Dozzle | Viewing container logs |

These run on worker-bee along with the applications they help manage.

## Proxy and networking

### Nginx Proxy Manager

I run NPM in a separate LXC. The configured proxy hosts forward Jellyfin and Playmat to their internal destinations and use Let's Encrypt certificates.

[Project](https://github.com/NginxProxyManager/nginx-proxy-manager)

### Lab platforms

| Tool | Role |
|---|---|
| Proxmox VE | Hosting the VMs, LXCs, and virtual bridges |
| Docker Compose | Defining and managing application stacks |
| OPNsense | Router/firewall VM attached to the home LAN and game network |

The [network page](../docs/network.md) shows where those guests connect.

## Game applications

### Playmat

The Magic: The Gathering application I set up for use with friends. It has a configured NPM proxy host. Its deployment details will get a separate note later.

The lab also has game-management and WoW guests, shown in the network diagram.

---

This list is based on the December 2026 inventory. Detailed setup notes can be added as I work on each area.

The grouped app-directory layout was inspired by [TechHut's Apps page](https://github.com/TechHutTV/homelab/tree/main/apps).
