# Apps and services

The applications in my lab, grouped by what they do. Most run in Docker on worker-bee; Nginx Proxy Manager runs in its own LXC.

[Home](../README.md) · [Network overview](../docs/network.md) · [AD lab](../docs/active-directory.md)

## Contents

- [Media](#media)
- [Downloads](#downloads)
- [Dashboards and monitoring](#dashboards-and-monitoring)
- [Proxy and networking](#proxy-and-networking)
- [Game applications](#game-applications)

## Media

### Jellyfin

![Jellyfin media library](images/jellyfin.webp)

Jellyfin is a free, open-source media server, and it's what I use for my movies and TV shows. It brings the library into one interface with artwork, watch progress, and a continue-watching section. I also have Seerr requests accessible through Jellyfin, so I can browse the library and get to requests from the same place.

It runs in Docker on worker-bee, with Nginx Proxy Manager handling HTTPS. The setup and storage details are linked below.

**Resources:** [GitHub](https://github.com/jellyfin/jellyfin) · [Website](https://jellyfin.org/) · [My Compose example](../examples/jellyfin/README.md) · [Media storage](../docs/media-storage.md)

### Seerr

The media request and discovery service alongside the library tools. Requests are accessible through Jellyfin.

[Project](https://github.com/seerr-team/seerr)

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

## Downloads

| App | Role in the setup |
|---|---|
| qBittorrent | Download client sharing Gluetun's network namespace |
| Gluetun | VPN container providing that shared network namespace |

The existing download-stack timer restarts Gluetun, waits for a healthy status, then restarts qBittorrent every four hours. It remains a workaround that I want to investigate further.

## Dashboards and monitoring

### Homepage

![Homepage dashboard showing infrastructure, monitoring, media, and downloads](images/homepage.webp)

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

![Playmat sign-in page with its server address hidden](images/playmat.webp)

The Magic: The Gathering application I set up for use with friends. It runs behind OPNsense, with Nginx Proxy Manager handling its HTTPS hostname.

[OPNsense configuration and Playmat access](../docs/opnsense.md)

The lab also has game-management and WoW guests, shown in the network diagram.

---

This list is based on the December 2026 inventory and later changes.

I retired Navidrome, DroppedNeedle, and slskd because I wasn't using the music stack anymore. Detailed setup notes can be added as I work on the remaining services.

The grouped app-directory layout was inspired by [TechHut's Apps page](https://github.com/TechHutTV/homelab/tree/main/apps).
