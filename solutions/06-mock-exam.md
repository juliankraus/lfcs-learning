# Mock Exam Solutions

[Tasks](../exercises/06-mock-exam.md)

Evaluate after the reboot. You only get points if the check in the respective solution succeeds.

## Task 1

```bash
find /opt/data -type f -size +2M > /root/a1.txt
grep ERROR /opt/data/app.log > /root/a1-errors.txt
```

**Check:** `a1.txt` contains `f3.bin`, `f4.bin` and `f5.bin`, `a1-errors.txt` has two lines. `f2.bin` is exactly 2 MiB and does not count.

## Task 2

`systemctl status examsvc` shows `203/EXEC`. The cause is the wrong shebang line `#!/bin/bsh`.

```bash
sed -i '1s|.*|#!/bin/bash|' /usr/local/bin/examsvc.sh
systemctl enable --now examsvc
```

**Check:** `systemctl is-active examsvc; systemctl is-enabled examsvc`

## Task 3

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /etc/ssl/private/exam.key -out /etc/ssl/certs/exam.crt \
  -subj '/CN=exam.lab.local' -addext 'subjectAltName=DNS:exam.lab.local'
chmod 600 /etc/ssl/private/exam.key
```

**Check:** `openssl x509 -in /etc/ssl/certs/exam.crt -noout -subject -dates -ext subjectAltName`

## Task 4

```bash
git config --global user.name Lab; git config --global user.email lab@example.com
git init -b main /opt/repo && cd /opt/repo
echo app > app.txt; git add app.txt; git commit -m app
git switch -c dev
echo dev > dev.txt; git add dev.txt; git commit -m dev
git switch main
git merge dev
```

**Check:** `git branch --show-current` reports `main`, `git ls-files` shows both files.

## Task 5

```bash
printf 'net.ipv4.ip_forward = 1\nvm.swappiness = 15\n' > /etc/sysctl.d/99-exam.conf
sysctl --system
```

**Check:** `sysctl net.ipv4.ip_forward vm.swappiness`

## Task 6

`crontab -u tom -e`:

```text
45 23 * * * /usr/bin/date >> /home/tom/date.log
```

**Check:** `crontab -u tom -l`

## Task 7

```bash
docker volume create redisdata
docker run -d --name cache -p 127.0.0.1:6379:6379 \
  -v redisdata:/data --restart unless-stopped redis:alpine
systemctl enable docker
```

**Check:** `docker exec cache redis-cli ping` answers `PONG`, `ss -tln | grep 6379` shows only `127.0.0.1`.

## Task 8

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

**Check:** `curl localhost` outputs `exam`, `getenforce` reports `Enforcing`.

## Task 9

```bash
echo '192.168.56.11 lab2' >> /etc/hosts
timedatectl set-timezone Europe/Berlin
echo 'server ptbtime1.ptb.de iburst prefer' > /etc/chrony/conf.d/exam.conf
systemctl restart chrony; systemctl enable chrony
```

**Check:** `getent hosts lab2`, `timedatectl`, `chronyc sources`

## Task 10

```bash
nmcli con show                                        # find the connection name
nmcli con mod <name> +ipv4.routes "10.99.0.0/16 192.168.56.10"
nmcli con up <name>
```

**Check:** `ip route get 10.99.1.1`

## Task 11

`/etc/ssh/sshd_config.d/10-exam.conf` (replace `<lab-user>`, otherwise you will lock yourself out):

```text
PermitRootLogin no
AllowUsers tom <lab-user>
```

```bash
sshd -t && systemctl restart ssh
```

**Check:** `sshd -T | grep -Ei 'permitrootlogin|allowusers'`

## Task 12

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

**Check:** start `python3 -m http.server 9000 &`, then `curl -k --resolve exam.lab.local:443:127.0.0.1 https://exam.lab.local/`. Without a running backend, `502` would be the correct answer.

## Task 13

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

**Check:** `df -h /data` and `lvs`

## Task 14

```bash
parted -s /dev/vdc mklabel gpt mkpart swap linux-swap 1MiB 1025MiB
partprobe /dev/vdc
mkswap /dev/vdc1
echo "UUID=$(blkid -s UUID -o value /dev/vdc1) none swap sw 0 0" >> /etc/fstab
swapon -a
```

**Check:** `swapon --show`

## Task 15

```bash
apt install -y nfs-kernel-server
echo '/data 192.168.56.0/24(ro,sync,no_subtree_check)' >> /etc/exports
exportfs -rav
systemctl enable --now nfs-server
```

**Check:** `exportfs -v`

## Task 16

```bash
groupadd exam
useradd -m -s /bin/bash -u 2500 -G exam eva
passwd eva
chage -M 45 eva
echo 'eva - nofile 1000' > /etc/security/limits.d/eva.conf
```

**Check:** `id eva`, `chage -l eva`, `su - eva -c 'ulimit -Sn; ulimit -Hn'`

## Task 17

```bash
mkdir -p /data/exchange
chown root:exam /data/exchange
chmod 2770 /data/exchange
setfacl -m u:tom:rx /data/exchange
setfacl -d -m u:tom:rX /data/exchange
```

**Check:** create a file as `eva` and read it as `tom`. `getfacl /data/exchange` shows `default:user:tom:r-x`.

## Evaluation

| Points | Recommendation |
|---|---|
| 85 or more | Ready. Use the killer.sh simulator as a final check. |
| 67 to 84 | Passed, but only just. Review weak domains. |
| below 67 | Go through the exercises of the weak domains again without the solutions. |
