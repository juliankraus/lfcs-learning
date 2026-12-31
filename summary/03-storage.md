# Chapter 3: Storage (20%)

Official competencies:

1. [Configure and manage LVM](#1-lvm)
2. [Manage the virtual filesystem](#2-virtual-filesystem-vfs)
3. [Create, manage and repair filesystems](#3-filesystems)
4. [Remote filesystems and network block devices](#4-remote-storage)
5. [Configure swap](#5-swap)
6. [Filesystem automounters](#6-automounters)
7. [Monitor storage performance](#7-storage-performance)

---

## 0. Basics: disks and partitions

```mermaid
flowchart LR
  A["Disk<br/>/dev/vdb"] -- "parted, fdisk" --> B["Partition<br/>/dev/vdb1"]
  B -- "mkfs" --> C["Filesystem"]
  C -- "mount" --> D["Directory<br/>/mnt/data"]
```

> [!TIP]
> **Start here**
>
> - `lsblk -f`: run this **first**, every time
> - `fdisk /dev/vdb`: create partitions interactively
> - `partprobe`: tell the kernel about the new table

```bash
lsblk -f                      # devices, filesystems, UUIDs, mount points
blkid /dev/vdb1
fdisk -l
wipefs /dev/vdb               # show existing signatures, -a erases them

# GPT with parted, non-interactive
parted -s /dev/vdb mklabel gpt mkpart data 1MiB 2GiB mkpart rest 2GiB 100%
partprobe /dev/vdb            # tell the kernel about the new table
```

Interactive: `fdisk` (MBR and GPT) or `gdisk` (GPT). MBR is limited to 2 TiB and 4 primary partitions, GPT does not have these limits.

**Practise now:** [3.1 Partition and filesystem](../exercises/03-storage.md#31-partition-and-filesystem-easy)

---

## 1. LVM

**What is it?** A flexible layer between disks and filesystems. PV = physical volume, VG = volume group, LV = logical volume. Space is allocated in *extents*, 4 MiB each by default.

**Use cases:** grow a filesystem while it is in use, combine several disks, take a snapshot before an update, replace an old disk during operation.

```mermaid
flowchart LR
  D1["/dev/vdb"] -- pvcreate --> P1["PV"]
  D2["/dev/vdc"] -- pvcreate --> P2["PV"]
  P1 -- vgcreate --> VG["VG<br/>one big pool"]
  P2 -- vgcreate --> VG
  VG -- lvcreate --> L1["LV"] -- mkfs --> F1["Filesystem"]
  VG -- lvcreate --> L2["LV"] -- mkfs --> F2["Filesystem"]
```

> [!TIP]
> **Start here**
>
> - Always the same order: `pvcreate`, `vgcreate`, `lvcreate`, `mkfs`
> - `pvs`, `vgs`, `lvs`: show each layer
> - `lvextend -r -L +1G /dev/vg/lv`: grow, `-r` includes the filesystem

**Create**

```bash
pvcreate /dev/vdb /dev/vdc
vgcreate vgdata /dev/vdb /dev/vdc          # -s 16M sets the extent size
lvcreate -n lvweb -L 2G vgdata             # fixed size
lvcreate -n lvlog -l 100%FREE vgdata       # all remaining space
lvcreate -n lvx -l 50 vgdata               # number of extents
mkfs.xfs /dev/vgdata/lvweb
```

**Display**

```bash
pvs; vgs; lvs                              # short
pvdisplay; vgdisplay; lvdisplay            # detailed
lvs -a -o +devices                         # what is on which disk?
```

### Growing and shrinking

**Grow**

```bash
vgextend vgdata /dev/vdd                   # add a new disk
lvextend -r -L +1G /dev/vgdata/lvweb       # -r grows the filesystem as well
lvextend -r -l +100%FREE /dev/vgdata/lvweb
```

**Shrink**

```bash
lvreduce -r -L 1G /dev/vgdata/lvdata      # ext4 only, NOT XFS, back up first
```

Without `-r`, follow up with `resize2fs /dev/vgdata/lv` (ext4) or `xfs_growfs /mountpoint` (XFS).

`-L 1G` sets the size **to** 1 GiB, `-L +1G` increases it **by** 1 GiB.

### Replacing a disk, snapshots, RAID, thin provisioning

**Replace a disk**

```bash
pvmove /dev/vdb /dev/vdd                   # move data during operation
vgreduce vgdata /dev/vdb; pvremove /dev/vdb
```

**Snapshots**

```bash
lvcreate -s -n snap -L 500M /dev/vgdata/lvweb   # snapshot
mount -o ro,nouuid /dev/vgdata/snap /mnt        # nouuid for XFS only
lvconvert --merge /dev/vgdata/snap              # roll back, unmount the origin first
lvremove /dev/vgdata/snap
```

**RAID and thin provisioning**

```bash
lvcreate --type raid1 -m 1 -n lvmirror -L 1G vgdata
lvcreate --type thin-pool -L 3G -n pool vgdata
lvcreate -V 10G --thinpool pool -n thin1 vgdata
```

> [!WARNING]
> **Pitfalls**
>
> - A classic snapshot that fills up becomes invalid. Choose a generous size and watch it with `lvs`.
> - XFS cannot be shrunk.
> - Order when deleting: `umount`, remove the fstab entry, `lvremove`, `vgremove`, `pvremove`.

**Practise now:** [3.2 Creating LVM](../exercises/03-storage.md#32-creating-lvm-medium) · [3.3 Growing and shrinking LVM](../exercises/03-storage.md#33-growing-and-shrinking-lvm-medium) · [3.4 Snapshot](../exercises/03-storage.md#34-snapshot-medium) · [3.5 Replacing a disk](../exercises/03-storage.md#35-replacing-a-disk-hard)

---

## 2. Virtual filesystem (VFS)

```mermaid
flowchart LR
  A["Edit /etc/fstab"] --> B["findmnt --verify"]
  B -- error --> A
  B -- ok --> C["systemctl<br/>daemon-reload"] --> D["mount -a"] --> E["Safe to reboot"]
```

> [!TIP]
> **Start here**
>
> - `mount /dev/vdb1 /mnt/data`: until the next reboot
> - `/etc/fstab`: permanent
> - `findmnt --verify`, then `mount -a`: test every fstab change
> - `fuser -vm /mnt/data`: who blocks the unmount?

**What is it?** The kernel layer that brings all filesystems together under one directory tree with a uniform interface. This includes filesystems without a disk:

| Filesystem | Mount point | Purpose |
|---|---|---|
| `proc` | `/proc` | processes and kernel parameters |
| `sysfs` | `/sys` | devices and drivers |
| `tmpfs` | `/run`, `/dev/shm` | files in RAM |
| `devtmpfs` | `/dev` | device files |
| `cgroup2` | `/sys/fs/cgroup` | resource control |
| `overlay` | | stacked layers, e.g. for containers |

**Use cases:** mount disks permanently, secure untrusted mounts with `noexec`, make a directory available in a second place, fast temporary storage in RAM.

```bash
mount /dev/vdb1 /mnt/data
mount -o remount,ro /mnt/data             # change options
mount --bind /srv/data /home/anna/data     # mount a directory in a second place
mount -t tmpfs -o size=256M tmpfs /mnt/ram
umount /mnt/data                          # -l detaches lazily
findmnt; findmnt /mnt/data
fuser -vm /mnt/data; lsof +f -- /mnt/data   # who is blocking "target is busy"?
cat /proc/filesystems                      # filesystems supported by the kernel
```

### /etc/fstab

```text
# device                                   mount point  type   options                  dump fsck
UUID=3f0c…                                 /mnt/data   ext4   defaults,noatime         0    2
/dev/vgdata/lvweb                          /srv/web     xfs    defaults,nodev,nosuid    0    0
/srv/data                                 /home/x/d    none   bind                     0    0
tmpfs                                      /mnt/ram     tmpfs  size=256M,mode=1777      0    0
```

Last column: `1` for `/`, `2` for other ext filesystems, `0` for no check (always for XFS, NFS, swap).

| Option | Effect |
|---|---|
| `ro` / `rw` | read-only / read-write |
| `noexec`, `nosuid`, `nodev` | no programs / no SUID / no device files |
| `noatime` | do not write access times |
| `nofail` | boot continues if the device is missing |
| `_netdev` | mount only once the network is up |

Check after every change:

```bash
findmnt --verify
systemctl daemon-reload
mount -a
```

> [!WARNING]
> **Pitfall:** an error in fstab can halt the boot. Use UUIDs instead of `/dev/sdX`, because device names can change.

**Practise now:** [3.12 VFS and bind mount](../exercises/03-storage.md#312-vfs-and-bind-mount-easy)

---

## 3. Filesystems

```mermaid
flowchart TD
  A["Filesystem is damaged"] --> B["umount"]
  B --> C{"Which type?<br/>lsblk -f"}
  C -- ext4 --> D["e2fsck -f"]
  C -- XFS --> E["xfs_repair"]
```

> [!TIP]
> **Start here**
>
> - `mkfs.ext4` or `mkfs.xfs`: create
> - `resize2fs` (ext4) or `xfs_growfs` (XFS): grow
> - Repair only **unmounted** filesystems
> - XFS cannot be shrunk

| | ext4 | XFS | Btrfs |
|---|---|---|---|
| Typical use | default on Debian/Ubuntu | default on RHEL, large files | snapshots, subvolumes |
| Grow | yes, online | yes, online only | yes |
| Shrink | yes, unmounted only | **no** | yes |
| Repair | `e2fsck` | `xfs_repair` | `btrfs check` |

**Create**

```bash
mkfs.ext4 -L data /dev/vdb1
mkfs.xfs -L web -f /dev/vdc1               # -f overwrites an old signature
```

**Show and change properties**

```bash
tune2fs -l /dev/vdb1                       # show properties
tune2fs -L new -m 1 /dev/vdb1              # label, reserved blocks to 1%
xfs_info /srv/web; xfs_admin -L new /dev/vdc1
```

**Grow**

```bash
resize2fs /dev/vdb1                        # ext4 to the device size
xfs_growfs /srv/web                        # expects the mount point
```

### Repair

Always **unmounted**:

**Normal case**

```bash
umount /dev/vdb1
e2fsck -f /dev/vdb1                        # -y answers yes to everything
xfs_repair -n /dev/vdc1                    # check only
xfs_repair /dev/vdc1                       # -L discards the journal, last resort
```

**Primary superblock damaged**

```bash
# Primary superblock damaged
mke2fs -n /dev/vdb1                        # -n: creates nothing, shows backup superblocks
e2fsck -b 32768 /dev/vdb1
```

> [!WARNING]
> **Pitfalls**
>
> - `mke2fs -n` only shows the correct positions if the filesystem was created with the same options. Never forget the `-n`.
> - A filesystem that was mounted read-only after errors (check `dmesg`) needs a repair, not just `remount,rw`.

### Quotas (additional knowledge)

<details>
<summary>Reference: open it when you need it</summary>

```bash
# Set the usrquota option in fstab and remount
quotacheck -cum /srv/data; quotaon /srv/data       # ext4
setquota -u anna 500M 600M 0 0 /srv/data            # blocks soft/hard, inodes soft/hard
repquota -s /srv/data
xfs_quota -x -c 'limit bsoft=500m bhard=600m anna' /srv/web   # XFS
```

</details>

### Software RAID with mdadm (additional knowledge)

<details>
<summary>Reference: open it when you need it</summary>

```bash
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/vdb /dev/vdc
cat /proc/mdstat; mdadm --detail /dev/md0
mdadm --detail --scan >> /etc/mdadm/mdadm.conf       # RHEL: /etc/mdadm.conf
update-initramfs -u                                  # Debian/Ubuntu
mdadm /dev/md0 --fail /dev/vdb --remove /dev/vdb
mdadm /dev/md0 --add /dev/vdd
```

</details>

**Practise now:** [3.6 Repairing a filesystem](../exercises/03-storage.md#36-repairing-a-filesystem-medium)

---

## 4. Remote storage

```mermaid
flowchart TD
  A{"What does the<br/>server share?"} -- "directories" --> B["NFS, SMB, SSHFS<br/>many clients at once"]
  A -- "a whole disk" --> C["iSCSI, NBD<br/>one client at a time"]
```

> [!TIP]
> **Start here**
>
> - Start with NFS, it is the most common one
> - Server: `/etc/exports`, then `exportfs -rav`
> - Client: `mount -t nfs lab1:/srv/nfs /mnt/nfs`
> - In fstab, add `_netdev`

| Technology | Level | Use |
|---|---|---|
| NFS | filesystem | shared directories between Linux systems |
| SMB/CIFS | filesystem | shares with Windows |
| SSHFS | filesystem | quick, no server configuration, over SSH |
| iSCSI | block device | SAN over TCP, port 3260 |
| NBD | block device | simple network block device, port 10809 |

Rule of thumb: many clients can use a **filesystem** at the same time. A **block device** with ext4 or XFS may only be mounted by one client at a time.

### NFS

**Server**

```bash
# Server
apt install nfs-kernel-server            # RHEL: dnf install nfs-utils
mkdir -p /srv/nfs
echo '/srv/nfs 192.168.56.0/24(rw,sync,no_subtree_check)' >> /etc/exports
exportfs -rav                            # reload the exports
systemctl enable --now nfs-server
exportfs -v
```

**Client**

```bash
# Client
apt install nfs-common                   # RHEL: nfs-utils
showmount -e lab1                        # only with NFSv3 services
mount -t nfs lab1:/srv/nfs /mnt/nfs
```

fstab: `lab1:/srv/nfs /mnt/nfs nfs defaults,_netdev 0 0`

- **No space** between the network and the options in `/etc/exports`. With a space, the options apply to all hosts.
- `root_squash` is the default: root on the client becomes `nobody`.
- Firewall on RHEL: `firewall-cmd --permanent --add-service=nfs` (for `showmount` also `mountd` and `rpc-bind`).

### SMB/CIFS and SSHFS

<details>
<summary>Reference: open it when you need it</summary>

```bash
apt install cifs-utils
mount -t cifs //server/share /mnt/smb -o credentials=/root/.smb,uid=1000
# /root/.smb (chmod 600): username=..., password=...
sshfs anna@lab2:/data /mnt/ssh; fusermount3 -u /mnt/ssh
```

</details>

### iSCSI

**Target**

```bash
# Target (server), package targetcli-fb or targetcli
targetcli /backstores/block create disk1 /dev/vdb
targetcli /iscsi create iqn.2026-12.com.example:target1
targetcli /iscsi/iqn.2026-12.com.example:target1/tpg1/luns create /backstores/block/disk1
targetcli /iscsi/iqn.2026-12.com.example:target1/tpg1/acls create iqn.2026-12.com.example:client1
targetcli saveconfig
```

**Initiator**

```bash
# Initiator (client), package open-iscsi or iscsi-initiator-utils
echo 'InitiatorName=iqn.2026-12.com.example:client1' > /etc/iscsi/initiatorname.iscsi
systemctl restart iscsid
iscsiadm -m discovery -t sendtargets -p 192.168.56.11
iscsiadm -m node -T iqn.2026-12.com.example:target1 -p 192.168.56.11 --login
lsblk
iscsiadm -m node -T iqn.2026-12.com.example:target1 -p 192.168.56.11 --logout
```

### NBD

<details>
<summary>Reference: open it when you need it</summary>

```bash
# Server: package nbd-server, configuration /etc/nbd-server/config
#   [generic]
#   [disk1]
#       exportname = /srv/disk1.img
systemctl restart nbd-server

# Client: package nbd-client
modprobe nbd
nbd-client -l lab1                       # list exports, must be permitted (allowlist = true)
nbd-client lab1 -N disk1 /dev/nbd0
nbd-client -d /dev/nbd0                  # disconnect
```

</details>

**Practise now:** [3.8 NFS](../exercises/03-storage.md#38-nfs-lab1-and-lab2-medium) · [3.10 iSCSI](../exercises/03-storage.md#310-iscsi-lab1-and-lab2-hard)

---

## 5. Swap

**What is it?** Swap space on disk. The kernel moves rarely used memory pages there.

**Use cases:** buffer for memory peaks, hibernation.

```mermaid
flowchart LR
  A["dd<br/>create the file"] --> B["chmod 600"] --> C["mkswap"] --> D["swapon"] --> E["fstab entry"]
```

> [!TIP]
> **Start here**
>
> - `mkswap`, then `swapon`: prepare and activate
> - `swapon --show`: check
> - Add an fstab line, otherwise it is gone after a reboot

**Partition or LV**

```bash
# Partition or LV
mkswap /dev/vdb2
swapon /dev/vdb2
```

**File**

```bash
# File
dd if=/dev/zero of=/swapfile bs=1M count=1024 status=progress
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
```

**Check and switch off**

```bash
swapon --show; free -h
swapoff /swapfile
sysctl vm.swappiness                     # tendency to swap, default 60
```

fstab: `/swapfile none swap sw 0 0` or `UUID=… none swap sw,pri=10 0 0`. A higher priority is used first. `swapon -a` tests the entry.

> [!WARNING]
> **Pitfall:** swap files must not contain holes. `truncate` is therefore unsuitable, `dd` works everywhere.

**Practise now:** [3.7 Swap](../exercises/03-storage.md#37-swap-easy)

---

## 6. Automounters

**What is it?** Filesystems are mounted only when accessed and unmounted again after being idle.

**Use cases:** home directories over NFS, rarely used shares, booting without waiting for an NFS server.

```mermaid
flowchart LR
  A["Not mounted"] -- "someone opens<br/>the directory" --> B["Mounted"]
  B -- "idle for 60 seconds" --> A
```

> [!TIP]
> **Start here**
>
> - Shortest way: `noauto,x-systemd.automount` in fstab
> - autofs needs two files: the master file and the map
> - Test it by opening the directory, for example with `ls`

### Option A: autofs

```bash
apt install autofs          # RHEL: dnf install autofs
```

`/etc/auto.master.d/data.autofs`:

```text
/mnt/auto   /etc/auto.data   --timeout=60
```

`/etc/auto.data` (indirect map, the key is the subdirectory):

```text
project   -fstype=nfs,rw   lab1:/srv/nfs
```

```bash
systemctl enable --now autofs
systemctl reload autofs     # after changes
ls /mnt/auto/project        # the access triggers the mount
```

- **Direct map:** in the master file `/-  /etc/auto.direct`, in the map absolute paths: `/data -fstype=nfs lab1:/srv/nfs`
- **Wildcard for home directories:** `*  -fstype=nfs,rw  lab1:/export/home/&`

### Option B: systemd

The easiest way is through fstab:

```text
lab1:/srv/nfs  /mnt/nfs  nfs  noauto,x-systemd.automount,x-systemd.idle-timeout=60,_netdev  0 0
```

```bash
systemctl daemon-reload
systemctl restart remote-fs.target       # local filesystems: local-fs.target
systemctl list-units --type=automount
```

> [!WARNING]
> **Pitfall:** with indirect maps, the subdirectory only appears in `ls /mnt/auto` after the first access.

**Practise now:** [3.9 Automounter](../exercises/03-storage.md#39-automounter-lab2-medium)

---

## 7. Storage performance

**Use cases:** a database is slow, the system has high `iowait`, a disk is gradually failing.

```mermaid
flowchart LR
  A["Which disk?<br/>iostat -xz 1"] --> B["Which process?<br/>iotop -o"] --> C["Is the disk healthy?<br/>smartctl -a"]
```

> [!TIP]
> **Start here**
>
> - `iostat -xz 1`: look at `r_await`, `w_await` and `%util`
> - `iotop -o`: which process causes the load?
> - Ignore the first `iostat` output, it is the average since boot

```bash
iostat -xz 1                 # package sysstat; the first output is the average since boot
iotop -o                     # only processes with active I/O
pidstat -d 1                 # I/O per process
vmstat 1                     # columns b and wa
smartctl -a /dev/sda         # hardware health, package smartmontools
cat /sys/block/sda/queue/scheduler
fio --name=test --rw=randread --bs=4k --size=256M --runtime=30 --direct=1 --filename=/mnt/data/fio.test
```

| Column in `iostat -x` | Meaning |
|---|---|
| `r/s`, `w/s` | reads and writes per second |
| `rkB/s`, `wkB/s` | throughput |
| `r_await`, `w_await` | average duration of a request in ms, including queueing |
| `aqu-sz` | average queue length |
| `%util` | share of time with activity. On SSDs and RAID, 100% does not necessarily mean saturation. |

**Practise now:** [3.11 Storage performance](../exercises/03-storage.md#311-storage-performance-easy)
