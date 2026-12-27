# Kapitel 3: Storage (20 %)

Offizielle Kompetenzen:

1. [LVM konfigurieren und verwalten](#1-lvm)
2. [Virtuelles Dateisystem verwalten](#2-virtuelles-dateisystem-vfs)
3. [Dateisysteme erstellen, verwalten und reparieren](#3-dateisysteme)
4. [Entfernte Dateisysteme und Netzwerk-Blockgeräte](#4-entfernter-speicher)
5. [Swap konfigurieren](#5-swap)
6. [Automounter für Dateisysteme](#6-automounter)
7. [Speicherleistung überwachen](#7-speicherleistung)

---

## 0. Grundlage: Platten und Partitionen

```bash
lsblk -f                      # Geräte, Dateisysteme, UUIDs, Mountpoints
blkid /dev/vdb1
fdisk -l
wipefs /dev/vdb               # vorhandene Signaturen anzeigen, -a löscht sie

# GPT mit parted, ohne Dialog
parted -s /dev/vdb mklabel gpt mkpart daten 1MiB 2GiB mkpart rest 2GiB 100%
partprobe /dev/vdb            # Kernel über die neue Tabelle informieren
```

Interaktiv: `fdisk` (MBR und GPT) oder `gdisk` (GPT). MBR kann höchstens 2 TiB und 4 primäre Partitionen, GPT hat diese Grenzen nicht.

---

## 1. LVM

**Was ist das?** Eine flexible Schicht zwischen Platten und Dateisystemen:

```text
Platte/Partition  →  PV (Physical Volume)
mehrere PVs       →  VG (Volume Group)
Teile der VG      →  LV (Logical Volume)  →  Dateisystem
```

Speicher wird in *Extents* vergeben, standardmäßig 4 MiB.

**Use Cases:** Dateisystem im laufenden Betrieb vergrößern, mehrere Platten zusammenfassen, Snapshot vor einem Update, alte Platte im Betrieb austauschen.

```bash
pvcreate /dev/vdb /dev/vdc
vgcreate vgdata /dev/vdb /dev/vdc          # -s 16M setzt die Extent-Größe
lvcreate -n lvweb -L 2G vgdata             # feste Größe
lvcreate -n lvlog -l 100%FREE vgdata       # gesamter Rest
lvcreate -n lvx -l 50 vgdata               # Anzahl Extents
mkfs.xfs /dev/vgdata/lvweb

pvs; vgs; lvs                              # kurz
pvdisplay; vgdisplay; lvdisplay            # ausführlich
lvs -a -o +devices                         # auf welcher Platte liegt was?
```

### Vergrößern und verkleinern

```bash
vgextend vgdata /dev/vdd                   # neue Platte aufnehmen
lvextend -r -L +1G /dev/vgdata/lvweb       # -r vergrößert das Dateisystem gleich mit
lvextend -r -l +100%FREE /dev/vgdata/lvweb

lvreduce -r -L 1G /dev/vgdata/lvdaten      # nur ext4, NICHT XFS, vorher Backup
```

Ohne `-r` folgt danach `resize2fs /dev/vgdata/lv` (ext4) oder `xfs_growfs /mountpoint` (XFS).

`-L 1G` setzt die Größe **auf** 1 GiB, `-L +1G` erhöht **um** 1 GiB.

### Platte ersetzen, Snapshot, RAID, Thin

```bash
pvmove /dev/vdb /dev/vdd                   # Daten im Betrieb verschieben
vgreduce vgdata /dev/vdb; pvremove /dev/vdb

lvcreate -s -n snap -L 500M /dev/vgdata/lvweb   # Snapshot
mount -o ro,nouuid /dev/vgdata/snap /mnt        # nouuid nur bei XFS
lvconvert --merge /dev/vgdata/snap              # Zustand zurückholen, Original aushängen
lvremove /dev/vgdata/snap

lvcreate --type raid1 -m 1 -n lvmirror -L 1G vgdata
lvcreate --type thin-pool -L 3G -n pool vgdata
lvcreate -V 10G --thinpool pool -n thin1 vgdata
```

**Stolperfallen**

- Ein voller klassischer Snapshot wird ungültig. Größe großzügig wählen und mit `lvs` beobachten.
- XFS lässt sich nicht verkleinern.
- Reihenfolge beim Löschen: `umount`, fstab-Eintrag entfernen, `lvremove`, `vgremove`, `pvremove`.

---

## 2. Virtuelles Dateisystem (VFS)

**Was ist das?** Die Kernel-Schicht, die alle Dateisysteme unter einem gemeinsamen Verzeichnisbaum mit einheitlicher Schnittstelle zusammenführt. Dazu gehören auch Dateisysteme ohne Platte:

| Dateisystem | Mountpoint | Zweck |
|---|---|---|
| `proc` | `/proc` | Prozesse und Kernel-Parameter |
| `sysfs` | `/sys` | Geräte und Treiber |
| `tmpfs` | `/run`, `/dev/shm` | Dateien im RAM |
| `devtmpfs` | `/dev` | Gerätedateien |
| `cgroup2` | `/sys/fs/cgroup` | Ressourcensteuerung |
| `overlay` | | übereinandergelegte Schichten, z. B. für Container |

**Use Cases:** Datenträger dauerhaft einhängen, unsichere Mounts mit `noexec` absichern, ein Verzeichnis an einer zweiten Stelle bereitstellen, schnelle temporäre Ablage im RAM.

```bash
mount /dev/vdb1 /mnt/daten
mount -o remount,ro /mnt/daten             # Optionen ändern
mount --bind /srv/daten /home/anna/daten   # Verzeichnis zusätzlich einhängen
mount -t tmpfs -o size=256M tmpfs /mnt/ram
umount /mnt/daten                          # -l hängt verzögert aus
findmnt; findmnt /mnt/daten
fuser -vm /mnt/daten; lsof +f -- /mnt/daten   # wer blockiert „target is busy“?
cat /proc/filesystems                      # vom Kernel unterstützte Dateisysteme
```

### /etc/fstab

```text
# Gerät                                    Mountpoint   Typ    Optionen                 dump fsck
UUID=3f0c…                                 /mnt/daten   ext4   defaults,noatime         0    2
/dev/vgdata/lvweb                          /srv/web     xfs    defaults,nodev,nosuid    0    0
/srv/daten                                 /home/x/d    none   bind                     0    0
tmpfs                                      /mnt/ram     tmpfs  size=256M,mode=1777      0    0
```

Letzte Spalte: `1` für `/`, `2` für andere ext-Dateisysteme, `0` für keine Prüfung (immer bei XFS, NFS, Swap).

| Option | Wirkung |
|---|---|
| `ro` / `rw` | nur lesen / schreiben |
| `noexec`, `nosuid`, `nodev` | keine Programme / kein SUID / keine Gerätedateien |
| `noatime` | Zugriffszeiten nicht schreiben |
| `nofail` | Boot läuft weiter, wenn das Gerät fehlt |
| `_netdev` | erst einhängen, wenn das Netzwerk da ist |

Nach jeder Änderung prüfen:

```bash
findmnt --verify
systemctl daemon-reload
mount -a
```

**Stolperfalle:** Ein Fehler in der fstab kann den Boot anhalten. UUIDs statt `/dev/sdX` verwenden, weil sich Gerätenamen ändern können.

---

## 3. Dateisysteme

| | ext4 | XFS | Btrfs |
|---|---|---|---|
| Typische Verwendung | Standard bei Debian/Ubuntu | Standard bei RHEL, große Dateien | Snapshots, Subvolumes |
| Vergrößern | ja, online | ja, nur online | ja |
| Verkleinern | ja, nur ausgehängt | **nein** | ja |
| Reparatur | `e2fsck` | `xfs_repair` | `btrfs check` |

```bash
mkfs.ext4 -L daten /dev/vdb1
mkfs.xfs -L web -f /dev/vdc1               # -f überschreibt eine alte Signatur

tune2fs -l /dev/vdb1                       # Eigenschaften anzeigen
tune2fs -L neu -m 1 /dev/vdb1              # Label, reservierte Blöcke auf 1 %
xfs_info /srv/web; xfs_admin -L neu /dev/vdc1

resize2fs /dev/vdb1                        # ext4 auf Gerätegröße
xfs_growfs /srv/web                        # erwartet den Mountpoint
```

### Reparieren

Immer **ausgehängt**:

```bash
umount /dev/vdb1
e2fsck -f /dev/vdb1                        # -y beantwortet alles mit ja
xfs_repair -n /dev/vdc1                    # nur prüfen
xfs_repair /dev/vdc1                       # -L verwirft das Journal, letzter Ausweg

# Primärer Superblock defekt
mke2fs -n /dev/vdb1                        # -n: legt nichts an, zeigt Backup-Superblöcke
e2fsck -b 32768 /dev/vdb1
```

**Stolperfallen**

- `mke2fs -n` nennt nur dann die richtigen Positionen, wenn das Dateisystem mit denselben Optionen erstellt wurde. Das `-n` nie vergessen.
- Ein nach Fehlern nur lesbar eingehängtes Dateisystem (`dmesg` prüfen) braucht eine Reparatur, kein bloßes `remount,rw`.

### Quotas (Zusatzwissen)

```bash
# Option usrquota in der fstab setzen und neu einhängen
quotacheck -cum /srv/daten; quotaon /srv/daten       # ext4
setquota -u anna 500M 600M 0 0 /srv/daten            # Blöcke soft/hard, Inodes soft/hard
repquota -s /srv/daten
xfs_quota -x -c 'limit bsoft=500m bhard=600m anna' /srv/web   # XFS
```

### Software-RAID mit mdadm (Zusatzwissen)

```bash
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/vdb /dev/vdc
cat /proc/mdstat; mdadm --detail /dev/md0
mdadm --detail --scan >> /etc/mdadm/mdadm.conf       # RHEL: /etc/mdadm.conf
update-initramfs -u                                  # Debian/Ubuntu
mdadm /dev/md0 --fail /dev/vdb --remove /dev/vdb
mdadm /dev/md0 --add /dev/vdd
```

---

## 4. Entfernter Speicher

| Technologie | Ebene | Einsatz |
|---|---|---|
| NFS | Dateisystem | gemeinsame Verzeichnisse zwischen Linux-Systemen |
| SMB/CIFS | Dateisystem | Freigaben mit Windows |
| SSHFS | Dateisystem | schnell und ohne Serverkonfiguration, über SSH |
| iSCSI | Blockgerät | SAN über TCP, Port 3260 |
| NBD | Blockgerät | einfaches Netzwerk-Blockgerät, Port 10809 |

Merksatz: Ein **Dateisystem** kann von vielen Clients gleichzeitig benutzt werden. Ein **Blockgerät** mit ext4 oder XFS darf nur ein Client zur gleichen Zeit einhängen.

### NFS

```bash
# Server
apt install nfs-kernel-server            # RHEL: dnf install nfs-utils
mkdir -p /srv/nfs
echo '/srv/nfs 192.168.56.0/24(rw,sync,no_subtree_check)' >> /etc/exports
exportfs -rav                            # Exporte neu laden
systemctl enable --now nfs-server
exportfs -v

# Client
apt install nfs-common                   # RHEL: nfs-utils
showmount -e lab1                        # nur mit NFSv3-Diensten
mount -t nfs lab1:/srv/nfs /mnt/nfs
```

fstab: `lab1:/srv/nfs /mnt/nfs nfs defaults,_netdev 0 0`

- **Kein Leerzeichen** zwischen Netz und Optionen in `/etc/exports`. Mit Leerzeichen gelten die Optionen für alle Hosts.
- `root_squash` ist Standard: root des Clients wird zu `nobody`.
- Firewall bei RHEL: `firewall-cmd --permanent --add-service=nfs` (für `showmount` zusätzlich `mountd` und `rpc-bind`).

### SMB/CIFS und SSHFS

```bash
apt install cifs-utils
mount -t cifs //server/share /mnt/smb -o credentials=/root/.smb,uid=1000
# /root/.smb (chmod 600): username=..., password=...
sshfs anna@lab2:/daten /mnt/ssh; fusermount3 -u /mnt/ssh
```

### iSCSI

```bash
# Target (Server), Paket targetcli-fb bzw. targetcli
targetcli /backstores/block create disk1 /dev/vdb
targetcli /iscsi create iqn.2026-12.com.example:target1
targetcli /iscsi/iqn.2026-12.com.example:target1/tpg1/luns create /backstores/block/disk1
targetcli /iscsi/iqn.2026-12.com.example:target1/tpg1/acls create iqn.2026-12.com.example:client1
targetcli saveconfig

# Initiator (Client), Paket open-iscsi bzw. iscsi-initiator-utils
echo 'InitiatorName=iqn.2026-12.com.example:client1' > /etc/iscsi/initiatorname.iscsi
systemctl restart iscsid
iscsiadm -m discovery -t sendtargets -p 192.168.56.11
iscsiadm -m node -T iqn.2026-12.com.example:target1 -p 192.168.56.11 --login
lsblk
iscsiadm -m node -T iqn.2026-12.com.example:target1 -p 192.168.56.11 --logout
```

### NBD

```bash
# Server: Paket nbd-server, Konfiguration /etc/nbd-server/config
#   [generic]
#   [disk1]
#       exportname = /srv/disk1.img
systemctl restart nbd-server

# Client: Paket nbd-client
modprobe nbd
nbd-client -l lab1                       # Exporte auflisten, muss erlaubt sein (allowlist = true)
nbd-client lab1 -N disk1 /dev/nbd0
nbd-client -d /dev/nbd0                  # trennen
```

---

## 5. Swap

**Was ist das?** Auslagerungsspeicher auf der Platte. Der Kernel verschiebt selten genutzte Speicherseiten dorthin.

**Use Cases:** Puffer bei Speicherspitzen, Ruhezustand.

```bash
# Partition oder LV
mkswap /dev/vdb2
swapon /dev/vdb2

# Datei
dd if=/dev/zero of=/swapfile bs=1M count=1024 status=progress
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

swapon --show; free -h
swapoff /swapfile
sysctl vm.swappiness                     # Neigung zum Auslagern, Standard 60
```

fstab: `/swapfile none swap sw 0 0` oder `UUID=… none swap sw,pri=10 0 0`. Eine höhere Priorität wird zuerst benutzt. `swapon -a` testet den Eintrag.

**Stolperfalle:** Swap-Dateien dürfen keine Löcher haben. `truncate` ist deshalb ungeeignet, `dd` funktioniert überall.

---

## 6. Automounter

**Was ist das?** Dateisysteme werden erst beim Zugriff eingehängt und nach Leerlauf wieder ausgehängt.

**Use Cases:** Home-Verzeichnisse per NFS, selten benutzte Freigaben, Boot ohne Warten auf einen NFS-Server.

### Variante A: autofs

```bash
apt install autofs          # RHEL: dnf install autofs
```

`/etc/auto.master.d/daten.autofs`:

```text
/mnt/auto   /etc/auto.daten   --timeout=60
```

`/etc/auto.daten` (indirekte Map, der Schlüssel ist der Unterordner):

```text
projekt   -fstype=nfs,rw   lab1:/srv/nfs
```

```bash
systemctl enable --now autofs
systemctl reload autofs     # nach Änderungen
ls /mnt/auto/projekt        # der Zugriff löst den Mount aus
```

- **Direkte Map:** in der Master-Datei `/-  /etc/auto.direct`, in der Map absolute Pfade: `/daten -fstype=nfs lab1:/srv/nfs`
- **Wildcard für Home-Verzeichnisse:** `*  -fstype=nfs,rw  lab1:/export/home/&`

### Variante B: systemd

Am einfachsten über die fstab:

```text
lab1:/srv/nfs  /mnt/nfs  nfs  noauto,x-systemd.automount,x-systemd.idle-timeout=60,_netdev  0 0
```

```bash
systemctl daemon-reload
systemctl restart remote-fs.target       # lokale Dateisysteme: local-fs.target
systemctl list-units --type=automount
```

**Stolperfalle:** Bei indirekten Maps erscheint der Unterordner erst nach dem ersten Zugriff in `ls /mnt/auto`.

---

## 7. Speicherleistung

**Use Cases:** eine Datenbank ist langsam, das System hat hohes `iowait`, eine Platte fällt langsam aus.

```bash
iostat -xz 1                 # Paket sysstat; erste Ausgabe ist der Mittelwert seit dem Booten
iotop -o                     # nur Prozesse mit aktivem I/O
pidstat -d 1                 # I/O je Prozess
vmstat 1                     # Spalten b und wa
smartctl -a /dev/sda         # Zustand der Hardware, Paket smartmontools
cat /sys/block/sda/queue/scheduler
fio --name=test --rw=randread --bs=4k --size=256M --runtime=30 --direct=1 --filename=/mnt/daten/fio.test
```

| Spalte in `iostat -x` | Bedeutung |
|---|---|
| `r/s`, `w/s` | Lese- und Schreibvorgänge pro Sekunde |
| `rkB/s`, `wkB/s` | Durchsatz |
| `r_await`, `w_await` | mittlere Dauer einer Anfrage in ms, einschließlich Wartezeit |
| `aqu-sz` | mittlere Länge der Warteschlange |
| `%util` | Anteil der Zeit mit Aktivität. Bei SSDs und RAID bedeuten 100 % nicht zwingend Sättigung. |
