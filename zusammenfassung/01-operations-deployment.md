# Kapitel 1: Operations Deployment (25 %)

Offizielle Kompetenzen:

1. [Kernel-Parameter setzen, dauerhaft und temporär](#1-kernel-parameter)
2. [Prozesse und Dienste untersuchen und reparieren](#2-prozesse-und-dienste)
3. [Jobs planen und verwalten](#3-geplante-jobs)
4. [Software-Pakete und Repositories verwalten](#4-pakete-und-repositories)
5. [Wiederherstellung nach Hardware-, System- und Dateisystemfehlern](#5-wiederherstellung)
6. [Virtuelle Maschinen mit libvirt](#6-libvirt)
7. [Container-Engines und Container](#7-container)
8. [Mandatory Access Control mit SELinux](#8-selinux)

---

## 1. Kernel-Parameter

**Was ist das?** Zur Laufzeit änderbare Einstellungen des Kernels, sichtbar unter `/proc/sys`. Punkte im Namen entsprechen Schrägstrichen: `net.ipv4.ip_forward` ist `/proc/sys/net/ipv4/ip_forward`.

**Use Cases:** Routing einschalten, Auslagerung steuern, mehr offene Dateien erlauben, IPv6 abschalten.

```bash
sysctl -a | grep swappiness
sysctl vm.swappiness
sysctl -w vm.swappiness=10                              # temporär

echo 'vm.swappiness = 10' > /etc/sysctl.d/99-lab.conf   # dauerhaft
sysctl --system                                         # alle Dateien laden
sysctl -p /etc/sysctl.d/99-lab.conf                     # nur diese Datei
```

### Boot-Parameter und Module

```bash
cat /proc/cmdline                                       # aktuelle Boot-Parameter
# /etc/default/grub: GRUB_CMDLINE_LINUX="..." ändern, danach:
update-grub                                             # Debian/Ubuntu
grub2-mkconfig -o /boot/grub2/grub.cfg                  # RHEL
grubby --update-kernel=ALL --args="quiet"               # RHEL, einfacher

lsmod; modinfo br_netfilter
modprobe br_netfilter; modprobe -r br_netfilter
echo br_netfilter > /etc/modules-load.d/br.conf         # beim Booten laden
echo 'blacklist pcspkr' > /etc/modprobe.d/pcspkr.conf   # automatisches Laden verhindern
```

**Stolperfallen**

- `sysctl -w` überlebt keinen Neustart.
- `sysctl -p` ohne Datei liest nur `/etc/sysctl.conf`. Mit `--system` werden alle Verzeichnisse gelesen.
- Dateien werden nach Namen sortiert geladen, die letzte gewinnt.
- RHEL 9: Bei BLS-Einträgen `grubby` verwenden, weil `grub2-mkconfig` allein die vorhandenen Einträge nicht immer aktualisiert.

---

## 2. Prozesse und Dienste

**Use Cases:** hängenden Prozess beenden, Zombie erklären, wichtige Aufgabe bevorzugen, Dienst nach Absturz untersuchen.

```bash
ps aux; ps -ef --forest; pstree -p
ps -eo pid,ppid,user,stat,ni,%cpu,%mem,cmd --sort=-%cpu | head
pgrep -af nginx; pidof sshd
kill <pid>                   # SIGTERM: sauber beenden
kill -9 <pid>                # SIGKILL: letzter Ausweg
kill -HUP <pid>              # viele Dienste laden damit ihre Konfiguration neu
pkill -u anna; killall firefox

nice -n 10 ./skript.sh       # mit geringerer Priorität starten
renice -n -5 -p <pid>        # -20 höchste, 19 niedrigste Priorität
ionice -c3 -p <pid>          # I/O nur im Leerlauf

cmd & ; jobs; fg %1; bg %1; nohup cmd &

strace -p <pid>              # Systemaufrufe beobachten
lsof -p <pid>; lsof -i :80   # offene Dateien, wer nutzt Port 80?
```

| `STAT` | Zustand |
|---|---|
| `R` | läuft oder ist bereit |
| `S` | schläft, unterbrechbar |
| `D` | wartet auf I/O, reagiert nicht auf Signale |
| `T` | angehalten |
| `Z` | Zombie: beendet, aber vom Elternprozess nicht abgeholt |

Ein Zombie lässt sich nicht beenden. Der **Elternprozess** muss ihn abholen oder selbst beendet werden.

systemd-Units und Fehlersuche bei Diensten stehen in [Kapitel 4](04-essential-commands.md#2-dienste-mit-systemd).

---

## 3. Geplante Jobs

| Werkzeug | Geeignet für |
|---|---|
| cron | regelmäßige Aufgaben |
| anacron | tägliche Aufgaben auf Rechnern, die nicht durchlaufen |
| at | einmalige Aufgaben |
| systemd-Timer | regelmäßige Aufgaben mit Logs, Abhängigkeiten und Nachholen |

### cron

```text
┌ Minute (0-59)
│ ┌ Stunde (0-23)
│ │ ┌ Tag des Monats (1-31)
│ │ │ ┌ Monat (1-12)
│ │ │ │ ┌ Wochentag (0-7, 0 und 7 = Sonntag)
* * * * *  kommando
```

| Ausdruck | Bedeutung |
|---|---|
| `*/15 * * * *` | alle 15 Minuten |
| `30 2 * * 1-5` | Montag bis Freitag um 02:30 |
| `0 0 1 * *` | am Monatsersten um Mitternacht |
| `@reboot`, `@daily` | beim Start, täglich |

```bash
crontab -e; crontab -l; crontab -u anna -e
ls /etc/cron.d /etc/cron.daily
```

In `/etc/crontab` und `/etc/cron.d/*` steht zusätzlich der **Benutzer**: `0 3 * * * root /usr/local/bin/backup.sh`

Zugriff steuern: Existiert `/etc/cron.allow`, dürfen nur die dort genannten Benutzer cron verwenden. Sonst gilt `/etc/cron.deny`.

### at

```bash
echo '/usr/local/bin/job.sh' | at 23:00
at now + 10 minutes
atq; atrm 3
```

### systemd-Timer

`/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

`/etc/systemd/system/backup.timer`:

```ini
[Unit]
Description=Backup täglich

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now backup.timer          # den Timer aktivieren, nicht den Dienst
systemctl list-timers
systemd-analyze calendar 'Mon..Fri 02:30'    # Ausdruck prüfen
```

`Persistent=true` holt verpasste Läufe nach.

**Stolperfallen**

- cron hat einen minimalen `PATH`. Absolute Pfade verwenden.
- `%` bedeutet in der crontab einen Zeilenumbruch und muss als `\%` geschrieben werden: `date +\%F`.
- Sind Tag des Monats **und** Wochentag eingeschränkt, läuft der Job, wenn **eines** von beiden zutrifft.

---

## 4. Pakete und Repositories

**Use Cases:** Software installieren und aktualisieren, herausfinden, aus welchem Paket eine Datei stammt, veränderte Dateien erkennen, ein Fremd-Repository einbinden.

| Aufgabe | Debian/Ubuntu | RHEL-Familie |
|---|---|---|
| Index aktualisieren | `apt update` | `dnf makecache` |
| Alles aktualisieren | `apt upgrade` | `dnf upgrade` |
| Installieren | `apt install nginx` | `dnf install nginx` |
| Bestimmte Version | `apt install nginx=1.24.0-…` | `dnf install nginx-1.20.1` |
| Entfernen | `apt remove`, mit Konfiguration `apt purge` | `dnf remove` |
| Nicht mehr benötigte Pakete | `apt autoremove` | `dnf autoremove` |
| Suchen | `apt search`, `apt-cache policy nginx` | `dnf search`, `dnf info` |
| Lokale Datei installieren | `apt install ./paket.deb` | `dnf install ./paket.rpm` |
| Installierte Pakete | `dpkg -l` | `rpm -qa` |
| Dateien eines Pakets | `dpkg -L nginx` | `rpm -ql nginx` |
| Welches Paket besitzt die Datei? | `dpkg -S /bin/ls` | `rpm -qf /bin/ls` |
| Paket zu einer nicht installierten Datei | `apt-file search` | `dnf provides '*/ifconfig'` |
| Dateien prüfen | `dpkg -V`, `debsums` | `rpm -V nginx` |
| Version festhalten | `apt-mark hold nginx` | `dnf versionlock add nginx` (Plugin) |
| Verlauf, Rücknahme | `/var/log/apt/history.log` | `dnf history`, `dnf history undo <id>` |
| Reparieren | `apt --fix-broken install`, `dpkg --configure -a` | `rpm --rebuilddb` |

### Repository hinzufügen

Debian/Ubuntu, `/etc/apt/sources.list.d/beispiel.sources`:

```text
Types: deb
URIs: https://repo.example.com/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/beispiel.gpg
```

```bash
install -d -m 755 /etc/apt/keyrings
curl -fsSL https://repo.example.com/key.asc | gpg --dearmor -o /etc/apt/keyrings/beispiel.gpg
apt update
```

RHEL, `/etc/yum.repos.d/beispiel.repo`:

```ini
[beispiel]
name=Beispiel-Repository
baseurl=https://repo.example.com/el9/
enabled=1
gpgcheck=1
gpgkey=https://repo.example.com/RPM-GPG-KEY
```

```bash
dnf repolist all
dnf config-manager --set-enabled crb
```

### Aus Quellcode bauen

```bash
apt install build-essential          # RHEL: dnf group install "Development Tools"
tar -xf programm-1.0.tar.gz && cd programm-1.0
./configure --prefix=/usr/local && make && make install
```

**Ausgabe von `rpm -V`:** `5` Prüfsumme, `S` Größe, `T` Änderungszeit, `M` Rechte weichen ab. Ein `c` markiert Konfigurationsdateien, bei denen Änderungen normal sind.

---

## 5. Wiederherstellung

**Use Cases:** System bootet nicht, root-Passwort vergessen, fehlerhafter fstab-Eintrag, beschädigtes Dateisystem, defekter Bootloader.

### Bootvorgang

Firmware → GRUB → Kernel und initramfs → systemd → Target

```bash
systemctl get-default
systemctl set-default multi-user.target
systemctl isolate rescue.target
```

### In einen Notfallmodus starten

Im GRUB-Menü `e` drücken, an die Zeile mit `linux` anhängen, dann `Ctrl+X`:

| Parameter | Wirkung |
|---|---|
| `systemd.unit=rescue.target` | Einzelbenutzer, lokale Dateisysteme eingehängt |
| `systemd.unit=emergency.target` | Minimal, `/` nur lesend |
| `init=/bin/bash` | direkt eine Shell, ohne systemd |
| `rd.break` | Stopp im initramfs (RHEL) |

### root-Passwort zurücksetzen

```bash
# RHEL: rd.break anhängen
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel          # SELinux-Labels neu setzen, sonst scheitert der Login
exit; exit

# Debian/Ubuntu: init=/bin/bash anhängen (und ro durch rw ersetzen)
mount -o remount,rw /
passwd root
sync
exec /sbin/init
```

Neuere RHEL-9-Versionen verlangen bei `rd.break` ein root-Passwort. Dann ebenfalls `init=/bin/bash` nutzen, `/.autorelabel` anlegen und mit `exec /usr/lib/systemd/systemd` fortfahren.

### Fehler in der fstab

Das System landet im Emergency Mode. Dann:

```bash
journalctl -xb                 # welcher Mount ist fehlgeschlagen?
mount -o remount,rw /
vi /etc/fstab                  # Zeile korrigieren oder auskommentieren
findmnt --verify
systemctl daemon-reload && reboot
```

### Bootloader reparieren (von einem Live-System)

```bash
mount /dev/sda2 /mnt
mount /dev/sda1 /mnt/boot/efi                       # nur bei UEFI
for d in dev proc sys run; do mount --rbind /$d /mnt/$d; done
chroot /mnt
grub-install /dev/sda                               # BIOS; bei UEFI ohne Gerät
update-grub
update-initramfs -u -k all                          # RHEL: dracut -f --regenerate-all
```

Bei RHEL mit UEFI kein `grub2-install`, sondern `dnf reinstall grub2-efi-x64 shim-x64`.

### Dateisystem und Hardware

- Reparatur mit `e2fsck` und `xfs_repair`: [Kapitel 3](03-storage.md#reparieren)
- Hardware: `dmesg -T --level=err,warn`, `smartctl -a /dev/sda`, `lspci`, `lsusb`, `lshw`, `sensors`
- LVM-Metadaten: Sicherungen in `/etc/lvm/archive`, Rückkehr mit `vgcfgrestore -l vgdata` und `vgcfgrestore -f <datei> vgdata`

---

## 6. libvirt

**Was ist das?** Eine Verwaltungsschicht für Virtualisierung, meist mit **KVM/QEMU**. Hauptwerkzeug ist `virsh`. VMs heißen dort *Domains* und sind als XML definiert.

**Use Cases:** mehrere Server auf einer Hardware, Testumgebungen, VM beim Booten starten, RAM einer VM ändern.

```bash
apt install qemu-kvm libvirt-daemon-system virtinst     # Debian/Ubuntu
dnf install qemu-kvm libvirt virt-install               # RHEL
systemctl enable --now libvirtd
virt-host-validate
grep -Ec '(vmx|svm)' /proc/cpuinfo                      # 0 = keine Hardware-Virtualisierung

virt-install --name vm1 --memory 1024 --vcpus 1 \
  --disk size=10 --cdrom /var/lib/libvirt/images/os.iso --osinfo detect=on,require=off

# Vorhandenes Image ohne Installation starten
virt-install --name vm2 --memory 1024 --vcpus 1 \
  --disk /var/lib/libvirt/images/vm2.qcow2 --import --osinfo detect=on,require=off --noautoconsole
```

```bash
virsh list --all
virsh start vm1; virsh shutdown vm1; virsh reboot vm1
virsh destroy vm1                    # hart ausschalten, löscht nichts
virsh autostart vm1; virsh autostart --disable vm1
virsh console vm1                    # verlassen mit Ctrl+]
virsh dominfo vm1; virsh domifaddr vm1
virsh edit vm1                       # XML bearbeiten, wirkt nach dem Neustart der VM
virsh dumpxml vm1 > vm1.xml; virsh define vm1.xml
virsh undefine vm1 --remove-all-storage

virsh setmaxmem vm1 2G --config      # VM muss danach neu starten
virsh setmem vm1 2G --config
virsh setvcpus vm1 2 --config --maximum; virsh setvcpus vm1 2 --config

virsh snapshot-create-as vm1 vorupdate
virsh snapshot-list vm1; virsh snapshot-revert vm1 vorupdate

virsh net-list --all; virsh net-start default; virsh net-autostart default
virsh pool-list --all; virsh vol-list default
qemu-img create -f qcow2 disk.qcow2 10G; qemu-img info disk.qcow2
qemu-img resize disk.qcow2 +5G
virsh attach-disk vm1 /pfad/disk.qcow2 vdb --driver qemu --subdriver qcow2 --persistent
```

**Stolperfallen**

- `destroy` schaltet nur aus, `undefine` entfernt die Definition.
- `--config` gilt ab dem nächsten Start, `--live` sofort.
- `virsh define` legt an, ohne zu starten. `virsh create` startet eine nicht dauerhafte VM.

---

## 7. Container

**Was ist das?** Isolierte Prozesse, die sich den Kernel des Hosts teilen. Grundlage sind Namespaces (Isolation) und cgroups (Ressourcen).

| | Docker | Podman |
|---|---|---|
| Architektur | Daemon `dockerd` | ohne Daemon |
| Rootless | möglich | von Anfang an vorgesehen |
| Typisch bei | Ubuntu | RHEL |
| Kommandos | `docker …` | `podman …`, weitgehend gleich |

**Use Cases:** Anwendung mit allen Abhängigkeiten ausliefern, mehrere Versionen parallel betreiben, schnell eine Testdatenbank starten.

```bash
apt install docker.io                    # RHEL: dnf install podman
systemctl enable --now docker

docker pull nginx:alpine
docker run -d --name web -p 8080:80 \
  -v /srv/html:/usr/share/nginx/html:ro \
  -e TZ=Europe/Berlin --restart unless-stopped \
  --memory 256m --cpus 0.5 nginx:alpine
docker ps -a; docker logs -f web
docker exec -it web sh
docker inspect web; docker stats --no-stream
docker stop web; docker rm web           # rm -f in einem Schritt
docker images; docker rmi nginx:alpine
docker volume create daten; docker volume ls
docker network create app; docker network ls
docker cp web:/etc/nginx/nginx.conf .
docker system prune                      # Ungenutztes entfernen
```

`-p 8080:80` bedeutet Host-Port 8080 auf Container-Port 80.

### Eigenes Image

`Dockerfile` (bei Podman auch `Containerfile`):

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

```bash
docker build -t meinweb:1.0 .
docker run -d -p 8080:80 meinweb:1.0
docker save meinweb:1.0 -o meinweb.tar; docker load -i meinweb.tar
```

### Podman als systemd-Dienst (Quadlet, Podman ab 4.4)

`/etc/containers/systemd/web.container`:

```ini
[Container]
Image=docker.io/library/nginx:alpine
PublishPort=8080:80

[Service]
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl start web.service              # enable ist hier nicht nötig
```

**Stolperfallen**

- Mitglieder der Gruppe `docker` haben faktisch root-Rechte.
- Daten ohne Volume sind mit `docker rm` verloren.
- Auf SELinux-Systemen brauchen Bind-Mounts `:Z` (nur dieser Container) oder `:z` (geteilt): `-v /srv/html:/usr/share/nginx/html:Z`
- `EXPOSE` dokumentiert nur, veröffentlicht wird mit `-p`.

---

## 8. SELinux

**Was ist das?** Mandatory Access Control: Zusätzlich zu den Dateirechten entscheidet eine zentrale Richtlinie anhand von *Labels*, welcher Prozess worauf zugreifen darf. Das gilt auch für root. Standard ist SELinux bei der RHEL-Familie, Ubuntu verwendet AppArmor.

**Use Cases:** Webserver mit eigenem Inhaltsverzeichnis, Dienst auf ungewöhnlichem Port, Schaden durch einen übernommenen Dienst begrenzen.

**Label:** `user:role:type:level`. Entscheidend ist meist der **Typ**, etwa `httpd_t` für den Prozess und `httpd_sys_content_t` für seine Dateien.

```bash
getenforce; sestatus
setenforce 0                 # Permissive: nur protokollieren, bis zum Neustart
setenforce 1                 # Enforcing
# dauerhaft: SELINUX=enforcing in /etc/selinux/config

ls -Z datei; ps -eZ | grep httpd; id -Z
```

### Drei häufige Lösungen

```bash
# 1. Falscher Datei-Kontext
semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
restorecon -Rv /web

# 2. Ungewöhnlicher Port
semanage port -l | grep http_port_t
semanage port -a -t http_port_t -p tcp 8888      # -m, wenn der Port schon vergeben ist

# 3. Schalter (Boolean)
getsebool -a | grep httpd
setsebool -P httpd_can_network_connect on        # -P macht es dauerhaft
```

`semanage` steckt im Paket `policycoreutils-python-utils`.

### Fehlersuche

```bash
ausearch -m AVC -ts recent
ausearch -m AVC -ts recent | audit2why           # Ursache erklären
sealert -a /var/log/audit/audit.log              # Paket setroubleshoot-server

ausearch -m AVC -ts recent | audit2allow -M meinmodul   # letzter Ausweg
semodule -i meinmodul.pp
```

**Stolperfallen**

- `chcon` ist nicht dauerhaft: `restorecon` setzt es zurück. Besser `semanage fcontext` **und** danach `restorecon`.
- `mv` behält das alte Label, `cp` übernimmt das des Zielverzeichnisses. Nach dem Verschieben `restorecon` ausführen.
- SELinux nicht abschalten, sondern das Label, den Port oder den Boolean korrigieren.
- Zur Eingrenzung `setenforce 0` testen, danach unbedingt zurück auf `1`.

### Zum Vergleich: AppArmor (Ubuntu)

Arbeitet mit Pfaden statt Labels, Profile liegen in `/etc/apparmor.d/`.

```bash
aa-status
aa-complain /usr/sbin/nginx; aa-enforce /usr/sbin/nginx   # Paket apparmor-utils
journalctl -k | grep -i 'apparmor="DENIED"'
```
