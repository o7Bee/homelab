# Beehive Homelab

My homelab runs on a Dell Precision 5820 with Proxmox. I use it to host services and game servers, practice Linux administration, and learn more about networking and storage.

**[Apps and services](apps/README.md)** · [Network overview](docs/network.md) · [Active Directory lab](docs/active-directory.md)

## What I run

| Area | Setup |
|---|---|
| Virtualization | Proxmox VE with Linux and Windows VMs and LXCs |
| Main services | Docker Compose on an Ubuntu VM called worker-bee |
| Applications | Jellyfin, media tools, and other self-hosted services |
| Reverse proxy | Nginx Proxy Manager in a separate LXC |
| Networking | OPNsense for the game network, plus a separate AD lab network |
| Storage | LVM for the services VM; two ext4 media disks combined with mergerfs |
| Monitoring | Uptime Kuma, Netdata, and WUD |

## Hardware

| Part | Setup |
|---|---|
| Host | Dell Precision 5820 Tower X-Series |
| CPU | Intel Core i7-9800X |
| Memory | 48 GiB DDR4 |
| Internal storage | 1 TB SSD and 1 TB HDD |
| Additional media storage | 2 TB WD Easystore USB disk |

The host details come from my existing hardware notes; the media-disk attachments were checked again in December.

## Work I've done

- Set up and maintained services with Docker Compose.
- Added a separate reverse-proxy guest for Jellyfin and Playmat.
- Expanded media storage with a USB disk and mergerfs.
- Built virtual networks for game services and Active Directory practice.
- Used Linux and Proxmox tools to trace storage and routing issues.

## Projects and examples

- [Active Directory lab](docs/active-directory.md)
- [Media storage expansion with mergerfs](docs/media-storage.md)
- [Jellyfin Compose example](examples/jellyfin/README.md)

## Troubleshooting

- [AD support: Windows client would not join the domain](docs/ad-domain-join.md)
- [Checking storage at the host, VM, and media-pool layers](docs/storage-check.md)
- [Finding an overlap between Docker and the game network](docs/routing-check.md)

## Next steps

I want to verify backup coverage, complete a restore test, and test the intended game-network connection after clearing the unused Docker route.

*Updated December 2026.*
