# Lösungen 3: Storage

[Übungen](../uebungen/03-storage.md) · [Zusammenfassung](../zusammenfassung/03-storage.md)

## 3.1 Partition und Dateisystem

```bash
lsblk
parted -s /dev/vdb mklabel gpt mkpart daten 1MiB 1025MiB mkpart lvm 1025MiB 100%
partprobe /dev/vdb
mkfs.ext4 -L DATEN /dev/vdb1
mkdir -p /mnt/daten
echo "UUID=$(blkid -s UUID -o value /dev/vdb1) /mnt/daten ext4 defaults,noexec,noatime 0 2" >> /etc/fstab
findmnt --verify
systemctl daemon-reload
mount -a
```

**Prüfen:** `findmnt /mnt/daten` zeigt `noexec` und `noatime`.

## 3.2 LVM anlegen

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

**Prüfen:** `vgs -o +vg_extent_size` zeigt `8.00m`. `lvs` zeigt für `lvlog` 800 MiB (100 × 8 MiB).

## 3.3 LVM vergrößern und verkleinern

```bash
lvextend -r -L +500M /dev/vglab/lvweb

umount /srv/log
lvreduce -r -L 400M /dev/vglab/lvlog
mount /srv/log
```

500 MiB ist kein Vielfaches von 8 MiB, LVM rundet deshalb auf 504 MiB auf.

XFS kann nicht verkleinert werden. Der einzige Weg ist: Daten sichern, neues kleineres Dateisystem anlegen, Daten zurückspielen.

**Prüfen:** `df -h /srv/web /srv/log`.

## 3.4 Snapshot

```bash
echo test > /srv/log/wichtig.txt; sync
lvcreate -s -n snaplog -L 200M /dev/vglab/lvlog
rm /srv/log/wichtig.txt

umount /srv/log
lvconvert --merge /dev/vglab/snaplog
mount /srv/log
cat /srv/log/wichtig.txt
```

Der Snapshot verschwindet nach dem Zusammenführen automatisch. Soll nur eine einzelne Datei zurück, genügt es, den Snapshot lesend einzuhängen und sie zu kopieren.

## 3.5 Platte ersetzen

```bash
pvs -o +pv_used                  # reicht der freie Platz auf /dev/vdb2?
pvmove /dev/vdc
vgreduce vglab /dev/vdc
pvremove /dev/vdc
```

Ohne Zielangabe verteilt `pvmove` die Daten auf die übrigen PVs. Fehlt dort Platz, zuerst mit `vgextend` eine neue Platte aufnehmen.

**Prüfen:** `pvs` zeigt `/dev/vdc` nicht mehr, `/srv/web` und `/srv/log` sind durchgehend eingehängt.

## 3.6 Dateisystem reparieren

Der primäre Superblock ist überschrieben. Bei 4-KiB-Blöcken liegt die erste Kopie in Block 32768:

```bash
mke2fs -n -b 4096 /root/defekt.img     # nur anzeigen, -n nicht vergessen
e2fsck -y -b 32768 -B 4096 /root/defekt.img
mount -o loop /root/defekt.img /mnt
```

**Prüfen:** `e2fsck -f /root/defekt.img` läuft nach dem Aushängen ohne Fehler durch.

## 3.7 Swap

```bash
dd if=/dev/zero of=/swapfile-lab bs=1M count=512
chmod 600 /swapfile-lab
mkswap /swapfile-lab
echo '/swapfile-lab none swap sw,pri=5 0 0' >> /etc/fstab
swapon -a
swapon --show
```

**Prüfen:** Die Spalte `PRIO` zeigt `5`. Höhere Werte werden zuerst benutzt.

## 3.8 NFS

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

Wegen `root_squash` wird root vom Client als `nobody` behandelt und hat in `/srv/nfs` (Eigentümer root, `755`) kein Schreibrecht. Sauber ist ein Verzeichnis mit passendem Eigentümer, etwa `chown 1000:1000 /srv/nfs`, wenn die UID auf beiden Systemen gleich ist. `no_root_squash` wäre möglich, ist aber unsicher.

