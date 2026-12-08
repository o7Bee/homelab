# Checking storage across the host and VM

## What I noticed

The media pool inside worker-bee showed plenty of free space, but the Proxmox filesystem holding its internal media disk image reported no space available to ordinary users.

## The layout

Worker-bee has a media disk image stored on the host's internal HDD and a passed-through WD USB disk. Inside the VM, both media filesystems are ext4 and are combined at `/srv/media` with mergerfs.

The VM's root filesystem is separate: one LVM logical volume spans three virtual disks. The [media storage project](media-storage.md) describes the completed expansion and pool layout.

## What I checked

| Tool | What I used it to check |
|---|---|
| `qm config` and `pvesm list` | Guest disk attachments and backing storage |
| `findmnt` and `lsblk` | Mounts, filesystems, and guest block devices |
| `df -hT` and `df -i` | Capacity and inode usage |
| `tune2fs -l` | The host ext4 filesystem's free and reserved block counts |
| `lvs` | The VM's root logical volume and its underlying devices |

## What I found

The host filesystem still had free blocks, but fewer than its reserved-block count. That explained why it reported zero space available to ordinary users. Inodes weren't the limiting factor.

The mergerfs pool combined capacity from both media disks. Its free-space figure didn't mean the host filesystem backing the internal disk image had the same space available.

I also confirmed that the media image and USB disk had `backup=0` in Proxmox. Separate backup coverage still needs checking.

## Outcome

I documented the mounts, disk mappings, and capacity at each layer. I didn't change reserved-block settings or move data during this check.

The main lesson was to check the physical backing filesystem as well as the filesystem inside a VM and any pooled mount above it.
