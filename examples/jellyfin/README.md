# Jellyfin Compose example

A small configuration example from my media setup. Jellyfin runs on worker-bee, reads from the media pool, and has a proxy-host entry in the separate Nginx Proxy Manager guest.

[Compose file](compose.yaml) · [Apps page](../../apps/README.md#jellyfin) · [Media storage project](../../docs/media-storage.md)

## What the file does

| Setting | Purpose |
|---|---|
| `/srv/docker/jellyfin:/config` | Keeps Jellyfin configuration outside the container |
| `/srv/media:/media:ro` | Gives Jellyfin read-only access to the media pool |
| `8096:8096` | Publishes Jellyfin's HTTP port on the Docker host |
| External `homelab` network | Connects Jellyfin to the existing Docker bridge network |
| `restart: unless-stopped` | Sets the container restart policy |

This follows the committed configuration I reviewed for the lab. The container inventory confirms the image reference, published port, and network name; the full running configuration wasn't exported.

## Before using it elsewhere

The `homelab` network must already exist, the media pool must be mounted, and the configuration directory needs suitable permissions. Adjust the paths for the destination machine.

The port mapping binds on all host interfaces. Router and firewall access rules are outside this file, as is NPM's HTTPS configuration. It uses the same `latest` image tag as the recorded setup rather than a pinned build.

To check the Compose configuration without starting anything, run from the repository root:

```bash
docker compose -f examples/jellyfin/compose.yaml config --quiet
```

This is one service example, not a complete lab deployment.
