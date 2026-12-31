# Exercises 4: Essential Commands

[Summary](../summary/04-essential-commands.md) · [Solutions](../solutions/04-essential-commands.md)

All exercises run on lab1 unless stated otherwise.

## 4.1 Finding files (easy)

[Read first](../summary/04-essential-commands.md#0-shell-basics) · [Solution](../solutions/04-essential-commands.md#41-finding-files)

1. Write all regular files under `/usr` larger than 20 MiB to `/root/large.txt`.
2. Write all files under `/usr` with the SUID bit set to `/root/suid.txt`.
3. Copy all `.conf` files located directly in `/etc` to `/root/conf/`. Permissions and timestamps are preserved.

## 4.2 Processing text (medium)

[Read first](../summary/04-essential-commands.md#0-shell-basics) · [Solution](../solutions/04-essential-commands.md#42-processing-text)

1. Print the names of all users with a UID of 1000 or higher, sorted alphabetically.
2. Show `/etc/ssh/sshd_config` without comments and blank lines.
3. Count how many users have which login shell, most frequent first.
4. Copy `/etc/ssh/sshd_config` to `/root/sshd_test` and replace every `yes` with `no` there. A backup should be named `/root/sshd_test.orig`.

## 4.3 Permissions and links (easy)

[Read first](../summary/04-essential-commands.md#0-shell-basics) · [Solution](../solutions/04-essential-commands.md#43-permissions-and-links)

1. Create `/srv/team`. Only members of the group `team` have access, new files automatically belong to this group, and nobody may delete other people's files.
2. Create a hard link and a symlink to `/root/large.txt`. What happens when you delete the original?

## 4.4 Archives (easy)

[Read first](../summary/04-essential-commands.md#0-shell-basics) · [Solution](../solutions/04-essential-commands.md#44-archives)

1. Back up `/etc` to `/root/etc.tar.xz`, with paths relative to `/`.
2. Restore only `etc/hostname` from it under `/tmp/restore`.

## 4.5 Git (medium)

[Read first](../summary/04-essential-commands.md#1-git) · [Solution](../solutions/04-essential-commands.md#45-git)

1. Create a repository with the branch `main` in `/root/project`. Add `README.md` with the content `Version 1` and commit it.
2. Create the branch `feature`, change the line to `Version 2 feature` and commit.
3. On `main`, change the same line to `Version 2 main` and commit.
4. Merge `feature` into `main` and resolve the conflict to `Version 2`.
5. Files with the extension `.log` should never be versioned.
6. Undo the commit from step 5 with a new commit.

## 4.6 Your own service (medium)

[Read first](../summary/04-essential-commands.md#2-services-with-systemd) · [Solution](../solutions/04-essential-commands.md#46-your-own-service)

Create the service `tick.service`, which runs `/usr/local/bin/tick.sh`. The script writes the date to standard output every 5 seconds. The service runs as the user `nobody`, restarts 3 seconds after a crash and starts at boot.

## 4.7 Broken service (medium)

[Read first](../summary/04-essential-commands.md#2-services-with-systemd) · [Solution](../solutions/04-essential-commands.md#47-broken-service)

Setup:

```bash
cat > /etc/systemd/system/broken.service <<'EOT'
[Unit]
Description=Broken service

[Service]
User=nosuchuser
WorkingDirectory=/opt/broken
ExecStart=/opt/broken/start.sh

[Install]
WantedBy=multi-user.target
EOT
mkdir -p /opt/broken
printf '#!/bin/bash\nexec sleep infinity\n' > /opt/broken/start.sh
systemctl daemon-reload; systemctl start broken
```

Find all the errors. The service should run permanently as `nobody`.

## 4.8 Limiting a service (medium)

[Read first](../summary/04-essential-commands.md#4-constraints-of-applications-and-services) · [Solution](../solutions/04-essential-commands.md#48-limiting-a-service)

Limit `tick.service` from 4.6 to 64 MB of RAM, 20% of one CPU and 1024 open files, without changing the original unit file. Prove that the limits apply to the running process.

## 4.9 Full disk (medium)

[Read first](../summary/04-essential-commands.md#5-disk-space) · [Solution](../solutions/04-essential-commands.md#49-full-disk)

Setup:

```bash
mkdir -p /mnt/full
truncate -s 200M /root/full.img && mkfs.ext4 -q /root/full.img
mount -o loop /root/full.img /mnt/full
dd if=/dev/zero of=/mnt/full/app.log bs=1M count=120
tail -f /mnt/full/app.log > /dev/null &
rm /mnt/full/app.log
```

`df` still shows more than 120 MB in use, but `du` finds nothing. Find the cause and free up the space.

## 4.10 Performance and logs (easy)

[Read first](../summary/04-essential-commands.md#3-monitoring-performance) · [Solution](../solutions/04-essential-commands.md#410-performance-and-logs)

1. Show all messages of priority `err` and above since the last boot.
2. Make the journal persistent and limit it to 200 MB.
3. How can you tell with `vmstat` whether a system is suffering from CPU, RAM or disk problems?

## 4.11 Certificates (hard)

[Read first](../summary/04-essential-commands.md#6-ssltls-certificates) · [Solution](../solutions/04-essential-commands.md#411-certificates)

1. Create your own CA in `/root/ca` with the CN `Lab CA`, valid for 10 years.
2. Create a key and a CSR for `web.lab.local` with the SANs `web.lab.local` and `www.lab.local`.
3. Sign the CSR with the CA for 365 days. The SANs must be in the certificate.
4. Check the chain, the validity period and whether key and certificate belong together.
5. Make lab1 trust the CA system-wide.
