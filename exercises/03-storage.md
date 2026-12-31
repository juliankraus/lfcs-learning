# Exercises 3: Storage

[Summary](../summary/03-storage.md) · [Solutions](../solutions/03-storage.md)

**Warning:** these exercises overwrite `/dev/vdb` and `/dev/vdc`. First check with `lsblk` which disks are empty, and take a snapshot. All exercises run on lab1 unless stated otherwise, and some build on each other.

## 3.1 Partition and filesystem (easy)

[Read first](../summary/03-storage.md#0-basics-disks-and-partitions) · [Solution](../solutions/03-storage.md#31-partition-and-filesystem)

> [!CAUTION]
> This exercise overwrites extra disks. Check with `lsblk` that you have the right ones, and take a snapshot.

1. Create a GPT table with two partitions on `/dev/vdb`: the first with 1 GiB, the second with the rest.
2. Format the first one with ext4 and the label `DATA`.
3. Mount it persistently by UUID under `/mnt/data`, without program execution and without updating access times.

## 3.2 Creating LVM (medium)

[Read first](../summary/03-storage.md#1-lvm) · [Solution](../solutions/03-storage.md#32-creating-lvm)

> [!CAUTION]
> This exercise overwrites extra disks. Check with `lsblk` that you have the right ones, and take a snapshot.

1. Create the volume group `vglab` from `/dev/vdb2` and `/dev/vdc` with an extent size of 8 MiB.
2. Create the logical volume `lvweb` with 1 GiB and XFS, mounted persistently under `/srv/web`.
3. Create the logical volume `lvlog` with 100 extents and ext4, mounted persistently under `/srv/log`.

## 3.3 Growing and shrinking LVM (medium)

[Read first](../summary/03-storage.md#1-lvm) · [Solution](../solutions/03-storage.md#33-growing-and-shrinking-lvm)

1. Grow `lvweb` by 500 MiB during operation, including the filesystem.
2. Shrink `lvlog` to 400 MiB without losing data.
3. Why does step 2 not work with `lvweb`?

## 3.4 Snapshot (medium)

[Read first](../summary/03-storage.md#1-lvm) · [Solution](../solutions/03-storage.md#34-snapshot)

1. Create the file `important.txt` in `/srv/log`.
2. Create a snapshot `snaplog` with 200 MiB.
3. Delete the file and restore the old state from the snapshot.

## 3.5 Replacing a disk (hard)

[Read first](../summary/03-storage.md#1-lvm) · [Solution](../solutions/03-storage.md#35-replacing-a-disk)

> [!CAUTION]
> This exercise overwrites extra disks. Check with `lsblk` that you have the right ones, and take a snapshot.

`/dev/vdc` should be removed from `vglab` without unmounting the filesystems. All data must be preserved.

## 3.6 Repairing a filesystem (medium)

[Read first](../summary/03-storage.md#3-filesystems) · [Solution](../solutions/03-storage.md#36-repairing-a-filesystem)

Setup:

```bash
truncate -s 300M /root/broken.img
mkfs.ext4 -q -b 4096 /root/broken.img
dd if=/dev/zero of=/root/broken.img bs=4096 count=1 conv=notrunc
```

`mount -o loop /root/broken.img /mnt` fails. Repair the filesystem and mount it.

## 3.7 Swap (easy)

[Read first](../summary/03-storage.md#5-swap) · [Solution](../solutions/03-storage.md#37-swap)

1. Create a 512 MiB swap file `/swapfile-lab` and activate it persistently with priority 5.
2. Show the order of the swap areas.

## 3.8 NFS (lab1 and lab2, medium)

[Read first](../summary/03-storage.md#4-remote-storage) · [Solution](../solutions/03-storage.md#38-nfs)

1. lab1 shares `/srv/nfs` with the network `192.168.56.0/24` with read and write access.
2. lab2 mounts the share persistently under `/mnt/nfs`. A failure of lab1 must not prevent lab2 from booting.
3. Why can root on lab2 not create a file there at first?

## 3.9 Automounter (lab2, medium)

[Read first](../summary/03-storage.md#6-automounters) · [Solution](../solutions/03-storage.md#39-automounter)

Remove the mount from 3.8. Instead, the share should be mounted automatically when `/mnt/auto/project` is accessed and unmounted after 60 seconds of idle time.

1. Solve the exercise with `autofs`.
2. Which fstab line achieves the same for `/mnt/nfs` with systemd?

## 3.10 iSCSI (lab1 and lab2, hard)

[Read first](../summary/03-storage.md#4-remote-storage) · [Solution](../solutions/03-storage.md#310-iscsi)

1. lab1 provides a 1 GiB file `/srv/iscsi.img` as an iSCSI LUN. Only the initiator `iqn.2026-12.local.lab:lab2` has access.
2. lab2 connects, formats the LUN with ext4 and mounts it persistently under `/mnt/iscsi`.

## 3.11 Storage performance (easy)

[Read first](../summary/03-storage.md#7-storage-performance) · [Solution](../solutions/03-storage.md#311-storage-performance)

Generate write load on `/srv/web` with `dd`. While it runs, find out which device is under load, how long a write request takes on average and which process causes the load.

## 3.12 VFS and bind mount (easy)

[Read first](../summary/03-storage.md#2-virtual-filesystem-vfs) · [Solution](../solutions/03-storage.md#312-vfs-and-bind-mount)

1. Make `/srv/web` additionally and persistently available under `/home/webadmin/web`.
2. Mount a 128 MiB `tmpfs` under `/mnt/ram` for the runtime only.
3. Someone reports the error `target is busy` when unmounting `/srv/log`. How do you find the culprit?
