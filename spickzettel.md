# Spickzettel

Die wichtigsten Kommandos je Domäne. Details stehen in der [Zusammenfassung](README.md#inhalt).

## Immer

```bash
hostname; sudo -i                    # richtiger Host? root?
man -k begriff; kommando --help
systemctl --failed; journalctl -xeu dienst
findmnt --verify; sshd -t; nginx -t; visudo -c   # prüfen, bevor es weh tut
```

## Operations Deployment

```bash
sysctl -w k=v; sysctl --system                   # dauerhaft: /etc/sysctl.d/*.conf
ps aux --sort=-%cpu | head; kill, renice -n 5 -p PID
crontab -u user -e; systemctl list-timers; at now + 5 min
apt install | dnf install; dpkg -S | rpm -qf datei; dpkg -L | rpm -ql paket
virsh list --all; virsh autostart vm; virsh setmem vm 1G --config
docker run -d --name n -p 8080:80 -v /h:/c:ro --restart unless-stopped image
semanage fcontext -a -t typ '/pfad(/.*)?' && restorecon -Rv /pfad
semanage port -a -t typ -p tcp 8888; setsebool -P boolean on
```

## Networking

```bash
ip -br a; ip r; ip route get ZIEL; ss -tulpn
netplan try                                      # Ubuntu, /etc/netplan/*.yaml
nmcli con mod N ipv4.addresses A/24 ipv4.method manual; nmcli con up N   # RHEL
hostnamectl set-hostname N; getent hosts N; dig +short N
timedatectl set-timezone Europe/Berlin; chronyc sources
ssh-keygen -t ed25519; ssh-copy-id u@h; ssh -L 8080:localhost:80 h
nft -c -f /etc/nftables.conf; nft list ruleset
firewall-cmd --permanent --add-service=http; firewall-cmd --reload
tcpdump -ni any port 80; nc -zv host port
```

## Storage

```bash
lsblk -f; blkid; df -hT; findmnt
pvcreate D; vgcreate VG D; lvcreate -n LV -L 1G VG
lvextend -r -L +1G /dev/VG/LV                    # -r nimmt das Dateisystem mit
mkfs.ext4 | mkfs.xfs; e2fsck -f | xfs_repair     # ausgehängt!
mkswap D; swapon -a; swapon --show
exportfs -rav; mount -t nfs h:/pfad /mnt
/etc/auto.master.d/x.autofs + Map; systemctl restart autofs
iostat -xz 1; iotop -o
```

## Essential Commands

```bash
find P -type f -size +10M -mtime -7 -exec CMD {} +
grep -rEn muster P; sed -i.bak 's/a/b/g' F; awk -F: '{print $1}' F
tar -czf a.tgz -C / etc; tar -xf a.tgz -C /ziel
git switch -c B; git merge B; git revert C
systemctl daemon-reload; systemctl enable --now D; systemctl edit D
du -xh --max-depth=1 / | sort -h; df -i; lsof +L1
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout k -out c -subj /CN=N -addext subjectAltName=DNS:N
openssl x509 -in c -noout -text; openssl verify -CAfile ca c
```

## Users and Groups

```bash
useradd -m -s /bin/bash -G g u; usermod -aG g u; userdel -r u
chage -l u; chage -M 90 -W 7 u; usermod -L -e 1 u
visudo -f /etc/sudoers.d/x; sudo -l -U u
/etc/profile.d/x.sh; /etc/skel; /etc/security/limits.d/x.conf
setfacl -m u:u:rX P; setfacl -d -m u:u:rX P; getfacl P
/etc/sssd/sssd.conf (600); sssctl config-check; getent passwd u
```

## Häufige Punktverluste

1. Auf dem falschen Host gearbeitet
2. `enable` vergessen, nach dem Neustart ist alles weg
3. `usermod -G` ohne `-a`
4. fstab nicht mit `mount -a` und `findmnt --verify` getestet
5. `firewall-cmd --permanent` ohne `--reload`
6. SELinux-Label mit `chcon` statt `semanage fcontext` gesetzt
7. `daemon-reload` nach geänderter Unit vergessen
