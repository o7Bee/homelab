# Expanding media storage with mergerfs

I added a 2 TB WD Easystore USB disk to the media setup and combined it with the existing internal media filesystem. Applications access the combined pool at `/srv/media`.

[Home](../README.md) · [Jellyfin example](../examples/jellyfin/README.md)

## Storage layout

| Part | How it reaches worker-bee | Mount inside the VM |
|---|---|---|
| Internal media storage | 950 GiB QCOW2 disk image on the host HDD | `/mnt/media-internal` |
| WD USB disk | Physical disk passed through to the VM | `/mnt/media-wd` |
| Combined media pool | mergerfs over both ext4 filesystems | `/srv/media` |

The services VM's root filesystem stays separate on SSD-backed LVM.

## How it is configured

Both ext4 filesystems have their own mounts. The mergerfs entry combines those paths under `/srv/media`, with dependencies on both branch mounts.

The recorded pool configuration uses:

- `category.create=mfs`
- `minfreespace=50G`
- `cache.files=off`

Jellyfin's Compose file mounts `/srv/media` read-only at `/media`. Other media applications also use the shared pool path.

## What I checked

I used `qm config` to inspect the guest attachments, `lsblk` and `findmnt` to check the mounts, and `df -hT` to compare branch and pool capacity. I also reviewed the relevant fstab entries.

The December check showed a mounted mergerfs pool of about 2.8 TiB, with both ext4 branch filesystems mounted. Jellyfin was running and its library was accessible in the supplied screenshot.

## Result and remaining work

The USB disk adds capacity while the applications use the combined media path. The pool doesn't provide a mirrored copy or replace a backup.

A later check showed a capacity constraint on the host filesystem backing the internal disk image, even though the combined pool had free space. I recorded that separately in the [storage investigation](storage-check.md).

Backup coverage and a restore test are still on my list.
