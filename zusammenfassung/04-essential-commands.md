# Kapitel 4: Essential Commands (20 %)

Offizielle Kompetenzen:

1. [Grundlegende Git-Operationen](#1-git)
2. [Dienste erstellen, konfigurieren und Fehler beheben](#2-dienste-mit-systemd)
3. [Systemleistung und Dienste überwachen](#3-leistung-überwachen)
4. [Anwendungs- und dienstspezifische Grenzen bestimmen](#4-grenzen-constraints-von-anwendungen-und-diensten)
5. [Probleme mit Speicherplatz beheben](#5-speicherplatz)
6. [Mit SSL-Zertifikaten arbeiten](#6-ssltls-zertifikate)

Dazu kommen die [Shell-Grundlagen](#0-shell-grundlagen). Sie stehen nicht als eigener Punkt in der Liste, werden aber für fast jede Aufgabe gebraucht.

---

## 0. Shell-Grundlagen

**Wofür?** Dateien finden, Text filtern, Logs auswerten, Rechte setzen, Archive packen.

### Dateien finden

```bash
find /etc -type f -name '*.conf'                 # nach Name
find /var -type f -size +100M                    # größer als 100 MiB
find /home -user anna -mtime -7                  # in den letzten 7 Tagen geändert
find / -xdev -perm -4000 -type f 2>/dev/null     # SUID-Dateien, nur dieses Dateisystem
find /srv -type d -exec chmod 750 {} +           # Aktion auf alle Treffer
find /tmp -name '*.tmp' -mmin +60 -delete        # -delete immer ans Ende
```

`-mtime -7` heißt jünger, `+7` älter als 7 Tage. `-perm -4000` heißt: mindestens dieses Bit ist gesetzt.

### Text verarbeiten

```bash
grep -rin 'error' /var/log           # rekursiv, ohne Groß/Klein, mit Zeilennummer
grep -Ev '^\s*(#|$)' datei.conf      # Kommentare und Leerzeilen ausblenden
grep -c muster datei                 # Anzahl der Trefferzeilen
sed -i.bak 's/alt/neu/g' datei       # ersetzen, Sicherung in datei.bak
sed -n '10,20p' datei                # nur Zeilen 10 bis 20
awk -F: '$3>=1000 {print $1,$7}' /etc/passwd
cut -d: -f1 /etc/passwd | sort | uniq -c | sort -rn
tr 'a-z' 'A-Z' < datei
diff -u alt.conf neu.conf
```

### Umleitung und Pipes

| Syntax | Bedeutung |
|---|---|
| `> datei` / `>> datei` | stdout überschreiben / anhängen |
| `2> datei` | stderr |
| `> datei 2>&1` oder `&> datei` | beides. Bei der ersten Form ist die Reihenfolge wichtig. |
| `cmd \| tee -a datei` | anzeigen und anhängen |
| `cmd1 && cmd2` / `cmd1 \|\| cmd2` | bei Erfolg / bei Fehler |

`sudo echo x > /etc/datei` scheitert, weil die Umleitung ohne sudo läuft. Richtig: `echo x | sudo tee /etc/datei`.

### Rechte, Links, Archive

```bash
chmod 640 datei; chmod u+x,o-rwx skript; chown anna:dev datei
chmod 2770 /srv/team      # SGID: neue Dateien erben die Gruppe
chmod 1777 /srv/tausch    # Sticky Bit: nur der Eigentümer darf löschen
umask 027                 # neue Dateien 640, neue Verzeichnisse 750
ln quelle hardlink; ln -s /ziel/pfad symlink

tar -czf backup.tar.gz -C / etc            # gzip, mit relativen Pfaden
tar -cJf backup.tar.xz verzeichnis/        # xz
tar -tf backup.tar.gz                      # Inhalt anzeigen
tar -xf backup.tar.gz -C /ziel             # entpacken
rsync -aHAX --delete /quelle/ /ziel/       # spiegeln, mit ACLs und xattrs
```

Hardlinks teilen sich den Inode, funktionieren nur im selben Dateisystem und nicht für Verzeichnisse. Symlinks speichern einen Pfad und können ins Leere zeigen.

---

## 1. Git

**Was ist das?** Ein verteiltes Versionsverwaltungssystem. Jeder Klon enthält die vollständige Historie.

**Use Cases:** Konfigurationen unter `/etc` nachvollziehbar ändern, Skripte im Team pflegen, einen fehlerhaften Stand zurückholen.

**Kernidee:** Arbeitsverzeichnis → `git add` → Staging Area → `git commit` → lokales Repository → `git push` → Remote.

```bash
git config --global user.name  "Max Muster"
git config --global user.email "max@example.com"

git init projekt                     # neues Repository
git clone <url> [verzeichnis]
git status; git diff; git diff --staged
git add datei; git add -A
git commit -m "Nachricht"
git log --oneline --graph --all
git show <commit>

git switch -c feature                # Branch anlegen und wechseln (alt: checkout -b)
git switch main
git merge feature                    # feature in den aktuellen Branch holen
git branch -d feature                # gemergten Branch löschen

git remote add origin <url>; git remote -v
git push -u origin main
git fetch; git pull

git restore datei                    # Änderung im Arbeitsverzeichnis verwerfen
git restore --staged datei           # aus der Staging Area nehmen
git revert <commit>                  # Gegen-Commit, sicher bei geteilter Historie
git reset --hard <commit>            # Historie zurücksetzen, verwirft Änderungen
git stash; git stash pop
git tag -a v1.0 -m "Release 1.0"
```

**Merge-Konflikt lösen:** Datei öffnen, die Blöcke zwischen `<<<<<<<`, `=======` und `>>>>>>>` bereinigen, dann `git add datei` und `git commit`. Abbrechen mit `git merge --abort`.

**Stolperfallen**

- `.gitignore` wirkt nicht auf bereits verfolgte Dateien. Abhilfe: `git rm --cached datei`.
- `git reset --hard` löscht nicht committete Änderungen unwiderruflich.
- Leere Verzeichnisse werden nicht versioniert.

---

## 2. Dienste mit systemd

**Was ist das?** systemd ist PID 1 und verwaltet Dienste, Timer, Mounts und Sockets als *Units*.

**Use Cases:** eine eigene Anwendung beim Booten starten, nach Abstürzen automatisch neu starten, einen fehlerhaften Dienst untersuchen.

| Pfad | Inhalt |
|---|---|
| `/usr/lib/systemd/system/` | Units aus Paketen, nicht bearbeiten |
| `/etc/systemd/system/` | eigene Units und Anpassungen, haben Vorrang |
| `/run/systemd/system/` | Laufzeit-Units |

### Verwalten

```bash
systemctl status nginx
systemctl start|stop|restart|reload nginx
systemctl enable --now nginx          # beim Booten und sofort starten
systemctl disable --now nginx
systemctl mask nginx                  # Start vollständig verhindern
systemctl is-active nginx; systemctl is-enabled nginx
systemctl --failed
systemctl list-unit-files --type=service
systemctl cat nginx                   # wirksame Unit samt Drop-ins
systemctl edit nginx                  # Drop-in anlegen (override.conf)
systemctl daemon-reload               # nach manuellen Änderungen an Unit-Dateien
systemctl list-dependencies nginx
```

### Eigene Unit

`/etc/systemd/system/meineapp.service`:

```ini
[Unit]
Description=Meine Anwendung
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/meineapp
ExecStart=/opt/meineapp/run.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemd-analyze verify /etc/systemd/system/meineapp.service
systemctl daemon-reload
systemctl enable --now meineapp
```

| Direktive | Bedeutung |
|---|---|
| `Type=simple` | Der gestartete Prozess ist der Dienst (Standard) |
| `Type=oneshot` | Läuft einmal durch, oft mit `RemainAfterExit=yes` |
| `Type=forking` | Klassischer Daemon, der sich in den Hintergrund legt |
| `Requires=` / `Wants=` | harte / weiche Abhängigkeit |
| `After=` / `Before=` | nur Reihenfolge, keine Abhängigkeit |
| `Restart=` | `no`, `on-failure`, `always` |

### Fehlersuche

1. `systemctl status dienst`: Zustand, Exit-Code, letzte Logzeilen
2. `journalctl -xeu dienst`: ausführliches Log
3. Konfiguration mit dem Werkzeug des Dienstes testen: `nginx -t`, `sshd -t`, `apachectl configtest`, `named-checkconf`
4. Port belegt? `ss -tlnp`
5. Rechte, Pfade, SELinux: `ls -lZ`, `ausearch -m AVC -ts recent`

| Status | Häufige Ursache |
|---|---|
| `203/EXEC` | Programm fehlt, ist nicht ausführbar oder hat eine falsche Shebang-Zeile |
| `200/CHDIR` | `WorkingDirectory` existiert nicht |
| `217/USER` | Benutzer aus `User=` existiert nicht |
| `start-limit-hit` | zu viele Neustarts, danach `systemctl reset-failed dienst` |

**Stolperfallen**

- `ExecStart` braucht einen absoluten Pfad (oder einen Namen aus dem festen Suchpfad) und läuft nicht in einer Shell. Pipes und `&&` nur mit `/bin/bash -c '...'`.
- Um `ExecStart` in einem Drop-in zu ersetzen, zuerst mit einer leeren Zeile `ExecStart=` zurücksetzen.
- `enable` startet nicht, `start` aktiviert nicht dauerhaft.

---

## 3. Leistung überwachen

**Use Cases:** ein System ist langsam, ein Prozess beansprucht die CPU, der Speicher läuft voll.

| Ressource | Kommandos |
|---|---|
| Überblick | `uptime`, `top`, `htop`, `vmstat 1 5` |
| CPU | `ps aux --sort=-%cpu \| head`, `mpstat -P ALL 1`, `pidstat 1` |
| RAM | `free -h`, `ps aux --sort=-%mem \| head`, `vmstat` (Spalten `si`, `so`) |
| Platte | `iostat -xz 1`, `iotop`, `pidstat -d 1` |
| Netz | `ss -tunap`, `sar -n DEV 1`, `ip -s link` |
| Dienste | `systemd-cgtop`, `systemd-analyze blame` |
| Historie | `sar` aus dem Paket `sysstat` |

**Load Average** (`uptime`): laufende und wartende Prozesse im Mittel über 1, 5 und 15 Minuten. Auf Linux zählen auch Prozesse mit, die auf I/O warten. Mit `nproc` vergleichen: Load 4 ist bei 4 Kernen etwa Vollauslastung.

**`free -h`:** Entscheidend ist `available`, nicht `free`. Linux nutzt freien RAM als Cache und gibt ihn bei Bedarf wieder ab.

**`vmstat`:** Hohes `wa` deutet auf Warten auf die Platte, dauerhaft hohe `si`/`so` auf Speichermangel, hohes `r` auf zu wenig CPU.

### Logs

```bash
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b                # Fehler seit dem letzten Booten
journalctl -b -1                    # voriger Bootvorgang (braucht persistentes Journal)
journalctl -f                       # live mitlesen
journalctl -k                       # Kernel-Meldungen, wie dmesg
```

Persistentes Journal: `Storage=persistent` in `/etc/systemd/journald.conf` setzen, dann `systemctl restart systemd-journald`. Klassische Logs: `/var/log/syslog` (Debian/Ubuntu), `/var/log/messages` (RHEL).

---

## 4. Grenzen (Constraints) von Anwendungen und Diensten

**Worum geht es?** Herausfinden, welche Grenzen für einen Dienst gelten und ob er daran scheitert: offene Dateien, Prozesse, RAM, CPU, Ports, Abhängigkeiten.

**Use Cases:** „Too many open files“, ein Dienst wird vom OOM-Killer beendet, ein Dienst soll höchstens 512 MB RAM nutzen.

```bash
cat /proc/<pid>/limits                    # tatsächlich geltende Limits
prlimit --pid <pid>
prlimit --pid <pid> --nofile=4096:8192    # zur Laufzeit ändern
ls /proc/<pid>/fd | wc -l                 # aktuell offene Dateien
systemctl show nginx -p LimitNOFILE -p MemoryMax -p TasksMax -p CPUQuotaPerSecUSec
systemctl show nginx -p Requires -p After # Abhängigkeiten
journalctl -k | grep -iE 'oom|killed process'
ldd /usr/sbin/nginx                       # benötigte Bibliotheken
```

Grenzen setzen, per `systemctl edit dienst`:

```ini
[Service]
LimitNOFILE=65535
MemoryMax=512M
CPUQuota=50%
TasksMax=200
```

```bash
systemctl restart dienst
systemctl set-property dienst MemoryMax=512M   # wirkt sofort und dauerhaft
```

**Stolperfalle:** `/etc/security/limits.conf` gilt nur für PAM-Anmeldungen, **nicht** für systemd-Dienste. Benutzer-Limits stehen in [Kapitel 5](05-users-and-groups.md#3-ressourcenlimits).

---

## 5. Speicherplatz

**Use Cases:** „No space left on device“, Dienste starten nicht mehr, Logs wachsen unkontrolliert.

```bash
df -hT                                   # Belegung je Dateisystem
df -i                                    # Inodes
du -xsh /var/* 2>/dev/null | sort -h     # große Verzeichnisse, ein Dateisystem
du -xh --max-depth=2 /var | sort -h | tail
find / -xdev -type f -size +500M -exec ls -lh {} +
lsof +L1                                 # gelöschte, aber noch offene Dateien
```

| Symptom | Ursache | Lösung |
|---|---|---|
| `df` voll, `du` findet nichts | gelöschte Datei noch geöffnet | Dienst neu starten |
| `df` voll, `du` findet nichts | Daten unter einem Mountpoint verdeckt | `mount --bind / /mnt`, dann dort suchen |
| Platz frei, trotzdem Fehler | Inodes erschöpft (`df -i`) | viele kleine Dateien löschen |
| root kann schreiben, andere nicht | reservierte Blöcke bei ext4 (5 %) | `tune2fs -m 1 /dev/...` |

Aufräumen:

```bash
journalctl --disk-usage
journalctl --vacuum-size=200M            # oder --vacuum-time=7d
apt clean                                # Debian/Ubuntu
dnf clean all                            # RHEL
truncate -s 0 /var/log/gross.log         # leert eine noch geöffnete Datei
logrotate -d /etc/logrotate.conf         # Testlauf, -f erzwingt die Rotation
```

Beispiel `/etc/logrotate.d/meineapp`:

```text
/var/log/meineapp/*.log {
    weekly
    rotate 4
    compress
    missingok
    notifempty
}
```

---

## 6. SSL/TLS-Zertifikate

**Was ist das?** Ein X.509-Zertifikat verknüpft einen öffentlichen Schlüssel mit einer Identität und ist von einer CA (oder sich selbst) signiert.

**Use Cases:** HTTPS für einen Webserver, interne CA, Ablaufdatum prüfen, Fehler bei der Zertifikatskette finden.

**Ablauf:** privater Schlüssel (`.key`) → Antrag, CSR (`.csr`) → Signatur durch die CA → Zertifikat (`.crt`, `.pem`).

```bash
# Schlüssel und selbstsigniertes Zertifikat in einem Schritt
openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
  -keyout server.key -out server.crt \
  -subj "/C=DE/O=Example/CN=web.example.com" \
  -addext "subjectAltName=DNS:web.example.com,DNS:www.example.com"

# Schlüssel und CSR getrennt
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out server.key
openssl req -new -key server.key -out server.csr -subj "/CN=web.example.com" \
  -addext "subjectAltName=DNS:web.example.com"

# CSR mit eigener CA signieren, SAN aus dem CSR übernehmen (OpenSSL 3)
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 365 -copy_extensions copy -out server.crt

# Ansehen
openssl x509 -in server.crt -noout -text
openssl x509 -in server.crt -noout -subject -issuer -dates -ext subjectAltName
openssl req  -in server.csr -noout -text -verify
openssl x509 -in server.crt -noout -checkend 2592000   # läuft es in 30 Tagen ab?

# Prüfen
openssl verify -CAfile ca.crt server.crt
openssl s_client -connect host:443 -servername host </dev/null

# Gehört der Schlüssel zum Zertifikat? Beide Hashes müssen gleich sein
openssl x509 -in server.crt -noout -pubkey | sha256sum
openssl pkey -in server.key -pubout        | sha256sum
```

**Eigene CA systemweit vertrauen**

| System | Ablage | Kommando |
|---|---|---|
| Debian/Ubuntu | `/usr/local/share/ca-certificates/name.crt` (Endung `.crt` nötig) | `update-ca-certificates` |
| RHEL | `/etc/pki/ca-trust/source/anchors/` | `update-ca-trust` |

**Stolperfallen**

- Moderne Clients prüfen den Namen im SAN. Der CN allein reicht nicht.
- Private Schlüssel auf `600` setzen.
- `-nodes` lässt den Schlüssel unverschlüsselt. Sonst fragt der Webserver beim Start nach einem Passwort.
