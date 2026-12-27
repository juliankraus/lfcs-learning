# Lösungen 4: Essential Commands

[Übungen](../uebungen/04-essential-commands.md) · [Zusammenfassung](../zusammenfassung/04-essential-commands.md)

## 4.1 Dateien finden

```bash
find /usr -type f -size +20M > /root/gross.txt
find /usr -type f -perm -4000 > /root/suid.txt
mkdir -p /root/conf
find /etc -maxdepth 1 -type f -name '*.conf' -exec cp -p -t /root/conf {} +
```

**Prüfen:** `ls -l $(head -1 /root/suid.txt)` zeigt ein `s` in den Rechten.

## 4.2 Text verarbeiten

```bash
awk -F: '$3 >= 1000 {print $1}' /etc/passwd | sort
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn
cp /etc/ssh/sshd_config /root/sshd_test
sed -i.orig 's/yes/no/g' /root/sshd_test
```

`nobody` erscheint ebenfalls, weil es UID 65534 hat. Mit `$3 >= 1000 && $3 < 65534` fällt es weg.

**Prüfen:** `diff /root/sshd_test.orig /root/sshd_test`.

## 4.3 Rechte und Links

```bash
groupadd team
mkdir /srv/team
chown root:team /srv/team
chmod 3770 /srv/team          # 2 = SGID, 1 = Sticky Bit

ln /root/gross.txt /root/hart
ln -s /root/gross.txt /root/weich
```

Nach dem Löschen des Originals liefert der Hardlink weiter den Inhalt, denn die Daten verschwinden erst mit dem letzten Link. Der Symlink zeigt ins Leere.

**Prüfen:** `ls -ld /srv/team` zeigt `drwxrws--T`.

## 4.4 Archive

```bash
tar -cJf /root/etc.tar.xz -C / etc
mkdir -p /tmp/restore
tar -xf /root/etc.tar.xz -C /tmp/restore etc/hostname
```

**Prüfen:** `cat /tmp/restore/etc/hostname`.

## 4.5 Git

```bash
git config --global user.name "Lab"; git config --global user.email "lab@example.com"
git init -b main /root/projekt && cd /root/projekt
echo 'Version 1' > README.md
git add README.md && git commit -m 'Erste Version'

git switch -c feature
echo 'Version 2 feature' > README.md && git commit -am 'Feature'

git switch main
echo 'Version 2 main' > README.md && git commit -am 'Main'

git merge feature                      # meldet einen Konflikt
echo 'Version 2' > README.md
git add README.md && git commit -m 'Merge feature'

echo '*.log' > .gitignore
git add .gitignore && git commit -m 'Logs ignorieren'

git revert --no-edit HEAD
```

**Prüfen:** `git log --oneline --graph` zeigt den Merge, `git status` ist sauber.

## 4.6 Eigener Dienst

```bash
cat > /usr/local/bin/tick.sh <<'SCRIPT'
#!/bin/bash
while true; do date; sleep 5; done
SCRIPT
chmod 755 /usr/local/bin/tick.sh

cat > /etc/systemd/system/tick.service <<'UNIT'
[Unit]
Description=Tick

[Service]
User=nobody
ExecStart=/usr/local/bin/tick.sh
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now tick
```

**Prüfen:** `journalctl -u tick -f`. Dann `systemctl kill -s SIGKILL tick`, nach 3 Sekunden läuft der Dienst wieder.

systemd warnt bei `User=nobody`, weil sich mehrere Dienste dieses Konto teilen können. Im echten Betrieb ein eigenes Systemkonto oder `DynamicUser=yes` verwenden.

## 4.7 Defekter Dienst

`systemctl status kaputt` zeigt `217/USER`: Der Benutzer fehlt. Nach der Korrektur folgt `203/EXEC`: Das Skript ist nicht ausführbar.

```bash
sed -i 's/^User=.*/User=nobody/' /etc/systemd/system/kaputt.service
chmod 755 /opt/kaputt/start.sh
systemctl daemon-reload
systemctl enable --now kaputt
```

Dauerhaft heißt auch `enable`, das fehlte ebenfalls.

**Prüfen:** `systemctl is-active kaputt` und `systemctl is-enabled kaputt`.

## 4.8 Dienst begrenzen

`systemctl edit tick`:

```ini
[Service]
MemoryMax=64M
CPUQuota=20%
LimitNOFILE=1024
```

```bash
systemctl restart tick
systemctl show tick -p MemoryMax -p CPUQuotaPerSecUSec -p LimitNOFILE
grep 'open files' /proc/$(systemctl show tick -p MainPID --value)/limits
systemctl cat tick
```

**Prüfen:** `MemoryMax=67108864`, `CPUQuotaPerSecUSec=200ms`, `LimitNOFILE=1024`.

## 4.9 Volle Platte

```bash
lsof +L1 /mnt/voll           # tail hält die gelöschte Datei offen
kill <pid>                   # PID aus der Ausgabe
df -h /mnt/voll
```

Der Platz wird erst frei, wenn kein Prozess die Datei mehr geöffnet hat. Bei einem echten Dienst genügt meist `systemctl restart` oder `reload`.

Aufräumen: `umount /mnt/voll; rm /root/voll.img`

## 4.10 Leistung und Logs

```bash
journalctl -p err -b
mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\nSystemMaxUse=200M\n' > /etc/systemd/journald.conf.d/lab.conf
systemctl restart systemd-journald
journalctl --disk-usage
```

| Engpass | Anzeichen in `vmstat 1` |
|---|---|
| CPU | `r` dauerhaft über der Zahl der Kerne, `id` nahe 0 |
| RAM | `si` und `so` dauerhaft über 0 |
| Platte | `wa` hoch, `b` über 0 |

**Prüfen:** `/var/log/journal` existiert.

## 4.11 Zertifikate

```bash
mkdir -p /root/ca && cd /root/ca

openssl req -x509 -newkey rsa:4096 -nodes -days 3650 \
  -keyout ca.key -out ca.crt -subj '/CN=Lab CA'

openssl req -new -newkey rsa:2048 -nodes -keyout web.key -out web.csr \
  -subj '/CN=web.lab.local' \
  -addext 'subjectAltName=DNS:web.lab.local,DNS:www.lab.local'

openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 365 -copy_extensions copy -out web.crt

openssl verify -CAfile ca.crt web.crt
openssl x509 -in web.crt -noout -dates -ext subjectAltName
openssl x509 -in web.crt -noout -pubkey | sha256sum
openssl pkey -in web.key -pubout | sha256sum

cp ca.crt /usr/local/share/ca-certificates/lab-ca.crt
update-ca-certificates
```

Ohne `-copy_extensions copy` fehlen die SANs im Zertifikat. Bei älteren OpenSSL-Versionen dient stattdessen `-extfile <(echo 'subjectAltName=DNS:web.lab.local,DNS:www.lab.local')`.

**Prüfen:** `openssl verify web.crt` meldet auch ohne `-CAfile` `OK`, die beiden Hashes sind gleich.
