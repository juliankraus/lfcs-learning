# Solutions 1: Operations Deployment

[Exercises](../exercises/01-operations-deployment.md) · [Summary](../summary/01-operations-deployment.md)

There are often several correct ways. What matters is that the check at the end succeeds.

## 1.1 Kernel parameters

[Back to the exercise](../exercises/01-operations-deployment.md#11-kernel-parameters-lab1-easy)

```bash
sysctl -w vm.swappiness=20
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/90-lab.conf
sysctl --system
echo dummy > /etc/modules-load.d/dummy.conf
modprobe dummy
```

**Check:** `sysctl vm.swappiness net.ipv4.ip_forward` and `lsmod | grep dummy`, and again after a reboot. `swappiness` is then back to its old value.

## 1.2 Processes

[Back to the exercise](../exercises/01-operations-deployment.md#12-processes-lab1-easy)

```bash
ps -eo pid,%cpu,cmd --sort=-%cpu | head -3
pgrep -x sha1sum > /root/cpu.pid
renice -n 15 -p "$(cat /root/cpu.pid)"
kill "$(cat /root/cpu.pid)"
```

**Check:** `ps -o ni= -p <pid>` before terminating it. Afterwards `pgrep sha1sum` returns nothing.

## 1.3 cron

[Back to the exercise](../exercises/01-operations-deployment.md#13-cron-lab1-medium)

`crontab -e` as root:

```text
*/10 8-17 * * 1-5 /usr/bin/uptime >> /var/log/uptime.log
15 3 * * 0 /usr/bin/tar -czf /var/backups/etc-$(date +\%F).tar.gz -C / etc
```

```bash
echo root > /etc/cron.allow
```

The hour `8-17` covers 8:00 to 17:59. The `%` must be escaped.

**Check:** `crontab -l`. As a normal user, `crontab -l` must be refused.

## 1.4 systemd timer

[Back to the exercise](../exercises/01-operations-deployment.md#14-systemd-timer-lab1-medium)

`/etc/systemd/system/report.service`:

```ini
[Unit]
Description=Disk report

[Service]
Type=oneshot
ExecStart=/usr/bin/df -h
StandardOutput=truncate:/var/log/report.txt
```

`/etc/systemd/system/report.timer`:

```ini
[Unit]
Description=Daily disk report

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

Alternative without `StandardOutput`: `ExecStart=/bin/bash -c 'df -h > /var/log/report.txt'`.

**Check:** `systemctl list-timers report.timer` and `cat /var/log/report.txt`.

## 1.5 Packages

[Back to the exercise](../exercises/01-operations-deployment.md#15-packages-lab1-and-lab2-easy)

```bash
# 1
dpkg -S /usr/bin/passwd              # lab1: passwd
rpm -qf /usr/bin/passwd              # lab2: passwd

# 2
apt install -y tree && dpkg -L tree
dnf install -y tree && rpm -ql tree

# 3: no output means unchanged
rpm -V openssh-server

# 4
apt-mark hold tree; apt-mark showhold; apt-mark unhold tree

# 5
dnf provides '*/semanage'            # policycoreutils-python-utils
```

## 1.6 Adding a repository

[Back to the exercise](../exercises/01-operations-deployment.md#16-adding-a-repository-lab2-medium)

```ini
[lab]
name=Lab Repository
baseurl=file:///srv/repo
enabled=0
gpgcheck=0
```

**Check:** `dnf repolist all | grep lab` shows `disabled`. To use it in individual cases, run `dnf --enablerepo=lab install <package>`.

## 1.7 Broken fstab

[Back to the exercise](../exercises/01-operations-deployment.md#17-broken-fstab-lab1-medium)

systemd waits about 90 seconds for the device and then switches to emergency mode. Log in there as root.

On Ubuntu, root is often locked. In that case press `e` in the GRUB menu and append `init=/bin/bash` to the `linux` line.

```bash
journalctl -xb | grep -i broken     # only in emergency mode
mount -o remount,rw /
sed -i '\|/mnt/broken|d' /etc/fstab
findmnt --verify
sync
reboot                              # with init=/bin/bash: exec /sbin/init
```

**Check:** after the reboot, `systemctl --failed` shows nothing. With the `nofail` option, the entry would not have prevented the boot.

## 1.8 Forgotten root password

[Back to the exercise](../exercises/01-operations-deployment.md#18-forgotten-root-password-lab2-hard)

1. Select the entry in the GRUB menu and press `e`.
2. Append `rd.break` to the line starting with `linux`. Then press `Ctrl+X`.
3. In the shell:

```bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel
exit
exit
```

If `rd.break` asks for a root password, append `init=/bin/bash` to the same line instead:

```bash
mount -o remount,rw /
passwd root
touch /.autorelabel
exec /usr/lib/systemd/systemd
```

Relabeling takes a few minutes, then the system reboots by itself.

**Check:** logging in on the console works, `getenforce` reports `Enforcing`.

## 1.9 libvirt

[Back to the exercise](../exercises/01-operations-deployment.md#19-libvirt-lab1-medium)

```bash
apt install -y qemu-kvm libvirt-daemon-system virtinst
systemctl enable --now libvirtd
qemu-img create -f qcow2 /var/lib/libvirt/images/mini.qcow2 1G
virsh net-start default; virsh net-autostart default   # may report that it is already running

virt-install --name mini --memory 512 --vcpus 1 \
  --disk /var/lib/libvirt/images/mini.qcow2 --import \
  --osinfo detect=on,require=off --noautoconsole
# without hardware virtualization, also add: --virt-type qemu

virsh autostart mini

virsh setmaxmem mini 768M --config
virsh setmem mini 768M --config
virsh destroy mini && virsh start mini
virsh dominfo mini

virsh destroy mini
virsh undefine mini --remove-all-storage
```

The VM finds no operating system, which is intended here. `virsh shutdown` therefore has no effect, because nothing reacts to the ACPI signal.

**Check:** before deletion, `virsh dominfo mini` shows `Max memory: 786432 KiB` and `Autostart: enable`.

## 1.10 Containers

[Back to the exercise](../exercises/01-operations-deployment.md#110-containers-lab1-medium)

```bash
apt install -y docker.io
mkdir -p /srv/html
echo 'Hello LFCS' > /srv/html/index.html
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

**Check:** `curl localhost:8080` and `curl localhost:8081` output `Hello LFCS`. `docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.RestartPolicy.Name}}' web` shows `134217728 unless-stopped`. In addition, `systemctl is-enabled docker` must report `enabled`.

## 1.11 SELinux

[Back to the exercise](../exercises/01-operations-deployment.md#111-selinux-lab2-hard)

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

`conf.d/*.conf` is included at the end of `httpd.conf`, so the new `DocumentRoot` wins.

**Check:** `curl localhost:8899` outputs `SELinux ok`, `ls -dZ /web` shows `httpd_sys_content_t`, `getenforce` reports `Enforcing`.
