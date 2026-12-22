# Disk and storage

[Back to Linux](README.md)

## Inspect

| Command | Use |
| --- | --- |
| `lsblk` / `lsblk -f` | Disk tree / with filesystem type and UUID |
| `df -h` / `df -i` / `df -hT` | Space / inodes / with filesystem type |
| `sudo du -xh --max-depth=1 /var` | Folder sizes; `-x` stays on one filesystem |
| `sudo blkid` | UUIDs |
| `sudo lsof +L1` | Deleted files still held open |
| `iostat -x 1` | Per-disk utilisation and wait time |
| `sudo iotop` | Which process is using the disk |

`df` above `du` usually means deleted-but-open files, files hidden under a mount point, or ext4's 5% root reserve.

## Add and mount a new disk

```bash
lsblk                                   # find the new device
sudo file -s /dev/nvme1n1               # must say "data" (= empty)
sudo mkfs.xfs /dev/nvme1n1              # DESTRUCTIVE: erases the device
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
df -h /data
```

Make it permanent by UUID, then test before any reboot:

```bash
sudo blkid /dev/nvme1n1
# add to /etc/fstab:
# UUID=xxxx-xxxx  /data  xfs  defaults,nofail  0  2
sudo umount /data
sudo mount -a
findmnt /data
sudo findmnt --verify
```

`nofail` lets the server boot even if this disk is missing.

## Grow a live root disk

Grow three layers in order: volume, partition, filesystem. Take a snapshot first, then resize the volume in the cloud console.

```bash
lsblk                                   # disk is bigger, partition is not
sudo growpart /dev/nvme0n1 1            # note the space before the 1
sudo resize2fs /dev/nvme0n1p1           # ext4: takes the device
sudo xfs_growfs /                       # XFS: takes the mount point
df -h /
```

Run only the resize command that matches your filesystem (`df -hT`). ext4 can grow online and shrink offline. Plan XFS as grow-only.

## LVM

| Command | Use |
| --- | --- |
| `sudo pvs` / `sudo vgs` / `sudo lvs` | Physical volumes / groups / logical volumes |
| `sudo lvextend -r -L +30G /dev/VG/LV` | Extend; `-r` grows the filesystem too |
| `sudo pvcreate /dev/nvme2n1` | Prepare a new, empty disk |
| `sudo vgextend VG /dev/nvme2n1` | Add it to the pool |

## Runbook: disk full

```bash
df -h; df -i
sudo du -xh --max-depth=1 / | sort -rh | head      # repeat one level deeper
ls -lhS /var/log/myapp | head
sudo truncate -s 0 /var/log/myapp/app.log          # DESTRUCTIVE: empties the log
```

Use `truncate`, not `rm`, on a log the app still writes to. After `rm`, the space is not freed until the app closes the file.

Already deleted, but the space is not freed:

```bash
sudo lsof +L1                                      # note the PID and FD number
sudo truncate -s 0 /proc/PID/fd/FD                 # or restart the process
```

Prevent it: [logrotate](services.md#logrotate), an alert at 80%, and debug logging off.
