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

I recorded the overlap and route selection. I haven't changed the address plan or tested a fix.

Before changing either network, I need to confirm the current game-router configuration and decide how traffic from worker-bee should reach it. The follow-up would include checking the route again and testing the relevant application connection.
