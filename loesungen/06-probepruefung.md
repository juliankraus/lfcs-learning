# Lösungen zur Probeprüfung

[Aufgaben](../uebungen/06-probepruefung.md)

Nach dem Neustart auswerten. Punkte gibt es nur, wenn die Prüfung in der jeweiligen Lösung stimmt.

## Aufgabe 1

```bash
find /opt/daten -type f -size +2M > /root/a1.txt
grep ERROR /opt/daten/app.log > /root/a1-fehler.txt
```

**Prüfen:** `a1.txt` enthält `f3.bin`, `f4.bin` und `f5.bin`, `a1-fehler.txt` zwei Zeilen. `f2.bin` ist genau 2 MiB groß und zählt nicht.

## Aufgabe 2

`systemctl status pruefung` zeigt `203/EXEC`. Ursache ist die falsche Shebang-Zeile `#!/bin/bsh`.

```bash
sed -i '1s|.*|#!/bin/bash|' /usr/local/bin/pruefung.sh
systemctl enable --now pruefung
```

**Prüfen:** `systemctl is-active pruefung; systemctl is-enabled pruefung`

## Aufgabe 3

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /etc/ssl/private/exam.key -out /etc/ssl/certs/exam.crt \
  -subj '/CN=exam.lab.local' -addext 'subjectAltName=DNS:exam.lab.local'
chmod 600 /etc/ssl/private/exam.key
```

**Prüfen:** `openssl x509 -in /etc/ssl/certs/exam.crt -noout -subject -dates -ext subjectAltName`

## Aufgabe 4

```bash
git config --global user.name Lab; git config --global user.email lab@example.com
git init -b main /opt/repo && cd /opt/repo
echo app > app.txt; git add app.txt; git commit -m app
git switch -c dev
echo dev > dev.txt; git add dev.txt; git commit -m dev
git switch main
git merge dev
```

**Prüfen:** `git branch --show-current` meldet `main`, `git ls-files` zeigt beide Dateien.

## Aufgabe 5

```bash
printf 'net.ipv4.ip_forward = 1\nvm.swappiness = 15\n' > /etc/sysctl.d/99-exam.conf
sysctl --system
```

**Prüfen:** `sysctl net.ipv4.ip_forward vm.swappiness`

## Aufgabe 6

`crontab -u tom -e`:

```text
45 23 * * * /usr/bin/date >> /home/tom/date.log
```

**Prüfen:** `crontab -u tom -l`

## Aufgabe 7

```bash
docker volume create redisdata
docker run -d --name cache -p 127.0.0.1:6379:6379 \
  -v redisdata:/data --restart unless-stopped redis:alpine
systemctl enable docker
```

**Prüfen:** `docker exec cache redis-cli ping` antwortet `PONG`, `ss -tln | grep 6379` zeigt nur `127.0.0.1`.

## Aufgabe 8

```bash
dnf install -y httpd policycoreutils-python-utils
mkdir -p /exam/www; echo exam > /exam/www/index.html
cat > /etc/httpd/conf.d/exam.conf <<'CONF'
DocumentRoot "/exam/www"
<Directory "/exam/www">
    Require all granted
</Directory>
CONF
semanage fcontext -a -t httpd_sys_content_t '/exam/www(/.*)?'
restorecon -Rv /exam
systemctl enable --now httpd
firewall-cmd --permanent --add-service=http && firewall-cmd --reload
```

**Prüfen:** `curl localhost` gibt `exam` aus, `getenforce` meldet `Enforcing`.

## Aufgabe 9

```bash
echo '192.168.56.11 lab2' >> /etc/hosts
timedatectl set-timezone Europe/Berlin
echo 'server ptbtime1.ptb.de iburst prefer' > /etc/chrony/conf.d/exam.conf
systemctl restart chrony; systemctl enable chrony
```

**Prüfen:** `getent hosts lab2`, `timedatectl`, `chronyc sources`

## Aufgabe 10

```bash
nmcli con show                                        # Verbindungsname ermitteln
nmcli con mod <name> +ipv4.routes "10.99.0.0/16 192.168.56.10"
nmcli con up <name>
```

**Prüfen:** `ip route get 10.99.1.1`

## Aufgabe 11

`/etc/ssh/sshd_config.d/10-exam.conf` (`<lab-benutzer>` ersetzen, sonst sperrst du dich aus):

```text
PermitRootLogin no
AllowUsers tom <lab-benutzer>
```

```bash
sshd -t && systemctl restart ssh
```

**Prüfen:** `sshd -T | grep -Ei 'permitrootlogin|allowusers'`

## Aufgabe 12

`/etc/nginx/conf.d/exam.conf`:

```nginx
server {
    listen 443 ssl;
    server_name exam.lab.local;
    ssl_certificate     /etc/ssl/certs/exam.crt;
    ssl_certificate_key /etc/ssl/private/exam.key;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
    }
}
```

```bash
nginx -t && systemctl reload nginx
systemctl enable nginx
```

**Prüfen:** `python3 -m http.server 9000 &` starten, dann `curl -k --resolve exam.lab.local:443:127.0.0.1 https://exam.lab.local/`. Ohne laufendes Backend wäre `502` die richtige Antwort.

## Aufgabe 13

```bash
pvcreate /dev/vdb
vgcreate vgexam /dev/vdb
lvcreate -n lvdata -L 1G vgexam
mkfs.ext4 /dev/vgexam/lvdata
mkdir -p /data
echo '/dev/vgexam/lvdata /data ext4 defaults 0 2' >> /etc/fstab
systemctl daemon-reload; mount -a
lvextend -r -L 1.5G /dev/vgexam/lvdata
```

**Prüfen:** `df -h /data` und `lvs`

## Aufgabe 14

```bash
parted -s /dev/vdc mklabel gpt mkpart swap linux-swap 1MiB 1025MiB
partprobe /dev/vdc
mkswap /dev/vdc1
echo "UUID=$(blkid -s UUID -o value /dev/vdc1) none swap sw 0 0" >> /etc/fstab
swapon -a
```

**Prüfen:** `swapon --show`

## Aufgabe 15

```bash
apt install -y nfs-kernel-server
echo '/data 192.168.56.0/24(ro,sync,no_subtree_check)' >> /etc/exports
exportfs -rav
systemctl enable --now nfs-server
```

**Prüfen:** `exportfs -v`

## Aufgabe 16

```bash
groupadd exam
useradd -m -s /bin/bash -u 2500 -G exam eva
passwd eva
chage -M 45 eva
echo 'eva - nofile 1000' > /etc/security/limits.d/eva.conf
```

**Prüfen:** `id eva`, `chage -l eva`, `su - eva -c 'ulimit -Sn; ulimit -Hn'`

## Aufgabe 17

```bash
mkdir -p /data/austausch
chown root:exam /data/austausch
chmod 2770 /data/austausch
setfacl -m u:tom:rx /data/austausch
setfacl -d -m u:tom:rX /data/austausch
```

**Prüfen:** Als `eva` eine Datei anlegen und als `tom` lesen. `getfacl /data/austausch` zeigt `default:user:tom:r-x`.

## Auswertung

| Punkte | Empfehlung |
|---|---|
| ab 85 | Bereit. Simulator bei killer.sh als letzte Kontrolle nutzen. |
| 67 bis 84 | Bestanden, aber knapp. Schwache Domänen wiederholen. |
| unter 67 | Übungen der schwachen Domänen noch einmal ohne Lösungen durchgehen. |
