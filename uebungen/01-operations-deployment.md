# Übungen 1: Operations Deployment

[Zusammenfassung](../zusammenfassung/01-operations-deployment.md) · [Lösungen](../loesungen/01-operations-deployment.md)

Vor den Aufgaben 1.7 und 1.8 einen VM-Snapshot anlegen.

## 1.1 Kernel-Parameter (lab1, leicht)

1. Setze `vm.swappiness` nur für den laufenden Betrieb auf `20`.
2. Schalte die IPv4-Weiterleitung dauerhaft ein. Verwende dafür die Datei `/etc/sysctl.d/90-lab.conf`.
3. Sorge dafür, dass das Kernelmodul `dummy` bei jedem Start geladen wird.

## 1.2 Prozesse (lab1, leicht)

Vorbereitung:

```bash
sha1sum /dev/zero &
```

1. Finde den Prozess mit der höchsten CPU-Last und schreibe seine PID in `/root/cpu.pid`.
2. Setze seinen Nice-Wert auf `15`.
3. Beende ihn sauber und prüfe, dass er weg ist.

## 1.3 cron (lab1, mittel)

1. Der Benutzer `root` soll montags bis freitags alle 10 Minuten zwischen 8:00 und 17:59 Uhr die Ausgabe von `uptime` an `/var/log/uptime.log` anhängen.
2. Jeden Sonntag um 03:15 Uhr soll `/etc` nach `/var/backups/etc-JJJJ-MM-TT.tar.gz` gesichert werden.
3. Nur `root` darf `crontab` benutzen.

## 1.4 systemd-Timer (lab1, mittel)

Erstelle einen Timer `report.timer`, der täglich um 06:00 Uhr `df -h` ausführt und das Ergebnis in `/var/log/report.txt` schreibt. Verpasste Läufe sollen nachgeholt werden. Der Timer muss Neustarts überleben.

## 1.5 Pakete (lab1 und lab2, leicht)

1. Aus welchem Paket stammt `/usr/bin/passwd`? Löse das auf beiden Systemen.
2. Installiere `tree` und liste alle Dateien des Pakets auf.
3. Prüfe auf lab2, ob Dateien des Pakets `openssh-server` verändert wurden.
4. Verhindere auf lab1, dass `tree` aktualisiert wird, und hebe die Sperre danach auf.
5. Finde auf lab2 heraus, welches Paket das Kommando `semanage` liefert.

## 1.6 Repository einbinden (lab2, mittel)

Richte in `/etc/yum.repos.d/lab.repo` ein Repository mit der ID `lab` ein. Die Pakete liegen unter `file:///srv/repo`, die Signaturprüfung ist aus. Das Repository soll angelegt, aber **deaktiviert** sein.

## 1.7 Kaputte fstab (lab1, mittel)

Vorbereitung:

```bash
cp /etc/fstab /root/fstab.bak
echo 'UUID=00000000-0000-0000-0000-000000000000 /mnt/kaputt ext4 defaults 0 2' >> /etc/fstab
reboot
```

Das System startet nicht mehr normal. Repariere es über die VM-Konsole, ohne den Snapshot zu benutzen.

## 1.8 root-Passwort vergessen (lab2, schwer)

Setze das root-Passwort über den Bootloader zurück, ohne das alte Passwort zu verwenden. SELinux muss danach weiter auf `Enforcing` stehen, und der Login muss funktionieren.

## 1.9 libvirt (lab1, mittel)

Falls die VM keine verschachtelte Virtualisierung unterstützt, läuft die Aufgabe langsamer mit reiner Emulation.

1. Installiere die nötigen Pakete.
2. Erzeuge ein qcow2-Image `/var/lib/libvirt/images/mini.qcow2` mit 1 GiB.
3. Erstelle damit eine VM `mini` mit 512 MiB RAM und einer vCPU, ohne ein Betriebssystem zu installieren.
4. Die VM soll beim Start des Hosts automatisch starten.
5. Erhöhe den RAM dauerhaft auf 768 MiB.
6. Entferne die VM samt Image.

## 1.10 Container (lab1, mittel)

1. Starte einen Container `web` aus `nginx:alpine`. Port 8080 des Hosts soll auf Port 80 zeigen, `/srv/html` nur lesend als Webverzeichnis dienen. Der Container soll nach einem Neustart des Hosts wieder laufen und höchstens 128 MB RAM nutzen.
2. Die Startseite soll `Hallo LFCS` ausgeben.
3. Baue ein eigenes Image `lfcs-web:1.0`, das die Startseite fest enthält, und starte es auf Port 8081.

## 1.11 SELinux (lab2, schwer)

Installiere Apache (`httpd`) und richte ihn so ein, dass er bei aktivem SELinux:

1. auf Port `8899` lauscht,
2. seine Inhalte aus `/web` ausliefert,
3. Netzwerkverbindungen zu anderen Servern aufbauen darf.

Alles muss einen Neustart überleben. `setenforce 0` ist nicht erlaubt.
