# Exercises 1: Operations Deployment

[Summary](../summary/01-operations-deployment.md) · [Solutions](../solutions/01-operations-deployment.md)

Take a VM snapshot before exercises 1.7 and 1.8.

## 1.1 Kernel parameters (lab1, easy)

[Read first](../summary/01-operations-deployment.md#1-kernel-parameters) · [Solution](../solutions/01-operations-deployment.md#11-kernel-parameters)

1. Set `vm.swappiness` to `20` for the running system only.
2. Enable IPv4 forwarding persistently. Use the file `/etc/sysctl.d/90-lab.conf`.
3. Make sure the kernel module `dummy` is loaded at every boot.

## 1.2 Processes (lab1, easy)

[Read first](../summary/01-operations-deployment.md#2-processes-and-services) · [Solution](../solutions/01-operations-deployment.md#12-processes)

Setup:

```bash
sha1sum /dev/zero &
```

1. Find the process with the highest CPU load and write its PID to `/root/cpu.pid`.
2. Set its nice value to `15`.
3. Terminate it cleanly and check that it is gone.

## 1.3 cron (lab1, medium)

[Read first](../summary/01-operations-deployment.md#3-scheduled-jobs) · [Solution](../solutions/01-operations-deployment.md#13-cron)

1. From Monday to Friday, every 10 minutes between 8:00 and 17:59, the user `root` should append the output of `uptime` to `/var/log/uptime.log`.
2. Every Sunday at 03:15, `/etc` should be backed up to `/var/backups/etc-YYYY-MM-DD.tar.gz`.
3. Only `root` may use `crontab`.

## 1.4 systemd timer (lab1, medium)

[Read first](../summary/01-operations-deployment.md#3-scheduled-jobs) · [Solution](../solutions/01-operations-deployment.md#14-systemd-timer)

Create a timer `report.timer` that runs `df -h` daily at 06:00 and writes the result to `/var/log/report.txt`. Missed runs should be caught up. The timer must survive reboots.

## 1.5 Packages (lab1 and lab2, easy)

[Read first](../summary/01-operations-deployment.md#4-packages-and-repositories) · [Solution](../solutions/01-operations-deployment.md#15-packages)

1. Which package does `/usr/bin/passwd` come from? Solve this on both systems.
2. Install `tree` and list all files in the package.
3. On lab2, check whether files of the `openssh-server` package have been modified.
4. On lab1, prevent `tree` from being upgraded, then lift the hold again.
5. On lab2, find out which package provides the `semanage` command.

## 1.6 Adding a repository (lab2, medium)

[Read first](../summary/01-operations-deployment.md#4-packages-and-repositories) · [Solution](../solutions/01-operations-deployment.md#16-adding-a-repository)

Set up a repository with the ID `lab` in `/etc/yum.repos.d/lab.repo`. The packages are located under `file:///srv/repo`, and signature checking is off. The repository should be created but **disabled**.

## 1.7 Broken fstab (lab1, medium)

[Read first](../summary/01-operations-deployment.md#5-recovery) · [Solution](../solutions/01-operations-deployment.md#17-broken-fstab)

> [!CAUTION]
> Take a VM snapshot first.

Setup:

```bash
cp /etc/fstab /root/fstab.bak
echo 'UUID=00000000-0000-0000-0000-000000000000 /mnt/broken ext4 defaults 0 2' >> /etc/fstab
reboot
```

The system no longer boots normally. Repair it through the VM console without using the snapshot.

## 1.8 Forgotten root password (lab2, hard)

[Read first](../summary/01-operations-deployment.md#5-recovery) · [Solution](../solutions/01-operations-deployment.md#18-forgotten-root-password)

> [!CAUTION]
> Take a VM snapshot first.

Reset the root password through the boot loader without using the old password. Afterwards SELinux must still be `Enforcing` and the login must work.

## 1.9 libvirt (lab1, medium)

[Read first](../summary/01-operations-deployment.md#6-libvirt) · [Solution](../solutions/01-operations-deployment.md#19-libvirt)

If the VM does not support nested virtualization, the exercise runs more slowly with pure emulation.

1. Install the required packages.
2. Create a 1 GiB qcow2 image `/var/lib/libvirt/images/mini.qcow2`.
3. Use it to create a VM `mini` with 512 MiB of RAM and one vCPU, without installing an operating system.
4. The VM should start automatically when the host boots.
5. Increase the RAM persistently to 768 MiB.
6. Remove the VM including its image.

## 1.10 Containers (lab1, medium)

[Read first](../summary/01-operations-deployment.md#7-containers) · [Solution](../solutions/01-operations-deployment.md#110-containers)

1. Start a container `web` from `nginx:alpine`. Port 8080 of the host should map to port 80, and `/srv/html` should serve as the web directory, read-only. The container should run again after a host reboot and use at most 128 MB of RAM.
2. The home page should output `Hello LFCS`.
3. Build your own image `lfcs-web:1.0` that contains the home page and start it on port 8081.

## 1.11 SELinux (lab2, hard)

[Read first](../summary/01-operations-deployment.md#8-selinux) · [Solution](../solutions/01-operations-deployment.md#111-selinux)

Install Apache (`httpd`) and configure it so that, with SELinux active, it:

1. listens on port `8899`,
2. serves its content from `/web`,
3. may open network connections to other servers.

Everything must survive a reboot. `setenforce 0` is not allowed.
