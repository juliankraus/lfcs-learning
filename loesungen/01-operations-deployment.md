# Lösungen 1: Operations Deployment

[Übungen](../uebungen/01-operations-deployment.md) · [Zusammenfassung](../zusammenfassung/01-operations-deployment.md)

Oft gibt es mehrere richtige Wege. Entscheidend ist, dass die Prüfung am Ende stimmt.

## 1.1 Kernel-Parameter

```bash
sysctl -w vm.swappiness=20
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/90-lab.conf
sysctl --system
echo dummy > /etc/modules-load.d/dummy.conf
modprobe dummy
```

**Prüfen:** `sysctl vm.swappiness net.ipv4.ip_forward` und `lsmod | grep dummy`, nach einem Neustart erneut. `swappiness` steht dann wieder auf dem alten Wert.

## 1.2 Prozesse

```bash
ps -eo pid,%cpu,cmd --sort=-%cpu | head -3
pgrep -x sha1sum > /root/cpu.pid
renice -n 15 -p "$(cat /root/cpu.pid)"
kill "$(cat /root/cpu.pid)"
```

**Prüfen:** `ps -o ni= -p <pid>` vor dem Beenden, danach liefert `pgrep sha1sum` nichts.

## 1.3 cron

`crontab -e` als root:

```text
*/10 8-17 * * 1-5 /usr/bin/uptime >> /var/log/uptime.log
15 3 * * 0 /usr/bin/tar -czf /var/backups/etc-$(date +\%F).tar.gz -C / etc
```

```bash
echo root > /etc/cron.allow
```

Die Stunde `8-17` deckt 8:00 bis 17:59 ab. Das `%` muss maskiert werden.

**Prüfen:** `crontab -l`. Als normaler Benutzer muss `crontab -l` abgelehnt werden.

## 1.4 systemd-Timer

`/etc/systemd/system/report.service`:

```ini
[Unit]
Description=Plattenbericht

[Service]
Type=oneshot
ExecStart=/usr/bin/df -h
StandardOutput=truncate:/var/log/report.txt
```

`/etc/systemd/system/report.timer`:

```ini
[Unit]
Description=Plattenbericht täglich

[Timer]
OnCalendar=*-*-* 06:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now report.timer
systemctl start report.service
```

Alternative ohne `StandardOutput`: `ExecStart=/bin/bash -c 'df -h > /var/log/report.txt'`.

**Prüfen:** `systemctl list-timers report.timer` und `cat /var/log/report.txt`.

## 1.5 Pakete

```bash
# 1
dpkg -S /usr/bin/passwd              # lab1: passwd
rpm -qf /usr/bin/passwd              # lab2: passwd

# 2
apt install -y tree && dpkg -L tree
dnf install -y tree && rpm -ql tree

# 3: keine Ausgabe heißt unverändert
rpm -V openssh-server

# 4
apt-mark hold tree; apt-mark showhold; apt-mark unhold tree

# 5
dnf provides '*/semanage'            # policycoreutils-python-utils
```

## 1.6 Repository einbinden

```ini
[lab]
name=Lab Repository
baseurl=file:///srv/repo
enabled=0
gpgcheck=0
```

**Prüfen:** `dnf repolist all | grep lab` zeigt `disabled`. Für die Benutzung im Einzelfall dient `dnf --enablerepo=lab install <paket>`.

## 1.7 Kaputte fstab

systemd wartet etwa 90 Sekunden auf das Gerät und wechselt dann in den Emergency Mode. Dort als root anmelden.

Unter Ubuntu ist root oft gesperrt, dann im GRUB-Menü `e` drücken und `init=/bin/bash` an die `linux`-Zeile anhängen.

```bash
journalctl -xb | grep -i kaputt     # nur im Emergency Mode
mount -o remount,rw /
sed -i '\|/mnt/kaputt|d' /etc/fstab
findmnt --verify
sync
reboot                              # bei init=/bin/bash: exec /sbin/init
```

