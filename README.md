# Beehive Homelab

My homelab runs on a Dell Precision 5820 with Proxmox. I use it to host services and game servers, practice Linux administration, and learn more about networking and storage.

**[Apps and services](https://github.com/o7Bee/homelab/blob/portfolio/apps-page/apps/README.md)** · [Network overview](docs/network.md)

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

[Apps and services](apps/README.md) · [Network diagram and guest layout](docs/network.md)

## Work I've done

- Set up and maintained services with Docker Compose.
- Added a separate reverse-proxy guest for Jellyfin and Playmat.
- Expanded media storage with a USB disk and mergerfs.
- Built virtual networks for game services and Active Directory practice.
- Used Linux and Proxmox tools to trace storage and routing issues.

## A couple of investigations

- [Checking storage at the host, VM, and media-pool layers](docs/storage-check.md)
- [Finding an overlap between Docker and the game network](docs/routing-check.md)

## Next steps

I want to verify backup coverage, complete a restore test, and recheck routing after removing the unused music stack.

*Updated December 2026.*
