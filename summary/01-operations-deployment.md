# Chapter 1: Operations Deployment (25%)

Official competencies:

1. [Set kernel parameters, persistent and temporary](#1-kernel-parameters)
2. [Examine and repair processes and services](#2-processes-and-services)
3. [Schedule and manage jobs](#3-scheduled-jobs)
4. [Manage software packages and repositories](#4-packages-and-repositories)
5. [Recover from hardware, operating system and filesystem failures](#5-recovery)
6. [Virtual machines with libvirt](#6-libvirt)
7. [Container engines and containers](#7-containers)
8. [Mandatory access control with SELinux](#8-selinux)

---

## 1. Kernel parameters

**What is it?** Kernel settings that can be changed at runtime, visible under `/proc/sys`. Dots in the name correspond to slashes: `net.ipv4.ip_forward` is `/proc/sys/net/ipv4/ip_forward`.

**Use cases:** enable routing, control swapping, allow more open files, disable IPv6.

```mermaid
flowchart LR
  A["Change a value"] --> B{"Must it survive<br/>a reboot?"}
  B -- no --> C["sysctl -w"]
  B -- yes --> D["File in /etc/sysctl.d/"]
  D --> E["sysctl --system"]
```

> [!TIP]
> **Start here**
>
> - `sysctl vm.swappiness`: read a value
> - `sysctl -w vm.swappiness=10`: change it until the next reboot
> - `/etc/sysctl.d/*.conf` plus `sysctl --system`: change it permanently

**Read and change until the next reboot**

```bash
sysctl -a | grep swappiness
sysctl vm.swappiness
sysctl -w vm.swappiness=10                              # temporary
```

**Change permanently**

```bash
echo 'vm.swappiness = 10' > /etc/sysctl.d/99-lab.conf   # persistent
sysctl --system                                         # load all files
sysctl -p /etc/sysctl.d/99-lab.conf                     # only this file
```

### Boot parameters and modules

```bash
cat /proc/cmdline                                       # current boot parameters
# /etc/default/grub: change GRUB_CMDLINE_LINUX="...", then:
update-grub                                             # Debian/Ubuntu
grub2-mkconfig -o /boot/grub2/grub.cfg                  # RHEL
grubby --update-kernel=ALL --args="quiet"               # RHEL, easier

lsmod; modinfo br_netfilter
modprobe br_netfilter; modprobe -r br_netfilter
echo br_netfilter > /etc/modules-load.d/br.conf         # load at boot
echo 'blacklist pcspkr' > /etc/modprobe.d/pcspkr.conf   # prevent automatic loading
```

> [!WARNING]
> **Pitfalls**
>
> - `sysctl -w` does not survive a reboot.
> - `sysctl -p` without a file only reads `/etc/sysctl.conf`. With `--system`, all directories are read.
> - Files are loaded in name order, and the last one wins.
> - RHEL 9: use `grubby` for BLS entries, because `grub2-mkconfig` alone does not always update the existing entries.

**Practise now:** [1.1 Kernel parameters](../exercises/01-operations-deployment.md#11-kernel-parameters-lab1-easy)

---

## 2. Processes and services

**Use cases:** end a hung process, explain a zombie, prioritize an important job, investigate a service after a crash.

```mermaid
flowchart LR
  A["Find it<br/>ps, pgrep"] --> B["Ask politely<br/>kill PID"]
  B --> C{"Gone?"}
  C -- yes --> D["Done"]
  C -- no --> E["Force it<br/>kill -9 PID"]
```

> [!TIP]
> **Start here**
>
> - `ps aux --sort=-%cpu | head`: who uses the CPU?
> - `kill <pid>`: terminate cleanly
> - `kill -9 <pid>`: only if that does not help
> - `renice -n 10 -p <pid>`: lower the priority

**Find and terminate**

```bash
ps aux; ps -ef --forest; pstree -p
ps -eo pid,ppid,user,stat,ni,%cpu,%mem,cmd --sort=-%cpu | head
pgrep -af nginx; pidof sshd
kill <pid>                   # SIGTERM: terminate cleanly
kill -9 <pid>                # SIGKILL: last resort
kill -HUP <pid>              # makes many services reload their configuration
pkill -u anna; killall firefox
```

**Change the priority**

```bash
nice -n 10 ./script.sh       # start with lower priority
renice -n -5 -p <pid>        # -20 is the highest, 19 the lowest priority
ionice -c3 -p <pid>          # I/O only when idle
```

**Run in the background**

```bash
cmd & ; jobs; fg %1; bg %1; nohup cmd &
```

**Look inside a process**

```bash
strace -p <pid>              # watch system calls
lsof -p <pid>; lsof -i :80   # open files, who is using port 80?
```

| `STAT` | State |
|---|---|
| `R` | running or runnable |
| `S` | sleeping, interruptible |
| `D` | waiting for I/O, does not react to signals |
| `T` | stopped |
| `Z` | zombie: terminated but not reaped by its parent process |

A zombie cannot be killed. Its **parent process** has to reap it or be terminated itself.

systemd units and service troubleshooting are covered in [Chapter 4](04-essential-commands.md#2-services-with-systemd).

**Practise now:** [1.2 Processes](../exercises/01-operations-deployment.md#12-processes-lab1-easy)

---

## 3. Scheduled jobs

```mermaid
flowchart TD
  A{"How often?"} -- once --> B["at"]
  A -- repeatedly --> C{"Need logs, dependencies<br/>or catch-up?"}
  C -- no --> D["cron"]
  C -- yes --> E["systemd timer"]
```

> [!TIP]
> **Start here**
>
> - `crontab -e`: edit your own jobs
> - `crontab -l`: list them
> - `systemctl list-timers`: show all timers
> - Order of the cron fields: minute, hour, day, month, weekday

| Tool | Suited for |
|---|---|
| cron | recurring jobs |
| anacron | daily jobs on machines that are not always on |
| at | one-time jobs |
| systemd timer | recurring jobs with logs, dependencies and catch-up |

### cron

```text
┌ minute (0-59)
│ ┌ hour (0-23)
│ │ ┌ day of month (1-31)
│ │ │ ┌ month (1-12)
│ │ │ │ ┌ day of week (0-7, 0 and 7 = Sunday)
* * * * *  command
```

| Expression | Meaning |
|---|---|
| `*/15 * * * *` | every 15 minutes |
| `30 2 * * 1-5` | Monday to Friday at 02:30 |
| `0 0 1 * *` | at midnight on the first of the month |
| `@reboot`, `@daily` | at startup, daily |

```bash
crontab -e; crontab -l; crontab -u anna -e
ls /etc/cron.d /etc/cron.daily
```

`/etc/crontab` and `/etc/cron.d/*` additionally contain the **user**: `0 3 * * * root /usr/local/bin/backup.sh`

Controlling access: if `/etc/cron.allow` exists, only the users listed there may use cron. Otherwise `/etc/cron.deny` applies.

### at

```bash
echo '/usr/local/bin/job.sh' | at 23:00
at now + 10 minutes
atq; atrm 3
```

### systemd timers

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
Description=Daily backup

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now backup.timer          # enable the timer, not the service
systemctl list-timers
systemd-analyze calendar 'Mon..Fri 02:30'    # check an expression
```

`Persistent=true` catches up on missed runs.

> [!WARNING]
> **Pitfalls**
>
> - cron has a minimal `PATH`. Use absolute paths.
> - `%` means a newline in a crontab and must be written as `\%`: `date +\%F`.
> - If both day of month **and** day of week are restricted, the job runs when **either** of them matches.

**Practise now:** [1.3 cron](../exercises/01-operations-deployment.md#13-cron-lab1-medium) · [1.4 systemd timer](../exercises/01-operations-deployment.md#14-systemd-timer-lab1-medium)

---

## 4. Packages and repositories

**Use cases:** install and update software, find out which package a file belongs to, detect modified files, add a third-party repository.

```mermaid
flowchart LR
  A["Repository"] -- "apt update<br/>dnf makecache" --> B["Local index"]
  B -- "apt install<br/>dnf install" --> C["Installed package"]
  C -- "dpkg -L<br/>rpm -ql" --> D["Its files"]
  D -- "dpkg -S<br/>rpm -qf" --> C
```

> [!TIP]
> **Start here**
>
> - Install: `apt install` or `dnf install`
> - Which package owns this file? `dpkg -S` or `rpm -qf`
> - Which files are in this package? `dpkg -L` or `rpm -ql`

| Task | Debian/Ubuntu | RHEL family |
|---|---|---|
| Refresh the index | `apt update` | `dnf makecache` |
| Upgrade everything | `apt upgrade` | `dnf upgrade` |
| Install | `apt install nginx` | `dnf install nginx` |
| Specific version | `apt install nginx=1.24.0-…` | `dnf install nginx-1.20.1` |
| Remove | `apt remove`, including configuration `apt purge` | `dnf remove` |
| Packages no longer needed | `apt autoremove` | `dnf autoremove` |
| Search | `apt search`, `apt-cache policy nginx` | `dnf search`, `dnf info` |
| Install a local file | `apt install ./package.deb` | `dnf install ./package.rpm` |
| Installed packages | `dpkg -l` | `rpm -qa` |
| Files in a package | `dpkg -L nginx` | `rpm -ql nginx` |
| Which package owns the file? | `dpkg -S /bin/ls` | `rpm -qf /bin/ls` |
| Package for a file that is not installed | `apt-file search` | `dnf provides '*/ifconfig'` |
| Verify files | `dpkg -V`, `debsums` | `rpm -V nginx` |
| Pin a version | `apt-mark hold nginx` | `dnf versionlock add nginx` (plugin) |
| History, undo | `/var/log/apt/history.log` | `dnf history`, `dnf history undo <id>` |
| Repair | `apt --fix-broken install`, `dpkg --configure -a` | `rpm --rebuilddb` |

### Adding a repository

Debian/Ubuntu, `/etc/apt/sources.list.d/example.sources`:

```text
Types: deb
URIs: https://repo.example.com/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/example.gpg
```

```bash
install -d -m 755 /etc/apt/keyrings
curl -fsSL https://repo.example.com/key.asc | gpg --dearmor -o /etc/apt/keyrings/example.gpg
apt update
```

RHEL, `/etc/yum.repos.d/example.repo`:

```ini
[example]
name=Example Repository
baseurl=https://repo.example.com/el9/
enabled=1
gpgcheck=1
gpgkey=https://repo.example.com/RPM-GPG-KEY
```

```bash
dnf repolist all
dnf config-manager --set-enabled crb
```

### Building from source

<details>
<summary>Reference: open it when you need it</summary>

```bash
apt install build-essential          # RHEL: dnf group install "Development Tools"
tar -xf program-1.0.tar.gz && cd program-1.0
./configure --prefix=/usr/local && make && make install
```

**Output of `rpm -V`:** `5` checksum, `S` size, `T` modification time, `M` permissions differ. A `c` marks configuration files, where changes are normal.

</details>

**Practise now:** [1.5 Packages](../exercises/01-operations-deployment.md#15-packages-lab1-and-lab2-easy) · [1.6 Adding a repository](../exercises/01-operations-deployment.md#16-adding-a-repository-lab2-medium)

---

## 5. Recovery

**Use cases:** system does not boot, forgotten root password, faulty fstab entry, damaged filesystem, broken boot loader.

```mermaid
flowchart LR
  A["Firmware"] --> B["GRUB"] --> C["Kernel and<br/>initramfs"] --> D["systemd"] --> E["Target"]
  B -. "press e, edit the<br/>linux line" .-> F["Rescue options"]
```

> [!TIP]
> **Start here**
>
> - In GRUB: press `e`, change the `linux` line, start with `Ctrl+X`
> - `mount -o remount,rw /`: make the system writable
> - `journalctl -xb`: what went wrong during this boot?
> - `findmnt --verify`: check fstab **before** you reboot

### Boot process

```bash
systemctl get-default
systemctl set-default multi-user.target
systemctl isolate rescue.target
```

### Booting into an emergency mode

In the GRUB menu press `e`, append to the line starting with `linux`, then press `Ctrl+X`:

| Parameter | Effect |
|---|---|
| `systemd.unit=rescue.target` | single user, local filesystems mounted |
| `systemd.unit=emergency.target` | minimal, `/` read-only |
| `init=/bin/bash` | straight to a shell, without systemd |
| `rd.break` | stop in the initramfs (RHEL) |

### Resetting the root password

**RHEL**

```bash
# RHEL: append rd.break
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel          # relabel for SELinux, otherwise the login fails
exit; exit
```

**Debian/Ubuntu**

```bash
# Debian/Ubuntu: append init=/bin/bash (and replace ro with rw)
mount -o remount,rw /
passwd root
sync
exec /sbin/init
```

Newer RHEL 9 releases ask for a root password with `rd.break`. In that case use `init=/bin/bash` here as well, create `/.autorelabel` and continue with `exec /usr/lib/systemd/systemd`.

### Errors in fstab

The system ends up in emergency mode. Then:

```bash
journalctl -xb                 # which mount failed?
mount -o remount,rw /
vi /etc/fstab                  # fix the line or comment it out
findmnt --verify
systemctl daemon-reload && reboot
```

### Repairing the boot loader (from a live system)

<details>
<summary>Reference: open it when you need it</summary>

```bash
mount /dev/sda2 /mnt
mount /dev/sda1 /mnt/boot/efi                       # UEFI only
for d in dev proc sys run; do mount --rbind /$d /mnt/$d; done
chroot /mnt
grub-install /dev/sda                               # BIOS; on UEFI without a device
update-grub
update-initramfs -u -k all                          # RHEL: dracut -f --regenerate-all
```

On RHEL with UEFI, do not use `grub2-install` but `dnf reinstall grub2-efi-x64 shim-x64`.

</details>

### Filesystem and hardware

- Repair with `e2fsck` and `xfs_repair`: [Chapter 3](03-storage.md#repair)
- Hardware: `dmesg -T --level=err,warn`, `smartctl -a /dev/sda`, `lspci`, `lsusb`, `lshw`, `sensors`
- LVM metadata: backups in `/etc/lvm/archive`, restore with `vgcfgrestore -l vgdata` and `vgcfgrestore -f <file> vgdata`

**Practise now:** [1.7 Broken fstab](../exercises/01-operations-deployment.md#17-broken-fstab-lab1-medium) · [1.8 Forgotten root password](../exercises/01-operations-deployment.md#18-forgotten-root-password-lab2-hard)

---

## 6. libvirt

**What is it?** A management layer for virtualization, usually with **KVM/QEMU**. The main tool is `virsh`. VMs are called *domains* there and are defined as XML.

**Use cases:** several servers on one machine, test environments, starting a VM at boot, changing the RAM of a VM.

```mermaid
stateDiagram-v2
  [*] --> Defined: virsh define
  Defined --> Running: virsh start
  Running --> Defined: virsh shutdown
  Running --> Defined: virsh destroy (hard power-off)
  Defined --> [*]: virsh undefine
```

> [!TIP]
> **Start here**
>
> - `virsh list --all`: show all VMs
> - `virsh start vm1` and `virsh shutdown vm1`
> - `virsh autostart vm1`: start together with the host
> - `--config`: applies from the next start

```bash
apt install qemu-kvm libvirt-daemon-system virtinst     # Debian/Ubuntu
dnf install qemu-kvm libvirt virt-install               # RHEL
systemctl enable --now libvirtd
virt-host-validate
grep -Ec '(vmx|svm)' /proc/cpuinfo                      # 0 = no hardware virtualization

virt-install --name vm1 --memory 1024 --vcpus 1 \
  --disk size=10 --cdrom /var/lib/libvirt/images/os.iso --osinfo detect=on,require=off

# Start an existing image without an installation
virt-install --name vm2 --memory 1024 --vcpus 1 \
  --disk /var/lib/libvirt/images/vm2.qcow2 --import --osinfo detect=on,require=off --noautoconsole
```

**Everyday commands**

```bash
virsh list --all
virsh start vm1; virsh shutdown vm1; virsh reboot vm1
virsh destroy vm1                    # hard power-off, deletes nothing
virsh autostart vm1; virsh autostart --disable vm1
virsh console vm1                    # leave with Ctrl+]
virsh dominfo vm1; virsh domifaddr vm1
virsh edit vm1                       # edit the XML, takes effect after the VM restarts
virsh dumpxml vm1 > vm1.xml; virsh define vm1.xml
virsh undefine vm1 --remove-all-storage
```

**Change RAM and CPUs**

```bash
virsh setmaxmem vm1 2G --config      # the VM must be restarted afterwards
virsh setmem vm1 2G --config
virsh setvcpus vm1 2 --config --maximum; virsh setvcpus vm1 2 --config
```

**Snapshots**

```bash
virsh snapshot-create-as vm1 preupdate
virsh snapshot-list vm1; virsh snapshot-revert vm1 preupdate
```

**Networks and disks**

```bash
virsh net-list --all; virsh net-start default; virsh net-autostart default
virsh pool-list --all; virsh vol-list default
qemu-img create -f qcow2 disk.qcow2 10G; qemu-img info disk.qcow2
qemu-img resize disk.qcow2 +5G
virsh attach-disk vm1 /path/disk.qcow2 vdb --driver qemu --subdriver qcow2 --persistent
```

> [!WARNING]
> **Pitfalls**
>
> - `destroy` only powers off, `undefine` removes the definition.
> - `--config` applies from the next start, `--live` immediately.
> - `virsh define` creates a VM without starting it. `virsh create` starts a transient VM.

**Practise now:** [1.9 libvirt](../exercises/01-operations-deployment.md#19-libvirt-lab1-medium)

---

## 7. Containers

**What is it?** Isolated processes that share the kernel of the host. They are based on namespaces (isolation) and cgroups (resources).

```mermaid
flowchart LR
  A["Dockerfile"] -- "docker build" --> B["Image"]
  R["Registry"] -- "docker pull" --> B
  B -- "docker run" --> C["Container"]
  C --- V["Volume<br/>keeps the data"]
```

> [!TIP]
> **Start here**
>
> - `docker run -d --name web -p 8080:80 nginx:alpine`: start
> - `docker ps -a`: list
> - `docker logs web`: what does it say?
> - `docker exec -it web sh`: look inside
> - `docker rm -f web`: remove

| | Docker | Podman |
|---|---|---|
| Architecture | `dockerd` daemon | daemonless |
| Rootless | possible | designed in from the start |
| Typical on | Ubuntu | RHEL |
| Commands | `docker …` | `podman …`, largely identical |

**Use cases:** ship an application with all its dependencies, run several versions in parallel, quickly start a test database.

```bash
apt install docker.io                    # RHEL: dnf install podman
systemctl enable --now docker
```

**Start a container**

```bash
docker pull nginx:alpine
docker run -d --name web -p 8080:80 \
  -v /srv/html:/usr/share/nginx/html:ro \
  -e TZ=Europe/Berlin --restart unless-stopped \
  --memory 256m --cpus 0.5 nginx:alpine
```

**Look at it and stop it**

```bash
docker ps -a; docker logs -f web
docker exec -it web sh
docker inspect web; docker stats --no-stream
docker stop web; docker rm web           # rm -f does both in one step
```

**Images, volumes, networks**

```bash
docker images; docker rmi nginx:alpine
docker volume create data; docker volume ls
docker network create app; docker network ls
docker cp web:/etc/nginx/nginx.conf .
docker system prune                      # remove unused objects
```

`-p 8080:80` maps host port 8080 to container port 80.

### Your own image

`Dockerfile` (with Podman also `Containerfile`):

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

```bash
docker build -t myweb:1.0 .
docker run -d -p 8080:80 myweb:1.0
docker save myweb:1.0 -o myweb.tar; docker load -i myweb.tar
```

### Podman as a systemd service (Quadlet, Podman 4.4 or later)

<details>
<summary>Reference: open it when you need it</summary>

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
systemctl start web.service              # enable is not needed here
```

</details>

> [!WARNING]
> **Pitfalls**
>
> - Members of the `docker` group effectively have root privileges.
> - Data without a volume is lost with `docker rm`.
> - On SELinux systems, bind mounts need `:Z` (this container only) or `:z` (shared): `-v /srv/html:/usr/share/nginx/html:Z`
> - `EXPOSE` only documents a port, `-p` publishes it.

**Practise now:** [1.10 Containers](../exercises/01-operations-deployment.md#110-containers-lab1-medium)

---

## 8. SELinux

**What is it?** Mandatory access control: in addition to file permissions, a central policy uses *labels* to decide which process may access what. This also applies to root. SELinux is the default on the RHEL family, while Ubuntu uses AppArmor.

**Use cases:** web server with its own content directory, service on an unusual port, limiting the damage from a compromised service.

```mermaid
flowchart TD
  A["Access denied"] --> B["ausearch -m AVC -ts recent"]
  B --> C{"What does not match?"}
  C -- "file label" --> D["semanage fcontext<br/>then restorecon"]
  C -- "port" --> E["semanage port"]
  C -- "feature is off" --> F["setsebool -P"]
```

> [!TIP]
> **Start here**
>
> - `getenforce`: is SELinux active?
> - `ls -Z`: show the label
> - `ausearch -m AVC -ts recent`: what was blocked?
> - Then use one of the [three common fixes](#three-common-fixes)

**Label:** `user:role:type:level`. What usually matters is the **type**, such as `httpd_t` for the process and `httpd_sys_content_t` for its files.

**Status and mode**

```bash
getenforce; sestatus
setenforce 0                 # Permissive: only log, until the next reboot
setenforce 1                 # Enforcing
# persistent: SELINUX=enforcing in /etc/selinux/config
```

**Show labels**

```bash
ls -Z file; ps -eZ | grep httpd; id -Z
```

### Three common fixes

```bash
# 1. Wrong file context
semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
restorecon -Rv /web

# 2. Unusual port
semanage port -l | grep http_port_t
semanage port -a -t http_port_t -p tcp 8888      # -m if the port is already assigned

# 3. Boolean
getsebool -a | grep httpd
setsebool -P httpd_can_network_connect on        # -P makes it persistent
```

`semanage` is part of the `policycoreutils-python-utils` package.

### Troubleshooting

```bash
ausearch -m AVC -ts recent
ausearch -m AVC -ts recent | audit2why           # explain the cause
sealert -a /var/log/audit/audit.log              # package setroubleshoot-server

ausearch -m AVC -ts recent | audit2allow -M mymodule   # last resort
semodule -i mymodule.pp
```

> [!WARNING]
> **Pitfalls**
>
> - `chcon` is not permanent: `restorecon` resets it. It is better to use `semanage fcontext` **and** then `restorecon`.
> - `mv` keeps the old label, `cp` takes on the label of the target directory. Run `restorecon` after moving files.
> - Do not switch SELinux off. Correct the label, the port or the boolean instead.
> - To narrow down a problem, test with `setenforce 0`, then be sure to go back to `1`.

### For comparison: AppArmor (Ubuntu)

<details>
<summary>Reference: open it when you need it</summary>

Works with paths instead of labels. Profiles are stored in `/etc/apparmor.d/`.

```bash
aa-status
aa-complain /usr/sbin/nginx; aa-enforce /usr/sbin/nginx   # package apparmor-utils
journalctl -k | grep -i 'apparmor="DENIED"'
```

</details>

**Practise now:** [1.11 SELinux](../exercises/01-operations-deployment.md#111-selinux-lab2-hard)
