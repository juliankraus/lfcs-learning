# Probeprüfung

[Lösungen](../loesungen/06-probepruefung.md)

**Regeln:** 2 Stunden, 17 Aufgaben, nur Man-Pages und `/usr/share/doc`, keine Notizen. Alle Änderungen müssen einen Neustart überleben, sofern nichts anderes angegeben ist. Bestanden ab 67 Punkten.

**Vorbereitung:** Beide VMs auf den Snapshot zurücksetzen und die Zusatzplatten leeren. Dann auf lab1 dieses Skript ausführen:

```bash
apt update && apt install -y nginx acl sysstat git lvm2 docker.io chrony
useradd -m -s /bin/bash tom
mkdir -p /opt/daten && for i in 1 2 3 4 5; do head -c ${i}M /dev/urandom > /opt/daten/f$i.bin; done
printf 'INFO start\nERROR disk\nINFO ok\nERROR net\nWARN temp\n' > /opt/daten/app.log
cat > /etc/systemd/system/pruefung.service <<'EOT'
[Unit]
Description=Pruefungsdienst
[Service]
ExecStart=/usr/local/bin/pruefung.sh
Restart=no
[Install]
WantedBy=multi-user.target
EOT
printf '#!/bin/bsh\nexec sleep infinity\n' > /usr/local/bin/pruefung.sh
chmod 755 /usr/local/bin/pruefung.sh
systemctl daemon-reload
```

| Nr. | Host | Domäne | Punkte | Aufgabe |
|---|---|---|---|---|
| 1 | lab1 | Essential | 5 | Schreibe alle Dateien unter `/opt/daten`, die größer als 2 MiB sind, mit vollem Pfad nach `/root/a1.txt`. Schreibe alle `ERROR`-Zeilen aus `app.log` nach `/root/a1-fehler.txt`. |
| 2 | lab1 | Essential | 5 | Der Dienst `pruefung` startet nicht. Behebe den Fehler. Er soll laufen und beim Booten starten. |
| 3 | lab1 | Essential | 5 | Erstelle ein selbstsigniertes Zertifikat `/etc/ssl/certs/exam.crt` mit Schlüssel `/etc/ssl/private/exam.key` (RSA 2048, unverschlüsselt, 365 Tage, CN und SAN `exam.lab.local`). |
| 4 | lab1 | Essential | 5 | Lege in `/opt/repo` ein Git-Repository mit dem Branch `main` an. Committe eine Datei `app.txt`, lege den Branch `dev` an, committe dort `dev.txt` und führe `dev` in `main` zusammen. |
| 5 | lab1 | Operations | 6 | Setze `net.ipv4.ip_forward=1` und `vm.swappiness=15` dauerhaft in `/etc/sysctl.d/99-exam.conf`, sofort wirksam. |
| 6 | lab1 | Operations | 6 | `tom` soll jeden Tag um 23:45 Uhr `/usr/bin/date >> /home/tom/date.log` per cron ausführen. |
| 7 | lab1 | Operations | 7 | Starte einen Container `cache` aus `redis:alpine`, Port 6379 nur auf `127.0.0.1`, mit dem benannten Volume `redisdata` unter `/data`, der nach einem Neustart automatisch startet. |
| 8 | lab2 | Operations | 6 | Apache soll bei aktivem SELinux Inhalte aus `/exam/www` auf Port 80 ausliefern. |
| 9 | lab1 | Networking | 6 | Richte lab1 so ein, dass `lab2` ohne DNS auflösbar ist. Setze die Zeitzone auf `Europe/Berlin` und verwende `ptbtime1.ptb.de` als zusätzliche bevorzugte Zeitquelle. |
| 10 | lab2 | Networking | 6 | Lege eine dauerhafte Route nach `10.99.0.0/16` über `192.168.56.10` an. |
| 11 | lab1 | Networking | 7 | Verbiete per SSH die Anmeldung als root und erlaube nur `tom` und deinen Lab-Benutzer. |
| 12 | lab1 | Networking | 6 | nginx soll Anfragen für `exam.lab.local` auf Port 443 mit dem Zertifikat aus Aufgabe 3 annehmen und an `http://127.0.0.1:9000` weiterreichen. |
| 13 | lab1 | Storage | 8 | Erstelle aus `/dev/vdb` die VG `vgexam` und das LV `lvdata` mit 1 GiB, ext4, eingehängt unter `/data`. Vergrößere es danach samt Dateisystem auf 1,5 GiB. |
| 14 | lab1 | Storage | 6 | Lege auf `/dev/vdc` eine 1 GiB große Swap-Partition an und aktiviere sie über die UUID. |
| 15 | lab1 | Storage | 6 | Exportiere `/data` per NFS nur lesend für `192.168.56.0/24`. |
| 16 | lab1 | Users | 5 | Lege die Gruppe `exam` und den Benutzer `eva` an (UID 2500, Zusatzgruppe `exam`). Das Passwort läuft nach 45 Tagen ab, höchstens 1000 offene Dateien (hard und soft). |
| 17 | lab1 | Users | 5 | `/data/austausch` gehört `root:exam` mit Rechten `2770`. `tom` erhält per ACL Lesezugriff, auch auf künftige Dateien. |

Summe: 100 Punkte. Zum Schluss beide VMs neu starten und erst danach auswerten.
