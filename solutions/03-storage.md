# Solutions 3: Storage

[Exercises](../exercises/03-storage.md) · [Summary](../summary/03-storage.md)

## 3.1 Partition and filesystem

[Back to the exercise](../exercises/03-storage.md#31-partition-and-filesystem-easy)

```bash
lsblk
parted -s /dev/vdb mklabel gpt mkpart data 1MiB 1025MiB mkpart lvm 1025MiB 100%
partprobe /dev/vdb
mkfs.ext4 -L DATA /dev/vdb1
mkdir -p /mnt/data
echo "UUID=$(blkid -s UUID -o value /dev/vdb1) /mnt/data ext4 defaults,noexec,noatime 0 2" >> /etc/fstab
findmnt --verify
systemctl daemon-reload
mount -a
```

**Check:** `findmnt /mnt/data` shows `noexec` and `noatime`.

## 3.2 Creating LVM

[Back to the exercise](../exercises/03-storage.md#32-creating-lvm-medium)

```bash
pvcreate /dev/vdb2 /dev/vdc
vgcreate -s 8M vglab /dev/vdb2 /dev/vdc
lvcreate -n lvweb -L 1G vglab
lvcreate -n lvlog -l 100 vglab
mkfs.xfs /dev/vglab/lvweb
mkfs.ext4 /dev/vglab/lvlog
mkdir -p /srv/web /srv/log
cat >> /etc/fstab <<'FSTAB'
/dev/vglab/lvweb /srv/web xfs  defaults 0 0
/dev/vglab/lvlog /srv/log ext4 defaults 0 2
FSTAB
systemctl daemon-reload
mount -a
```

**Check:** `vgs -o +vg_extent_size` shows `8.00m`. `lvs` shows 800 MiB for `lvlog` (100 × 8 MiB).

## 3.3 Growing and shrinking LVM

[Back to the exercise](../exercises/03-storage.md#33-growing-and-shrinking-lvm-medium)

```bash
lvextend -r -L +500M /dev/vglab/lvweb

umount /srv/log
lvreduce -r -L 400M /dev/vglab/lvlog
mount /srv/log
```

500 MiB is not a multiple of 8 MiB, so LVM rounds up to 504 MiB.

XFS cannot be shrunk. The only way is to back up the data, create a new smaller filesystem and restore the data.

**Check:** `df -h /srv/web /srv/log`.

## 3.4 Snapshot

[Back to the exercise](../exercises/03-storage.md#34-snapshot-medium)

```bash
echo test > /srv/log/important.txt; sync
lvcreate -s -n snaplog -L 200M /dev/vglab/lvlog
rm /srv/log/important.txt

umount /srv/log
lvconvert --merge /dev/vglab/snaplog
mount /srv/log
cat /srv/log/important.txt
```

The snapshot disappears automatically after the merge. If you only need a single file back, mount the snapshot read-only and copy the file.

## 3.5 Replacing a disk

[Back to the exercise](../exercises/03-storage.md#35-replacing-a-disk-hard)

```bash
pvs -o +pv_used                  # is there enough free space on /dev/vdb2?
pvmove /dev/vdc
vgreduce vglab /dev/vdc
pvremove /dev/vdc
```

Without a target, `pvmove` distributes the data across the remaining PVs. If there is not enough space, add a new disk with `vgextend` first.

**Check:** `pvs` no longer shows `/dev/vdc`, and `/srv/web` and `/srv/log` stay mounted throughout.

## 3.6 Repairing a filesystem

[Back to the exercise](../exercises/03-storage.md#36-repairing-a-filesystem-medium)

The primary superblock has been overwritten. With 4 KiB blocks, the first copy is in block 32768:

```bash
mke2fs -n -b 4096 /root/broken.img     # display only, do not forget -n
e2fsck -y -b 32768 -B 4096 /root/broken.img
mount -o loop /root/broken.img /mnt
```

**Check:** after unmounting, `e2fsck -f /root/broken.img` runs through without errors.

## 3.7 Swap

[Back to the exercise](../exercises/03-storage.md#37-swap-easy)

```bash
dd if=/dev/zero of=/swapfile-lab bs=1M count=512
chmod 600 /swapfile-lab
mkswap /swapfile-lab
echo '/swapfile-lab none swap sw,pri=5 0 0' >> /etc/fstab
swapon -a
swapon --show
```

**Check:** the `PRIO` column shows `5`. Higher values are used first.

## 3.8 NFS

[Back to the exercise](../exercises/03-storage.md#38-nfs-lab1-and-lab2-medium)

```bash
# lab1
apt install -y nfs-kernel-server
mkdir -p /srv/nfs
echo '/srv/nfs 192.168.56.0/24(rw,sync,no_subtree_check)' >> /etc/exports
exportfs -rav
systemctl enable --now nfs-server

# lab2
dnf install -y nfs-utils
mkdir -p /mnt/nfs
echo '192.168.56.10:/srv/nfs /mnt/nfs nfs defaults,_netdev,nofail 0 0' >> /etc/fstab
systemctl daemon-reload
mount -a
```

Because of `root_squash`, root on the client is treated as `nobody` and has no write permission in `/srv/nfs` (owner root, `755`). The clean solution is a directory with a suitable owner, such as `chown 1000:1000 /srv/nfs` if the UID is the same on both systems. `no_root_squash` would be possible but is insecure.

**Check:** `findmnt /mnt/nfs`, and as a user with UID 1000 `touch /mnt/nfs/test`.

## 3.9 Automounter

[Back to the exercise](../exercises/03-storage.md#39-automounter-lab2-medium)

```bash
umount /mnt/nfs
sed -i '\|/mnt/nfs|d' /etc/fstab; systemctl daemon-reload
dnf install -y autofs
echo '/mnt/auto /etc/auto.lab --timeout=60' > /etc/auto.master.d/lab.autofs
echo 'project -fstype=nfs,rw 192.168.56.10:/srv/nfs' > /etc/auto.lab
systemctl enable --now autofs
systemctl restart autofs
ls /mnt/auto/project
```

With systemd:

```text
192.168.56.10:/srv/nfs /mnt/nfs nfs noauto,x-systemd.automount,x-systemd.idle-timeout=60,_netdev 0 0
```

Then run `systemctl daemon-reload && systemctl restart remote-fs.target`.

**Check:** `findmnt -t nfs4` is empty before the access, shows the mount afterwards and is empty again after a good minute.

## 3.10 iSCSI

[Back to the exercise](../exercises/03-storage.md#310-iscsi-lab1-and-lab2-hard)

```bash
# lab1
apt install -y targetcli-fb
targetcli /backstores/fileio create lun0 /srv/iscsi.img 1G
targetcli /iscsi create iqn.2026-12.local.lab:storage
targetcli /iscsi/iqn.2026-12.local.lab:storage/tpg1/luns create /backstores/fileio/lun0
targetcli /iscsi/iqn.2026-12.local.lab:storage/tpg1/acls create iqn.2026-12.local.lab:lab2
targetcli saveconfig
systemctl enable rtslib-fb-targetctl
# If a firewall is active: open TCP 3260

# lab2
dnf install -y iscsi-initiator-utils
echo 'InitiatorName=iqn.2026-12.local.lab:lab2' > /etc/iscsi/initiatorname.iscsi
systemctl enable --now iscsid; systemctl restart iscsid
iscsiadm -m discovery -t sendtargets -p 192.168.56.10
iscsiadm -m node -T iqn.2026-12.local.lab:storage -p 192.168.56.10 --login
lsblk                                  # new device, assumed to be sdb here
mkfs.ext4 /dev/sdb
mkdir -p /mnt/iscsi
echo "UUID=$(blkid -s UUID -o value /dev/sdb) /mnt/iscsi ext4 _netdev,nofail 0 0" >> /etc/fstab
systemctl daemon-reload
mount -a
```

`_netdev` is important here because the device only becomes available after the network. On RHEL, the `iscsi` service automatically logs in to known targets at boot (`systemctl is-enabled iscsi`).

**Check:** `iscsiadm -m session` and, after a reboot, `findmnt /mnt/iscsi`.

## 3.11 Storage performance

[Back to the exercise](../exercises/03-storage.md#311-storage-performance-easy)

```bash
dd if=/dev/zero of=/srv/web/load bs=1M count=800 oflag=direct &
iostat -xz 1 5         # device with high w/s and %util, duration in w_await
pidstat -d 1 5         # kB_wr/s per process: dd
rm /srv/web/load
```

LVM volumes appear as `dm-0`, `dm-1`. `lsblk` or `ls -l /dev/mapper` shows the mapping. `iostat` and `pidstat` come from the `sysstat` package.

## 3.12 VFS and bind mount

[Back to the exercise](../exercises/03-storage.md#312-vfs-and-bind-mount-easy)

```bash
mkdir -p /home/webadmin/web
echo '/srv/web /home/webadmin/web none bind 0 0' >> /etc/fstab
systemctl daemon-reload; mount -a

mkdir -p /mnt/ram
mount -t tmpfs -o size=128M tmpfs /mnt/ram

fuser -vm /srv/log
lsof +f -- /srv/log
```

Often it is your own shell whose current directory is located there. In that case `cd /` is enough.

**Check:** `findmnt /home/webadmin/web` and `df -h /mnt/ram`.
