# Solutions 4: Essential Commands

[Exercises](../exercises/04-essential-commands.md) · [Summary](../summary/04-essential-commands.md)

## 4.1 Finding files

[Back to the exercise](../exercises/04-essential-commands.md#41-finding-files-easy)

```bash
find /usr -type f -size +20M > /root/large.txt
find /usr -type f -perm -4000 > /root/suid.txt
mkdir -p /root/conf
find /etc -maxdepth 1 -type f -name '*.conf' -exec cp -p -t /root/conf {} +
```

**Check:** `ls -l $(head -1 /root/suid.txt)` shows an `s` in the permissions.

## 4.2 Processing text

[Back to the exercise](../exercises/04-essential-commands.md#42-processing-text-medium)

```bash
awk -F: '$3 >= 1000 {print $1}' /etc/passwd | sort
grep -Ev '^\s*(#|$)' /etc/ssh/sshd_config
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn
cp /etc/ssh/sshd_config /root/sshd_test
sed -i.orig 's/yes/no/g' /root/sshd_test
```

`nobody` also appears because it has UID 65534. With `$3 >= 1000 && $3 < 65534` it is excluded.

**Check:** `diff /root/sshd_test.orig /root/sshd_test`.

## 4.3 Permissions and links

[Back to the exercise](../exercises/04-essential-commands.md#43-permissions-and-links-easy)

```bash
groupadd team
mkdir /srv/team
chown root:team /srv/team
chmod 3770 /srv/team          # 2 = SGID, 1 = sticky bit

ln /root/large.txt /root/hard
ln -s /root/large.txt /root/soft
```

After the original is deleted, the hard link still returns the content, because the data only disappears with the last link. The symlink dangles.

**Check:** `ls -ld /srv/team` shows `drwxrws--T`.

## 4.4 Archives

[Back to the exercise](../exercises/04-essential-commands.md#44-archives-easy)

```bash
tar -cJf /root/etc.tar.xz -C / etc
mkdir -p /tmp/restore
tar -xf /root/etc.tar.xz -C /tmp/restore etc/hostname
```

**Check:** `cat /tmp/restore/etc/hostname`.

## 4.5 Git

[Back to the exercise](../exercises/04-essential-commands.md#45-git-medium)

```bash
git config --global user.name "Lab"; git config --global user.email "lab@example.com"
git init -b main /root/project && cd /root/project
echo 'Version 1' > README.md
git add README.md && git commit -m 'First version'

git switch -c feature
echo 'Version 2 feature' > README.md && git commit -am 'Feature'

git switch main
echo 'Version 2 main' > README.md && git commit -am 'Main'

git merge feature                      # reports a conflict
echo 'Version 2' > README.md
git add README.md && git commit -m 'Merge feature'

echo '*.log' > .gitignore
git add .gitignore && git commit -m 'Ignore logs'

git revert --no-edit HEAD
```

**Check:** `git log --oneline --graph` shows the merge, `git status` is clean.

## 4.6 Your own service

[Back to the exercise](../exercises/04-essential-commands.md#46-your-own-service-medium)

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

**Check:** `journalctl -u tick -f`. Then `systemctl kill -s SIGKILL tick`: after 3 seconds the service is running again.

systemd warns about `User=nobody` because several services may share this account. In production, use a dedicated system account or `DynamicUser=yes`.

## 4.7 Broken service

[Back to the exercise](../exercises/04-essential-commands.md#47-broken-service-medium)

`systemctl status broken` shows `217/USER`: the user is missing. After fixing that, `203/EXEC` follows: the script is not executable.

```bash
sed -i 's/^User=.*/User=nobody/' /etc/systemd/system/broken.service
chmod 755 /opt/broken/start.sh
systemctl daemon-reload
systemctl enable --now broken
```

Permanent also means `enable`, which was missing as well.

**Check:** `systemctl is-active broken` and `systemctl is-enabled broken`.

## 4.8 Limiting a service

[Back to the exercise](../exercises/04-essential-commands.md#48-limiting-a-service-medium)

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

**Check:** `MemoryMax=67108864`, `CPUQuotaPerSecUSec=200ms`, `LimitNOFILE=1024`.

## 4.9 Full disk

[Back to the exercise](../exercises/04-essential-commands.md#49-full-disk-medium)

```bash
lsof +L1 /mnt/full           # tail keeps the deleted file open
kill <pid>                   # PID from the output
df -h /mnt/full
```

The space is only freed once no process has the file open any more. For a real service, `systemctl restart` or `reload` is usually enough.

Clean up: `umount /mnt/full; rm /root/full.img`

## 4.10 Performance and logs

[Back to the exercise](../exercises/04-essential-commands.md#410-performance-and-logs-easy)

```bash
journalctl -p err -b
mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\nSystemMaxUse=200M\n' > /etc/systemd/journald.conf.d/lab.conf
systemctl restart systemd-journald
journalctl --disk-usage
```

| Bottleneck | Signs in `vmstat 1` |
|---|---|
| CPU | `r` permanently above the number of cores, `id` near 0 |
| RAM | `si` and `so` permanently above 0 |
| Disk | `wa` high, `b` above 0 |

**Check:** `/var/log/journal` exists.

## 4.11 Certificates

[Back to the exercise](../exercises/04-essential-commands.md#411-certificates-hard)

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

Without `-copy_extensions copy`, the SANs are missing from the certificate. With older OpenSSL versions, use `-extfile <(echo 'subjectAltName=DNS:web.lab.local,DNS:www.lab.local')` instead.

**Check:** `openssl verify web.crt` reports `OK` even without `-CAfile`, and the two hashes are equal.
