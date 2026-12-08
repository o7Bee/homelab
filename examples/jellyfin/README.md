# Jellyfin

![My Jellyfin library](../../apps/images/jellyfin.webp)

Jellyfin is what I use for my movies and TV shows. It's a free, open-source media server that gives the library a browsing interface with artwork, watch progress, and a continue-watching section. I also have Seerr requests accessible through Jellyfin.

## My setup

I run Jellyfin in Docker on worker-bee, my main Ubuntu services VM. The media comes from the mergerfs pool at `/srv/media`, which combines the internal media disk and the WD USB disk.

Nginx Proxy Manager runs in a separate LXC and handles the HTTPS hostname for Jellyfin. Jellyfin itself listens on HTTP port 8096.

## Compose file

Here is the [Compose file](compose.yaml):

```yaml
networks:
  homelab:
    external: true

services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    restart: unless-stopped
    ports:
      - "8096:8096"
    volumes:
      - /srv/docker/jellyfin:/config
      - /srv/media:/media:ro
    networks:
      - homelab
```

The volume mappings are:

| Host path | Container path | Access |
|---|---|---|
| `/srv/docker/jellyfin` | `/config` | Read/write |
| `/srv/media` | `/media` | Read-only |

Keeping configuration outside the container preserves it when the container is replaced. The read-only media mount lets Jellyfin read the library without writing to it through that mount.

The service joins an existing Docker network called `homelab` and uses `restart: unless-stopped`. The example publishes port 8096 on all host interfaces; the router, firewall, and NPM settings are separate.

If you're adapting the file, make sure the external network exists, the media is mounted, and the paths and permissions match your machine. The file uses the `latest` image tag from my recorded setup.

You can check the configuration from the repository root without starting the service:

```bash
docker compose -f examples/jellyfin/compose.yaml config --quiet
```

**Resources:** [Jellyfin website](https://jellyfin.org/) · [GitHub](https://github.com/jellyfin/jellyfin) · [Compose file](compose.yaml) · [Media storage project](../../docs/media-storage.md)

[Back to Apps](../../apps/README.md#jellyfin)
