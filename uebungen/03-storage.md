# Übungen 3: Storage

[Zusammenfassung](../zusammenfassung/03-storage.md) · [Lösungen](../loesungen/03-storage.md)

**Achtung:** Diese Übungen überschreiben `/dev/vdb` und `/dev/vdc`. Vorher mit `lsblk` prüfen, welche Platten leer sind. Vorher einen Snapshot anlegen. Alle Aufgaben laufen auf lab1, sofern nichts anderes angegeben ist, und bauen teilweise aufeinander auf.

## 3.1 Partition und Dateisystem (leicht)

1. Lege auf `/dev/vdb` eine GPT-Tabelle mit zwei Partitionen an: die erste mit 1 GiB, die zweite mit dem Rest.
2. Formatiere die erste mit ext4 und dem Label `DATEN`.
3. Hänge sie dauerhaft über die UUID unter `/mnt/daten` ein, ohne Ausführung von Programmen und ohne Aktualisierung der Zugriffszeiten.

## 3.2 LVM anlegen (mittel)

1. Erstelle aus `/dev/vdb2` und `/dev/vdc` die Volume Group `vglab` mit einer Extent-Größe von 8 MiB.
2. Lege das Logical Volume `lvweb` mit 1 GiB und XFS an, dauerhaft eingehängt unter `/srv/web`.
3. Lege das Logical Volume `lvlog` mit 100 Extents und ext4 an, dauerhaft eingehängt unter `/srv/log`.

## 3.3 LVM vergrößern und verkleinern (mittel)

1. Vergrößere `lvweb` im laufenden Betrieb um 500 MiB samt Dateisystem.
2. Verkleinere `lvlog` auf 400 MiB, ohne Daten zu verlieren.
3. Warum geht Schritt 2 nicht mit `lvweb`?

## 3.4 Snapshot (mittel)

1. Lege in `/srv/log` die Datei `wichtig.txt` an.
2. Erstelle einen Snapshot `snaplog` mit 200 MiB.
3. Lösche die Datei und stelle den alten Zustand über den Snapshot wieder her.

## 3.5 Platte ersetzen (schwer)

`/dev/vdc` soll aus `vglab` entfernt werden, ohne die Dateisysteme auszuhängen. Alle Daten müssen erhalten bleiben.

## 3.6 Dateisystem reparieren (mittel)

Vorbereitung:

```bash
truncate -s 300M /root/defekt.img
mkfs.ext4 -q -b 4096 /root/defekt.img
dd if=/dev/zero of=/root/defekt.img bs=4096 count=1 conv=notrunc
```

`mount -o loop /root/defekt.img /mnt` schlägt fehl. Repariere das Dateisystem und hänge es ein.

## 3.7 Swap (leicht)

1. Lege eine 512 MiB große Swap-Datei `/swapfile-lab` an und aktiviere sie dauerhaft mit Priorität 5.
2. Zeige die Reihenfolge der Swap-Bereiche.

## 3.8 NFS (lab1 und lab2, mittel)

1. lab1 gibt `/srv/nfs` für das Netz `192.168.56.0/24` mit Lese- und Schreibzugriff frei.
2. lab2 hängt die Freigabe dauerhaft unter `/mnt/nfs` ein. Ein Ausfall von lab1 darf den Start von lab2 nicht verhindern.
3. Warum kann root auf lab2 dort zunächst keine Datei anlegen?

## 3.9 Automounter (lab2, mittel)

Entferne den Mount aus 3.8. Die Freigabe soll stattdessen beim Zugriff auf `/mnt/auto/projekt` automatisch eingehängt und nach 60 Sekunden Leerlauf ausgehängt werden.

1. Löse die Aufgabe mit `autofs`.
2. Welche fstab-Zeile erreicht mit systemd dasselbe für `/mnt/nfs`?

## 3.10 iSCSI (lab1 und lab2, schwer)

1. lab1 stellt eine 1 GiB große Datei `/srv/iscsi.img` als iSCSI-LUN bereit. Zugriff hat nur der Initiator `iqn.2026-12.local.lab:lab2`.
2. lab2 verbindet sich, formatiert die LUN mit ext4 und hängt sie dauerhaft unter `/mnt/iscsi` ein.

## 3.11 Speicherleistung (leicht)

Erzeuge mit `dd` Schreiblast auf `/srv/web`. Finde währenddessen heraus, welches Gerät belastet ist, wie lang eine Schreibanfrage im Mittel dauert und welcher Prozess die Last verursacht.

## 3.12 VFS und Bind-Mount (leicht)

1. Stelle `/srv/web` zusätzlich dauerhaft unter `/home/webadmin/web` bereit.
2. Hänge ein `tmpfs` mit 128 MiB unter `/mnt/ram` ein, das nur für die Laufzeit gilt.
3. Jemand meldet beim Aushängen von `/srv/log` den Fehler `target is busy`. Wie findest du den Verursacher?