**Prüfen:** Nach dem Neustart zeigt `systemctl --failed` nichts. Mit der Option `nofail` hätte der Eintrag den Start nicht verhindert.

## 1.8 root-Passwort vergessen

1. Im GRUB-Menü den Eintrag wählen und `e` drücken.
2. An die Zeile mit `linux` anhängen: `rd.break`. Danach `Ctrl+X`.
3. In der Shell:

```bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel
exit
exit
```

Fragt `rd.break` nach einem root-Passwort, dieselbe Zeile stattdessen mit `init=/bin/bash` ergänzen:

```bash
mount -o remount,rw /
passwd root
touch /.autorelabel
exec /usr/lib/systemd/systemd
```

Das Neusetzen der Labels dauert einige Minuten, danach startet das System selbst neu.

**Prüfen:** Login auf der Konsole gelingt, `getenforce` meldet `Enforcing`.

## 1.9 libvirt

```bash
apt install -y qemu-kvm libvirt-daemon-system virtinst
systemctl enable --now libvirtd
qemu-img create -f qcow2 /var/lib/libvirt/images/mini.qcow2 1G
virsh net-start default; virsh net-autostart default   # meldet ggf., dass es schon läuft

virt-install --name mini --memory 512 --vcpus 1 \
  --disk /var/lib/libvirt/images/mini.qcow2 --import \
  --osinfo detect=on,require=off --noautoconsole
# ohne Hardware-Virtualisierung zusätzlich: --virt-type qemu

virsh autostart mini

virsh setmaxmem mini 768M --config
virsh setmem mini 768M --config
virsh destroy mini && virsh start mini
virsh dominfo mini

virsh destroy mini
virsh undefine mini --remove-all-storage
```

Die VM findet kein Betriebssystem, das ist hier gewollt. `virsh shutdown` wirkt deshalb nicht, weil niemand auf das ACPI-Signal reagiert.

**Prüfen:** `virsh dominfo mini` zeigt vor dem Löschen `Max memory: 786432 KiB` und `Autostart: enable`.

## 1.10 Container

```bash
apt install -y docker.io
mkdir -p /srv/html
echo 'Hallo LFCS' > /srv/html/index.html
docker run -d --name web -p 8080:80 \
  -v /srv/html:/usr/share/nginx/html:ro \
  --restart unless-stopped --memory 128m nginx:alpine

mkdir -p /root/lfcs-web && cd /root/lfcs-web
cp /srv/html/index.html .
cat > Dockerfile <<'DOCKER'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
DOCKER
docker build -t lfcs-web:1.0 .
docker run -d --name web2 -p 8081:80 lfcs-web:1.0
```

**Prüfen:** `curl localhost:8080` und `curl localhost:8081` geben `Hallo LFCS` aus. `docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.RestartPolicy.Name}}' web` zeigt `134217728 unless-stopped`. Außerdem muss `systemctl is-enabled docker` `enabled` melden.

## 1.11 SELinux

```bash
dnf install -y httpd policycoreutils-python-utils
mkdir /web; echo 'SELinux ok' > /web/index.html

sed -i 's/^Listen 80$/Listen 8899/' /etc/httpd/conf/httpd.conf
cat > /etc/httpd/conf.d/web.conf <<'CONF'
DocumentRoot "/web"
<Directory "/web">
    Require all granted
</Directory>
CONF

semanage port -a -t http_port_t -p tcp 8899
semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
restorecon -Rv /web
setsebool -P httpd_can_network_connect on

httpd -t
systemctl enable --now httpd
firewall-cmd --permanent --add-port=8899/tcp && firewall-cmd --reload
```

`conf.d/*.conf` wird am Ende von `httpd.conf` eingebunden, deshalb gewinnt der neue `DocumentRoot`.

**Prüfen:** `curl localhost:8899` gibt `SELinux ok` aus, `ls -dZ /web` zeigt `httpd_sys_content_t`, `getenforce` meldet `Enforcing`.
