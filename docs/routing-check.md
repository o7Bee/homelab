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

Removing the music containers hadn't removed the network or changed the selected route. The overlap remains unresolved.

The next read-only inspection reported `attached=0` for `music_default`, confirming no container endpoints were attached at that check.

I haven't removed the network or performed an application connection test during this follow-up. An empty attachment list supports considering cleanup of the retired stack's network, but doesn't establish that the game connection works. After a separately approved cleanup, I would repeat the route lookup and test the intended connection.
