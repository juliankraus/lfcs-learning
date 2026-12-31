# Cheat Sheet

The most important commands per domain. The link under each heading leads to the details.

## Always

```bash
hostname; sudo -i                    # right host? root?
man -k keyword; command --help
systemctl --failed; journalctl -xeu service
findmnt --verify; sshd -t; nginx -t; visudo -c   # check before it hurts
```

## Operations Deployment

[Chapter 1](summary/01-operations-deployment.md)

```bash
sysctl -w k=v; sysctl --system                   # persistent: /etc/sysctl.d/*.conf
ps aux --sort=-%cpu | head; kill, renice -n 5 -p PID
crontab -u user -e; systemctl list-timers; at now + 5 min
apt install | dnf install; dpkg -S | rpm -qf file; dpkg -L | rpm -ql package
virsh list --all; virsh autostart vm; virsh setmem vm 1G --config
docker run -d --name n -p 8080:80 -v /h:/c:ro --restart unless-stopped image
semanage fcontext -a -t type '/path(/.*)?' && restorecon -Rv /path
semanage port -a -t type -p tcp 8888; setsebool -P boolean on
```

## Networking

[Chapter 2](summary/02-networking.md)

```bash
ip -br a; ip r; ip route get TARGET; ss -tulpn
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

[Chapter 3](summary/03-storage.md)

```bash
lsblk -f; blkid; df -hT; findmnt
pvcreate D; vgcreate VG D; lvcreate -n LV -L 1G VG
lvextend -r -L +1G /dev/VG/LV                    # -r takes the filesystem along
mkfs.ext4 | mkfs.xfs; e2fsck -f | xfs_repair     # unmounted!
mkswap D; swapon -a; swapon --show
exportfs -rav; mount -t nfs h:/path /mnt
/etc/auto.master.d/x.autofs + Map; systemctl restart autofs
iostat -xz 1; iotop -o
```

## Essential Commands

[Chapter 4](summary/04-essential-commands.md)

```bash
find P -type f -size +10M -mtime -7 -exec CMD {} +
grep -rEn pattern P; sed -i.bak 's/a/b/g' F; awk -F: '{print $1}' F
tar -czf a.tgz -C / etc; tar -xf a.tgz -C /target
git switch -c B; git merge B; git revert C
systemctl daemon-reload; systemctl enable --now D; systemctl edit D
du -xh --max-depth=1 / | sort -h; df -i; lsof +L1
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout k -out c -subj /CN=N -addext subjectAltName=DNS:N
openssl x509 -in c -noout -text; openssl verify -CAfile ca c
```

## Users and Groups

[Chapter 5](summary/05-users-and-groups.md)

```bash
useradd -m -s /bin/bash -G g u; usermod -aG g u; userdel -r u
chage -l u; chage -M 90 -W 7 u; usermod -L -e 1 u
visudo -f /etc/sudoers.d/x; sudo -l -U u
/etc/profile.d/x.sh; /etc/skel; /etc/security/limits.d/x.conf
setfacl -m u:u:rX P; setfacl -d -m u:u:rX P; getfacl P
/etc/sssd/sssd.conf (600); sssctl config-check; getent passwd u
```

## Common ways to lose points

1. Working on the wrong host
2. Forgetting `enable`, so everything is gone after a reboot
3. `usermod -G` without `-a`
4. Not testing fstab with `mount -a` and `findmnt --verify`
5. `firewall-cmd --permanent` without `--reload`
6. Setting the SELinux label with `chcon` instead of `semanage fcontext`
7. Forgetting `daemon-reload` after changing a unit
