# Network overview

The lab uses three Proxmox bridges: one connected to the home LAN, one for AD practice, and one for game guests.

```mermaid
flowchart TD
    Home["Home router"] --- LAN["vmbr0: home LAN"]
    LAN --- Worker["worker-bee: Docker services"]
    LAN --- Proxy["nginx-bee: Nginx Proxy Manager"]
    LAN --- Firewall["OPNsense VM"]
    LAN --- LabRouter["AD lab router VM"]
    Firewall --- Game["vmbr2: game network"]
    Game --- Games["Game-management and WoW guests"]
    LabRouter --- Lab["vmbr1: AD lab network"]
    Lab --- Windows["Domain controller, client, and file server"]
```

The diagram shows configured guest connections through the bridges.

## How it is arranged

Most applications run together on worker-bee. Nginx Proxy Manager has its own LXC and forwards the Jellyfin and Playmat hostnames to their configured internal destinations.

The OPNsense VM connects to the home LAN and game bridge. The AD lab router connects to the home LAN and AD bridge. Neither internal bridge has a physical network port attached.

| Bridge | Physical connection | Guest connections |
|---|---|---|
| vmbr0 | Host network port to home LAN | worker-bee, gaming-bee, proxy and Tailscale LXCs, game firewall, AD router |
| vmbr1 | None | AD router, domain controller, client, file server |
| vmbr2 | None | OPNsense, game-management VM, WoW VM |

The [Active Directory lab page](active-directory.md) covers the domain setup, Group Policy work, and file-share permission tests. The [OPNsense page](opnsense.md) explains the game-router layout and Playmat's reverse-proxy and port-forward path.

## What I checked

In December 2026, I checked the Proxmox guest adapters and bridge definitions, worker-bee's addresses and routes, and its Docker network settings. The game gateway and subnet are from earlier troubleshooting notes that I reviewed again during the update.

The AD lab and WoW guests were powered off during that inventory. Firewall isolation and external access haven't been retested as part of this update.