**Prüfen:** `findmnt /mnt/nfs`, und als Benutzer mit UID 1000 `touch /mnt/nfs/test`.

## 3.9 Automounter

```bash
umount /mnt/nfs
sed -i '\|/mnt/nfs|d' /etc/fstab; systemctl daemon-reload
dnf install -y autofs
echo '/mnt/auto /etc/auto.lab --timeout=60' > /etc/auto.master.d/lab.autofs
echo 'projekt -fstype=nfs,rw 192.168.56.10:/srv/nfs' > /etc/auto.lab
systemctl enable --now autofs
systemctl restart autofs
ls /mnt/auto/projekt
```

Mit systemd:

```text
192.168.56.10:/srv/nfs /mnt/nfs nfs noauto,x-systemd.automount,x-systemd.idle-timeout=60,_netdev 0 0
```

Danach `systemctl daemon-reload && systemctl restart remote-fs.target`.

**Prüfen:** `findmnt -t nfs4` ist vor dem Zugriff leer, danach vorhanden und nach gut einer Minute wieder leer.

## 3.10 iSCSI

```bash
# lab1
apt install -y targetcli-fb
targetcli /backstores/fileio create lun0 /srv/iscsi.img 1G
targetcli /iscsi create iqn.2026-12.local.lab:storage
targetcli /iscsi/iqn.2026-12.local.lab:storage/tpg1/luns create /backstores/fileio/lun0
targetcli /iscsi/iqn.2026-12.local.lab:storage/tpg1/acls create iqn.2026-12.local.lab:lab2
targetcli saveconfig
systemctl enable rtslib-fb-targetctl
# Falls eine Firewall aktiv ist: TCP 3260 öffnen

# lab2
dnf install -y iscsi-initiator-utils
echo 'InitiatorName=iqn.2026-12.local.lab:lab2' > /etc/iscsi/initiatorname.iscsi
systemctl enable --now iscsid; systemctl restart iscsid
iscsiadm -m discovery -t sendtargets -p 192.168.56.10
iscsiadm -m node -T iqn.2026-12.local.lab:storage -p 192.168.56.10 --login
lsblk                                  # neues Gerät, hier als sdb angenommen
mkfs.ext4 /dev/sdb
mkdir -p /mnt/iscsi
echo "UUID=$(blkid -s UUID -o value /dev/sdb) /mnt/iscsi ext4 _netdev,nofail 0 0" >> /etc/fstab
systemctl daemon-reload
mount -a
```

`_netdev` ist hier wichtig, weil das Gerät erst nach dem Netzwerk verfügbar ist. Auf RHEL meldet sich der Dienst `iscsi` beim Start an bekannten Targets automatisch an (`systemctl is-enabled iscsi`).

**Prüfen:** `iscsiadm -m session` und nach einem Neustart `findmnt /mnt/iscsi`.

## 3.11 Speicherleistung

```bash
dd if=/dev/zero of=/srv/web/last bs=1M count=800 oflag=direct &
iostat -xz 1 5         # Gerät mit hohem w/s und %util, Dauer in w_await
pidstat -d 1 5         # kB_wr/s je Prozess: dd
rm /srv/web/last
```

LVM-Volumes erscheinen als `dm-0`, `dm-1`. Die Zuordnung zeigt `lsblk` oder `ls -l /dev/mapper`. `iostat` und `pidstat` stammen aus dem Paket `sysstat`.

## 3.12 VFS und Bind-Mount

```bash
mkdir -p /home/webadmin/web
echo '/srv/web /home/webadmin/web none bind 0 0' >> /etc/fstab
systemctl daemon-reload; mount -a

mkdir -p /mnt/ram
mount -t tmpfs -o size=128M tmpfs /mnt/ram

fuser -vm /srv/log
lsof +f -- /srv/log
```

Häufig ist es die eigene Shell, deren aktuelles Verzeichnis dort liegt. Dann genügt `cd /`.

**Prüfen:** `findmnt /home/webadmin/web` und `df -h /mnt/ram`.
