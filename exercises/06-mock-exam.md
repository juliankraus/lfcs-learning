# Mock Exam

[Solutions](../solutions/06-mock-exam.md)

**Rules**

- 2 hours, 17 tasks
- Only man pages and `/usr/share/doc`, no notes
- All changes must survive a reboot unless stated otherwise
- The passing score is 67 points

**Setup**

1. Reset both VMs to the snapshot.
2. Wipe the extra disks.
3. Run this script on lab1:

```bash
apt update && apt install -y nginx acl sysstat git lvm2 docker.io chrony
useradd -m -s /bin/bash tom
mkdir -p /opt/data && for i in 1 2 3 4 5; do head -c ${i}M /dev/urandom > /opt/data/f$i.bin; done
printf 'INFO start\nERROR disk\nINFO ok\nERROR net\nWARN temp\n' > /opt/data/app.log
cat > /etc/systemd/system/examsvc.service <<'EOT'
[Unit]
Description=Exam service
[Service]
ExecStart=/usr/local/bin/examsvc.sh
Restart=no
[Install]
WantedBy=multi-user.target
EOT
printf '#!/bin/bsh\nexec sleep infinity\n' > /usr/local/bin/examsvc.sh
chmod 755 /usr/local/bin/examsvc.sh
systemctl daemon-reload
```

## Tasks

Work on one task at a time. Skip a task if you get stuck and come back later.

### Task 1

**lab1** · Essential · 5 points

- [ ] Write all files under `/opt/data` larger than 2 MiB, with their full path, to `/root/a1.txt`.
- [ ] Write all `ERROR` lines from `app.log` to `/root/a1-errors.txt`.

### Task 2

**lab1** · Essential · 5 points

The `examsvc` service does not start.

- [ ] Fix the error.
- [ ] It should be running and start at boot.

### Task 3

**lab1** · Essential · 5 points

- [ ] Create a self-signed certificate `/etc/ssl/certs/exam.crt` with the key `/etc/ssl/private/exam.key` (RSA 2048, unencrypted, 365 days, CN and SAN `exam.lab.local`).

### Task 4

**lab1** · Essential · 5 points

- [ ] Create a Git repository with the branch `main` in `/opt/repo`.
- [ ] Commit a file `app.txt`, create the branch `dev`, commit `dev.txt` there and merge `dev` into `main`.

### Task 5

**lab1** · Operations · 6 points

- [ ] Set `net.ipv4.ip_forward=1` and `vm.swappiness=15` persistently in `/etc/sysctl.d/99-exam.conf`, effective immediately.

### Task 6

**lab1** · Operations · 6 points

- [ ] `tom` should run `/usr/bin/date >> /home/tom/date.log` via cron every day at 23:45.

### Task 7

**lab1** · Operations · 7 points

- [ ] Start a container `cache` from `redis:alpine`, port 6379 on `127.0.0.1` only, with the named volume `redisdata` at `/data`, which starts automatically after a reboot.

### Task 8

**lab2** · Operations · 6 points

- [ ] With SELinux active, Apache should serve content from `/exam/www` on port 80.

### Task 9

**lab1** · Networking · 6 points

- [ ] Configure lab1 so that `lab2` can be resolved without DNS.
- [ ] Set the time zone to `Europe/Berlin` and use `ptbtime1.ptb.de` as an additional preferred time source.

### Task 10

**lab2** · Networking · 6 points

- [ ] Create a persistent route to `10.99.0.0/16` through `192.168.56.10`.

### Task 11

**lab1** · Networking · 7 points

- [ ] Forbid root logins over SSH and allow only `tom` and your lab user.

### Task 12

**lab1** · Networking · 6 points

- [ ] nginx should accept requests for `exam.lab.local` on port 443 with the certificate from task 3 and pass them on to `http://127.0.0.1:9000`.

### Task 13

**lab1** · Storage · 8 points

- [ ] Create the VG `vgexam` from `/dev/vdb` and the LV `lvdata` with 1 GiB, ext4, mounted under `/data`.
- [ ] Then grow it to 1.5 GiB including the filesystem.

### Task 14

**lab1** · Storage · 6 points

- [ ] Create a 1 GiB swap partition on `/dev/vdc` and activate it by UUID.

### Task 15

**lab1** · Storage · 6 points

- [ ] Export `/data` read-only over NFS to `192.168.56.0/24`.

### Task 16

**lab1** · Users · 5 points

- [ ] Create the group `exam` and the user `eva` (UID 2500, supplementary group `exam`).
- [ ] The password expires after 45 days, at most 1000 open files (hard and soft).

### Task 17

**lab1** · Users · 5 points

- [ ] `/data/exchange` belongs to `root:exam` with permissions `2770`.
- [ ] `tom` gets read access through an ACL, including to future files.

Total: 100 points. At the end, reboot both VMs and only then evaluate.
