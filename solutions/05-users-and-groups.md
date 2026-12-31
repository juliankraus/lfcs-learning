# Solutions 5: Users and Groups

[Exercises](../exercises/05-users-and-groups.md) · [Summary](../summary/05-users-and-groups.md)

## 5.1 Users and groups

[Back to the exercise](../exercises/05-users-and-groups.md#51-users-and-groups-easy)

```bash
groupadd -g 3000 dev
useradd -m -u 3001 -g dev -s /bin/bash clara
passwd clara
useradd -r -s /usr/sbin/nologin appsvc
usermod -aG adm clara
```

**Check:** `id clara` shows `uid=3001(clara) gid=3000(dev) groups=3000(dev),4(adm)`.

## 5.2 Password rules

[Back to the exercise](../exercises/05-users-and-groups.md#52-password-rules-easy)

```bash
chage -M 60 -W 10 -E 2027-06-30 clara
chage -d 0 clara
sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS   90/' /etc/login.defs
```

`/etc/login.defs` only affects new users.

**Check:** `chage -l clara`.

Then set a new password as root with `passwd clara`. Otherwise every `su - clara` in the following exercises first demands the password change.

## 5.3 sudo

[Back to the exercise](../exercises/05-users-and-groups.md#53-sudo-medium)

`visudo -f /etc/sudoers.d/dev-cron`:

```text
%dev ALL=(root) NOPASSWD: /usr/bin/systemctl restart cron, /usr/bin/systemctl status --no-pager cron
```

`--no-pager` is included on purpose: `systemctl status` otherwise opens a pager from which a root shell might be started. The command must be entered exactly like this: `sudo systemctl status --no-pager cron`.

**Check:** `visudo -c` and `sudo -l -U clara`.

## 5.4 Profiles

[Back to the exercise](../exercises/05-users-and-groups.md#54-profiles-medium)

```bash
echo 'export LAB_ENV=training' > /etc/profile.d/lab.sh

echo 'Welcome to the lab' > /etc/skel/WELCOME.txt
echo "alias ll='ls -la'" >> /etc/skel/.bashrc

mkdir -p /home/clara/bin; chown clara:dev /home/clara/bin
echo 'export PATH="$HOME/bin:$PATH"' >> /home/clara/.bashrc
```

**Check:**

```bash
su - clara -c 'echo $LAB_ENV'
useradd -m -s /bin/bash testnew
ls /home/testnew; tail -1 /home/testnew/.bashrc
userdel -r testnew
```

Check `PATH` with an interactive shell (`su - clara`, then `echo $PATH`), because on Ubuntu the `.bashrc` exits early in non-interactive shells.

## 5.5 Limits

[Back to the exercise](../exercises/05-users-and-groups.md#55-limits-medium)

`/etc/security/limits.d/lab.conf`:

```text
clara  soft  nofile  2048
clara  hard  nofile  4096
@dev   -     nproc   150
```

**Check:** `su - clara -c 'ulimit -Sn; ulimit -Hn; ulimit -u'` outputs `2048`, `4096` and `150`.

## 5.6 ACLs

[Back to the exercise](../exercises/05-users-and-groups.md#56-acls-medium)

```bash
useradd -m auditor
mkdir -p /srv/project
chown root:dev /srv/project; chmod 770 /srv/project

setfacl -R -m u:auditor:rX,g:dev:rwX /srv/project
setfacl -R -d -m u:auditor:rX,g:dev:rwX /srv/project
```

**Check:**

```bash
su - clara -c 'echo hello > /srv/project/a.txt'
su - auditor -c 'cat /srv/project/a.txt'             # works
su - auditor -c 'echo x >> /srv/project/a.txt'       # Permission denied
getfacl /srv/project/a.txt
```

**On 3:** if an ACL exists, `chmod g-w` changes the **mask** to `r--`. As a result, members of `dev` lose write permission, and `getfacl` shows `#effective:r--`. `auditor` is not affected because only reading was allowed anyway, and neither is the owner, because the mask does not apply to the owner. To undo it: `setfacl -m m::rw /srv/project/a.txt`.

## 5.7 Locking an account

[Back to the exercise](../exercises/05-users-and-groups.md#57-locking-an-account-easy)

```bash
usermod -L -e 1 clara              # lock the password and expire the account
usermod -U -e 2027-06-30 clara     # unlock, restore the expiry date from 5.2
```

`-L` alone only locks the password. Only the expiry date also prevents login with a key.

**Check:** `chage -l clara`, and `passwd -S clara` shows `L` (locked) or `P` (usable).

## 5.8 LDAP

[Back to the exercise](../exercises/05-users-and-groups.md#58-ldap-hard)

```bash
apt install -y sssd sssd-ldap sssd-tools libnss-sss libpam-sss ldap-utils
cat > /etc/sssd/sssd.conf <<'CONF'
[sssd]
services = nss, pam
domains = lab

[domain/lab]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://ldap.lab.local
ldap_search_base = dc=lab,dc=local
ldap_id_use_start_tls = true
ldap_tls_cacert = /etc/ssl/certs/lab-ca.pem
cache_credentials = true
CONF
chown root:root /etc/sssd/sssd.conf
chmod 600 /etc/sssd/sssd.conf
sssctl config-check
pam-auth-update --enable mkhomedir
systemctl enable sssd; systemctl restart sssd
```

**Check:**

```bash
grep sss /etc/nsswitch.conf
ldapsearch -x -ZZ -H ldap://ldap.lab.local -b dc=lab,dc=local uid
getent passwd <ldap-user>
su - <ldap-user>
```

`-ZZ` enforces StartTLS. If there are errors, look at `journalctl -u sssd` and `sssctl domain-status lab` first, and run `sss_cache -E` after changes.
