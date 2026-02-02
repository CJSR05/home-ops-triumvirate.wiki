# Standard Operating Procedure: Media Storage Recovery
**Scope:** Node 3 (The Beast) - 4TB Seagate Expansion Drive
**Criticality:** High (Contains all media assets)

## ⚠️ Warning
**DO NOT** use the Proxmox GUI to "Initialize" or "Wipe" `/dev/sdb`. This drive contains existing data (exFAT/NTFS) and must be mounted manually to preserve the library.

## 1. Identification
If the drive is disconnected, verify the UUID of the physical disk:
```bash
lsblk -f
# Look for the 4TB partition (usually sdb1 or sdb2)
# Expected UUID: 84B4-E612
```

## 2. Mounting Procedure (CLI)
If the mount is lost, restore it via the command line on Node 3 (192.168.1.210):

### A. Create the Mount Point (If missing)
```bash
mkdir -p /mnt/media-storage
```

### B. Mount the Drive
We use specific flags to ensure Docker containers (Plex/Sonarr) can read/write to it.
```bash
# Manual Mount Command
mount -t exfat /dev/sdb2 /mnt/media-storage -o uid=1000,gid=1000,umask=000
```

### C. Verify Persistence (`/etc/fstab`)
Ensure this line exists in `/etc/fstab` so it survives a reboot:
```text
UUID=84B4-E612 /mnt/media-storage exfat defaults,uid=1000,gid=1000,umask=000 0 0
```

## 3. Verification
Run this command to confirm Docker can see the files:
```bash
ls -la /mnt/media-storage
# You should see: "PLEX MEDIA SERVER", "downloads", etc.
```