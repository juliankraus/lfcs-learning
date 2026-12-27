# Lösungen 5: Users and Groups

[Übungen](../uebungen/05-users-and-groups.md) · [Zusammenfassung](../zusammenfassung/05-users-and-groups.md)

## 5.1 Benutzer und Gruppen

```bash
groupadd -g 3000 dev
useradd -m -u 3001 -g dev -s /bin/bash clara
passwd clara
useradd -r -s /usr/sbin/nologin appsvc
usermod -aG adm clara
```

**Prüfen:** `id clara` zeigt `uid=3001(clara) gid=3000(dev) groups=3000(dev),4(adm)`.

## 5.2 Passwortregeln

```bash
chage -M 60 -W 10 -E 2027-06-30 clara
chage -d 0 clara
sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS   90/' /etc/login.defs
```

`/etc/login.defs` wirkt nur für neue Benutzer.

**Prüfen:** `chage -l clara`.

Danach als root mit `passwd clara` ein neues Passwort setzen. Sonst verlangt jedes `su - clara` in den folgenden Aufgaben zuerst die Passwortänderung.

## 5.3 sudo

`visudo -f /etc/sudoers.d/dev-cron`:

```text
%dev ALL=(root) NOPASSWD: /usr/bin/systemctl restart cron, /usr/bin/systemctl status --no-pager cron
```

`--no-pager` gehört bewusst dazu: `systemctl status` öffnet sonst einen Pager, aus dem sich unter Umständen eine root-Shell starten lässt. Das Kommando muss genau so eingegeben werden: `sudo systemctl status --no-pager cron`.

**Prüfen:** `visudo -c` und `sudo -l -U clara`.

## 5.4 Profile

```bash
echo 'export LAB_ENV=training' > /etc/profile.d/lab.sh

echo 'Willkommen im Lab' > /etc/skel/WILLKOMMEN.txt
echo "alias ll='ls -la'" >> /etc/skel/.bashrc

mkdir -p /home/clara/bin; chown clara:dev /home/clara/bin
echo 'export PATH="$HOME/bin:$PATH"' >> /home/clara/.bashrc
```

**Prüfen:**

```bash
su - clara -c 'echo $LAB_ENV'
useradd -m -s /bin/bash testneu
ls /home/testneu; tail -1 /home/testneu/.bashrc
userdel -r testneu
```

`PATH` mit einer interaktiven Shell prüfen (`su - clara`, dann `echo $PATH`), weil Ubuntu die `.bashrc` in nicht interaktiven Shells vorzeitig beendet.

## 5.5 Limits

`/etc/security/limits.d/lab.conf`:

```text
clara  soft  nofile  2048
clara  hard  nofile  4096
@dev   -     nproc   150
```

**Prüfen:** `su - clara -c 'ulimit -Sn; ulimit -Hn; ulimit -u'` gibt `2048`, `4096` und `150` aus.

## 5.6 ACLs

```bash
useradd -m pruefer
mkdir -p /srv/projekt
chown root:dev /srv/projekt; chmod 770 /srv/projekt

setfacl -R -m u:pruefer:rX,g:dev:rwX /srv/projekt
setfacl -R -d -m u:pruefer:rX,g:dev:rwX /srv/projekt
```

**Prüfen:**

```bash
su - clara -c 'echo hallo > /srv/projekt/a.txt'
su - pruefer -c 'cat /srv/projekt/a.txt'             # klappt
su - pruefer -c 'echo x >> /srv/projekt/a.txt'       # Permission denied
getfacl /srv/projekt/a.txt
```

**Zu 3:** Bei vorhandener ACL ändert `chmod g-w` die **Maske** auf `r--`. Dadurch verlieren die Mitglieder von `dev` das Schreibrecht, `getfacl` zeigt `#effective:r--`. `pruefer` ist nicht betroffen, weil dort nur Lesen erlaubt war, und auch der Eigentümer nicht, weil die Maske für ihn nicht gilt. Rückgängig: `setfacl -m m::rw /srv/projekt/a.txt`.

## 5.7 Konto sperren

```bash
usermod -L -e 1 clara              # Passwort sperren und Konto ablaufen lassen
usermod -U -e 2027-06-30 clara     # entsperren, Ablaufdatum aus 5.2 wiederherstellen
```

`-L` allein sperrt nur das Passwort. Erst das Ablaufdatum verhindert auch den Login per Schlüssel.

**Prüfen:** `chage -l clara`, und `passwd -S clara` zeigt `L` (gesperrt) oder `P` (nutzbar).

## 5.8 LDAP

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

**Prüfen:**

```bash
grep sss /etc/nsswitch.conf
ldapsearch -x -ZZ -H ldap://ldap.lab.local -b dc=lab,dc=local uid
getent passwd <ldap-benutzer>
su - <ldap-benutzer>
```

`-ZZ` erzwingt StartTLS. Bei Fehlern zuerst `journalctl -u sssd` und `sssctl domain-status lab` ansehen, nach Änderungen `sss_cache -E` ausführen.
