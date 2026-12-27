# Übungen 4: Essential Commands

[Zusammenfassung](../zusammenfassung/04-essential-commands.md) · [Lösungen](../loesungen/04-essential-commands.md)

Alle Aufgaben laufen auf lab1, sofern nichts anderes angegeben ist.

## 4.1 Dateien finden (leicht)

1. Schreibe alle regulären Dateien unter `/usr`, die größer als 20 MiB sind, in `/root/gross.txt`.
2. Schreibe alle Dateien mit gesetztem SUID-Bit unter `/usr` in `/root/suid.txt`.
3. Kopiere alle `.conf`-Dateien, die direkt in `/etc` liegen, nach `/root/conf/`. Rechte und Zeitstempel bleiben erhalten.

## 4.2 Text verarbeiten (mittel)

1. Gib die Namen aller Benutzer mit einer UID ab 1000 aus, alphabetisch sortiert.
2. Zeige `/etc/ssh/sshd_config` ohne Kommentare und Leerzeilen.
3. Zähle, wie viele Benutzer welche Login-Shell haben, häufigste zuerst.
4. Kopiere `/etc/ssh/sshd_config` nach `/root/sshd_test` und ersetze dort jedes `yes` durch `no`. Eine Sicherung soll `/root/sshd_test.orig` heißen.

## 4.3 Rechte und Links (leicht)

1. Lege `/srv/team` an. Nur Mitglieder der Gruppe `team` haben Zugriff, neue Dateien gehören automatisch dieser Gruppe, und niemand darf fremde Dateien löschen.
2. Lege einen Hardlink und einen Symlink auf `/root/gross.txt` an. Was passiert, wenn du das Original löschst?

## 4.4 Archive (leicht)

1. Sichere `/etc` nach `/root/etc.tar.xz`, mit Pfaden relativ zu `/`.
2. Stelle daraus nur `etc/hostname` unter `/tmp/restore` wieder her.

## 4.5 Git (mittel)

1. Lege in `/root/projekt` ein Repository mit dem Branch `main` an. Füge `README.md` mit dem Inhalt `Version 1` hinzu und committe sie.
2. Erstelle den Branch `feature`, ändere die Zeile zu `Version 2 feature` und committe.
3. Ändere auf `main` dieselbe Zeile zu `Version 2 main` und committe.
4. Führe `feature` in `main` zusammen und löse den Konflikt zu `Version 2`.
5. Dateien mit der Endung `.log` sollen nie versioniert werden.
6. Mache den Commit aus Schritt 5 mit einem neuen Commit rückgängig.

## 4.6 Eigener Dienst (mittel)

Erstelle den Dienst `tick.service`, der `/usr/local/bin/tick.sh` ausführt. Das Skript schreibt alle 5 Sekunden das Datum auf die Standardausgabe. Der Dienst läuft als Benutzer `nobody`, startet 3 Sekunden nach einem Absturz neu und startet beim Booten.

## 4.7 Defekter Dienst (mittel)

Vorbereitung:

```bash
cat > /etc/systemd/system/kaputt.service <<'EOT'
[Unit]
Description=Defekter Dienst

[Service]
User=gibtsnicht
WorkingDirectory=/opt/kaputt
ExecStart=/opt/kaputt/start.sh

[Install]
WantedBy=multi-user.target
EOT
mkdir -p /opt/kaputt
printf '#!/bin/bash\nexec sleep infinity\n' > /opt/kaputt/start.sh
systemctl daemon-reload; systemctl start kaputt
```

Finde alle Fehler. Der Dienst soll als `nobody` dauerhaft laufen.

## 4.8 Dienst begrenzen (mittel)

Begrenze `tick.service` aus 4.6 auf 64 MB RAM, 20 % einer CPU und 1024 offene Dateien, ohne die ursprüngliche Unit-Datei zu verändern. Weise nach, dass die Grenzen am laufenden Prozess gelten.

## 4.9 Volle Platte (mittel)

Vorbereitung:

```bash
mkdir -p /mnt/voll
truncate -s 200M /root/voll.img && mkfs.ext4 -q /root/voll.img
mount -o loop /root/voll.img /mnt/voll
dd if=/dev/zero of=/mnt/voll/app.log bs=1M count=120
tail -f /mnt/voll/app.log > /dev/null &
rm /mnt/voll/app.log
```

`df` zeigt weiterhin über 120 MB als belegt, `du` findet nichts. Finde die Ursache und gib den Platz frei.

## 4.10 Leistung und Logs (leicht)

1. Zeige alle Meldungen ab Priorität `err` seit dem letzten Start.
2. Mache das Journal dauerhaft und begrenze es auf 200 MB.
3. Woran erkennst du mit `vmstat`, ob ein System an CPU, RAM oder Platte leidet?

## 4.11 Zertifikate (schwer)

1. Erstelle in `/root/ca` eine eigene CA mit dem CN `Lab CA`, gültig für 10 Jahre.
2. Erstelle einen Schlüssel und einen CSR für `web.lab.local` mit den SANs `web.lab.local` und `www.lab.local`.
3. Signiere den CSR mit der CA für 365 Tage. Die SANs müssen im Zertifikat stehen.
4. Prüfe Kette, Laufzeit und ob Schlüssel und Zertifikat zusammengehören.
5. Lass lab1 der CA systemweit vertrauen.
