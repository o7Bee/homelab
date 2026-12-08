# OPNsense and the game network

I run OPNsense as a virtual router and firewall for the game network. Playmat runs on game-management-bee behind it, while Nginx Proxy Manager handles the HTTPS hostname from a separate guest on the home LAN.

[Back to Playmat](../apps/README.md#playmat) · [Network overview](network.md)

## WAN and LAN

| Side | Proxmox adapter | Bridge | Connection |
|---|---|---|---|
| WAN | `net0` | `vmbr0` | Home LAN and upstream home router |
| LAN | `net1` | `vmbr2` | Game-management and WoW guests |

Here, OPNsense's WAN is an address on my home LAN, not the public Internet address. The game bridge has no physical network port attached.

This puts a router between the game guests and the home LAN. The firewall rules still determine which traffic can cross that boundary.

## How Playmat is reached

The recorded setup uses NPM for HTTPS and an OPNsense destination-NAT rule for the next hop into the game network.

| Step | What happens |
|---|---|
| Browser to NPM | The Playmat hostname reaches NPM, which handles HTTPS |
| NPM to OPNsense | NPM forwards HTTP requests to OPNsense's WAN-side address on TCP 8088 |
| OPNsense to Playmat | The port forward redirects that traffic to game-management-bee on TCP 8088 |

Playmat's HTTP service is the backend for this path. Its separate HTTPS port isn't the target of the recorded NPM mapping.

## Port-forward summary

These are the non-sensitive details from my earlier setup notes:

| Setting | Recorded value |
|---|---|
| Receiving interface | OPNsense WAN, on the home LAN |
| Protocol | TCP |
| Destination | OPNsense WAN address |
| Destination port | 8088 |
| Redirect target | Playmat on game-management-bee |
| Redirect port | 8088 |

The port forward translates the destination. Firewall policy controls whether traffic is permitted; the full current rule, including source restrictions and rule association, hasn't been captured for this page.

## What I tested

During the November setup, a request from the NPM side through the forward returned `200 OK`. I also opened Playmat from my phone with Wi-Fi and Tailscale turned off, confirming the external path at that time.

The December Proxmox inventory confirmed the router's bridge attachments, and the NPM screenshot still showed the matching proxy destination. I haven't repeated the external test or exported the current firewall configuration for this update.

## What I learned

This setup involves two different kinds of forwarding: NPM forwards web requests for a hostname, while OPNsense forwards the connection into another subnet. Keeping those steps separate makes it easier to identify which part to check when access fails.

**Resources:** [OPNsense](https://opnsense.org/) · [NAT documentation](https://docs.opnsense.org/manual/nat.html)
