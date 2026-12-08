# Docker and game-network overlap

## What I noticed

While updating the network diagram, I found that Docker's music network used a /16 that contained the game network's /24.

The game subnet came from earlier setup notes. I reviewed that layout, then checked how worker-bee would route traffic to the game gateway.

## What I checked

| Check | Result |
|---|---|
| Selected `docker network inspect` fields | Confirmed the music network's subnet and gateway |
| `ip -4 route` | Showed the connected Docker route covering the game subnet |
| `ip -4 route get` for the game gateway | Selected the Docker music bridge and its source address |

## What it showed

For the tested destination, worker-bee selected its Docker bridge rather than the home-LAN router path.

This was a routing finding during documentation work. I haven't established that it caused the older WoW connectivity problem or a current application outage.

## Outcome

I recorded the overlap and route selection. Later, I retired Navidrome, DroppedNeedle, and slskd because I wasn't using the music stack anymore.

The containers were removed and the music Compose file was disabled. I then checked whether that also removed the overlapping network route.

## Follow-up after retiring the music stack

At **2026-12-08 04:48:40 UTC**, I listed the remaining Docker networks and repeated the route lookup on worker-bee.

| Check | Observed result |
|---|---|
| `docker network ls` | `music_default` was still present as a bridge network |
| Route lookup for the game gateway | Still selected the same Docker bridge and Docker source address as before |

Removing the music containers hadn't removed the network or changed the selected route. The overlap was still present at this check.

The next read-only inspection reported `attached=0` for `music_default`, confirming no container endpoints were attached at that check.

## Cleanup and verification

After confirming the network had no attached containers, I removed the unused `music_default` network.

At **2026-12-08 04:50:49 UTC**, I repeated the route lookup for the same game-gateway destination.

| Before cleanup | After cleanup |
|---|---|
| Docker music bridge, using its Docker source address | `ens18`, using worker-bee's home-LAN source address and the home router as gateway |

The connected Docker route was no longer selected for that destination. Removing the unused network cleared the overlapping Docker path observed in this investigation.

The lookup now uses the default home-router path. It doesn't establish that the home router forwards the game subnet to OPNsense, or that the destination is reachable. No application connection test was recorded in this follow-up.

## What I learned

Removing the application containers didn't remove their Docker network. Checking network attachments before cleanup and repeating the same route lookup afterward gave me a concrete before-and-after result.

The Docker route conflict is cleared for the tested destination. Verifying the intended path through OPNsense and the relevant application connection remains separate work.
