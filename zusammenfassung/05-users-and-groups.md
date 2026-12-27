# Kapitel 5: Users and Groups (10 %)

Offizielle Kompetenzen:

1. [Lokale Benutzer und Gruppen verwalten](#1-lokale-benutzer-und-gruppen)
2. [Persönliche und systemweite Umgebungsprofile](#2-umgebungsprofile)
3. [Ressourcenlimits für Benutzer](#3-ressourcenlimits)
4. [ACLs konfigurieren](#4-acls)
5. [LDAP-Benutzer und -Gruppen einbinden](#5-ldap)

---

## 1. Lokale Benutzer und Gruppen

**Was ist das?** Konten stehen in vier Dateien:

| Datei | Inhalt |
|---|---|
| `/etc/passwd` | `name:x:UID:GID:Kommentar:Home:Shell` |
| `/etc/shadow` | Passwort-Hash und Ablaufdaten, nur für root lesbar |
| `/etc/group` | Gruppen und zusätzliche Mitglieder |
| `/etc/gshadow` | Gruppenpasswörter und Gruppenadministratoren |

Menschliche Benutzer beginnen üblicherweise bei UID 1000, Systemkonten liegen darunter. Standardwerte stehen in `/etc/login.defs` und `/etc/default/useradd`, die Vorlage für Home-Verzeichnisse in `/etc/skel`.

**Use Cases:** Mitarbeiter anlegen, ein Dienstkonto ohne Login einrichten, Passwortablauf erzwingen, ein Konto sperren.

```bash
useradd -m -s /bin/bash -c "Anna Schmidt" anna   # -m legt das Home an
useradd -u 1500 -g dev -G docker,wheel max       # UID, primäre und weitere Gruppen
useradd -r -s /usr/sbin/nologin dienst           # Systemkonto ohne Login
passwd anna
echo 'anna:Geheim123!' | chpasswd                # nicht interaktiv

usermod -aG dev anna          # Gruppe HINZUFÜGEN
usermod -s /bin/zsh anna      # Shell ändern
usermod -d /srv/anna -m anna  # Home verschieben
usermod -l neu alt            # umbenennen
usermod -L anna; usermod -U anna                 # Passwort sperren / entsperren
usermod -e 2027-12-31 anna                       # Ablaufdatum des Kontos
userdel -r anna                                  # samt Home und Mailspool löschen

groupadd -g 2000 dev; groupmod -n neu alt; groupdel dev
gpasswd -a anna dev; gpasswd -d anna dev         # Mitglied hinzufügen / entfernen
id anna; groups anna; getent passwd anna; getent group dev
```

**Passwortalterung** mit `chage`:

```bash
chage -l anna                       # anzeigen
chage -M 90 -m 7 -W 14 anna         # maximal 90, mindestens 7 Tage, 14 Tage Warnung
chage -d 0 anna                     # Änderung beim nächsten Login erzwingen
chage -E 2027-12-31 anna            # Konto läuft ab
```

**sudo**

```bash
visudo -f /etc/sudoers.d/dev        # prüft die Syntax vor dem Speichern
visudo -c                           # alle Dateien prüfen
sudo -l -U anna                     # Rechte eines Benutzers anzeigen
```

```text
anna   ALL=(ALL:ALL) ALL
%dev   ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

Die Administratorengruppe heißt `sudo` bei Debian/Ubuntu und `wheel` bei RHEL.

**Stolperfallen**

- `usermod -G` **ohne** `-a` ersetzt alle zusätzlichen Gruppen.
- Neue Gruppen wirken erst nach erneutem Login oder mit `newgrp dev`.
- `usermod -L` sperrt nur das Passwort. Login per SSH-Schlüssel kann weiter funktionieren. Vollständig sperren: `usermod -L -e 1 anna`.
- `useradd` legt unter Debian/Ubuntu ohne `-m` kein Home an und setzt oft `/bin/sh`. `adduser` ist dort das interaktive Hilfsskript.
- Dateien in `/etc/sudoers.d/`, deren Name einen Punkt enthält oder auf `~` endet, werden ignoriert.

---

## 2. Umgebungsprofile

**Was ist das?** Dateien, die beim Start der Shell Variablen, Pfade und Aliase setzen.

| Datei | Geltung | Gelesen von |
|---|---|---|
| `/etc/environment` | systemweit, nur `NAME=wert` | PAM beim Login |
| `/etc/profile`, `/etc/profile.d/*.sh` | systemweit | Login-Shells |
| `/etc/bash.bashrc` (Debian), `/etc/bashrc` (RHEL) | systemweit | interaktive Bash |
| `~/.bash_profile`, sonst `~/.bash_login`, sonst `~/.profile` | Benutzer | Login-Shell, nur die erste vorhandene |
| `~/.bashrc` | Benutzer | interaktive Nicht-Login-Shell |
| `~/.bash_logout` | Benutzer | Ende der Login-Shell |
| `/etc/skel/` | Vorlage | wird beim Anlegen neuer Benutzer kopiert |

**Use Cases:** Proxy oder `JAVA_HOME` für alle setzen, `PATH` erweitern, Standard-Aliase für neue Benutzer.

```bash
echo 'export EDITOR=vim' > /etc/profile.d/editor.sh    # systemweit
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc      # persönlich
source ~/.bashrc                                       # sofort anwenden
env; printenv PATH; export VAR=wert; unset VAR
su - anna                                              # Login-Shell, lädt das Profil
su anna                                                # keine Login-Shell
```

**Stolperfallen**

- Dateien in `/etc/profile.d/` müssen auf `.sh` enden, Ausführungsrechte sind nicht nötig.
- Änderungen in `/etc/skel` wirken nur für **neue** Benutzer.
- Ohne `export` sehen Kindprozesse die Variable nicht.

---

## 3. Ressourcenlimits

**Was ist das?** Begrenzungen pro Benutzersitzung, gesetzt durch das PAM-Modul `pam_limits`.

**Use Cases:** Fork-Bomben verhindern, einer Datenbank mehr offene Dateien erlauben, parallele Logins begrenzen.

`/etc/security/limits.conf` oder besser eine Datei in `/etc/security/limits.d/*.conf`:

```text
# <domain>  <type>  <item>      <value>
anna        soft    nofile      4096
anna        hard    nofile      8192
@dev        hard    nproc       200
*           hard    core        0
@studenten  -       maxlogins   2
```

- `soft` darf der Benutzer selbst bis `hard` erhöhen, `-` setzt beide.
- `@gruppe` gilt für eine Gruppe, `*` für alle außer root.

| Item | Bedeutung |
|---|---|
| `nofile` | offene Dateien |
| `nproc` | Prozesse |
| `fsize` | maximale Dateigröße in KB |
| `as` | Adressraum in KB |
| `cpu` | CPU-Zeit in Minuten |
| `maxlogins` | parallele Logins |

```bash
ulimit -a                         # alle Limits der aktuellen Shell
ulimit -Sn; ulimit -Hn            # offene Dateien, soft und hard
ulimit -n 4096                    # nur für diese Shell
su - anna -c 'ulimit -Hn'         # als Benutzer prüfen
```

**Stolperfalle:** wirkt erst bei neuer Anmeldung und nicht für systemd-Dienste (dort `LimitNOFILE=`, siehe [Kapitel 4](04-essential-commands.md#4-grenzen-constraints-von-anwendungen-und-diensten)).

---

## 4. ACLs

**Was ist das?** Access Control Lists erweitern die klassischen Rechte um Einträge für beliebig viele Benutzer und Gruppen.

**Use Cases:** Ein einzelner Benutzer braucht Lesezugriff, ohne in die Gruppe aufgenommen zu werden. In einem Projektordner sollen neue Dateien automatisch die richtigen Rechte bekommen.

```bash
getfacl datei
setfacl -m u:anna:rw datei            # Benutzer
setfacl -m g:dev:rx verzeichnis       # Gruppe
setfacl -R -m g:dev:rwX /srv/projekt  # rekursiv, X nur für Verzeichnisse und Programme
setfacl -d -m g:dev:rwX /srv/projekt  # Default-ACL: Vererbung an neue Einträge
setfacl -x u:anna datei               # Eintrag entfernen
setfacl -k verzeichnis                # Default-ACL entfernen
setfacl -b datei                      # alle ACLs entfernen
getfacl quelle | setfacl --set-file=- ziel   # ACL kopieren
```

Ein `+` am Ende der Rechte in `ls -l` zeigt an, dass eine ACL existiert.

**Maske:** Die `mask` begrenzt die wirksamen Rechte aller benannten Benutzer, aller Gruppen und der besitzenden Gruppe. `getfacl` zeigt dann `#effective:`. Ein `chmod` auf die Gruppenrechte ändert bei vorhandener ACL die Maske.

**Stolperfallen**

- Eine Default-ACL gilt nur für neue Dateien. Für vorhandene zusätzlich `-R -m` ausführen.
- Der Benutzer braucht `x` auf allen übergeordneten Verzeichnissen.
- `cp` ohne `-a` oder `--preserve=all` und `tar` ohne `--acls` übernehmen keine ACLs.

---

## 5. LDAP

**Was ist das?** Ein zentrales Verzeichnis für Benutzer und Gruppen. Auf dem Client übernimmt meist **SSSD** Abfrage, Anmeldung und Zwischenspeicherung.

**Use Cases:** ein Konto für alle Server, zentrale Gruppenverwaltung, Login auch bei kurzzeitig nicht erreichbarem LDAP-Server.

**Zusammenspiel:** NSS (`/etc/nsswitch.conf`) beantwortet „Wer ist dieser Benutzer?“, PAM (`/etc/pam.d/`) beantwortet „Darf er sich anmelden?“. Beide fragen SSSD.

### Einrichtung

```bash
apt install sssd sssd-ldap sssd-tools libnss-sss libpam-sss ldap-utils   # Debian/Ubuntu
dnf install sssd sssd-ldap sssd-tools oddjob-mkhomedir openldap-clients  # RHEL
```

`/etc/sssd/sssd.conf`:

```ini
[sssd]
services = nss, pam
domains = example

[domain/example]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_id_use_start_tls = true
ldap_tls_cacert = /etc/ssl/certs/example-ca.crt
cache_credentials = true
```

```bash
chown root:root /etc/sssd/sssd.conf
chmod 600 /etc/sssd/sssd.conf          # sonst startet SSSD nicht
sssctl config-check
systemctl enable --now sssd

# Home-Verzeichnis beim ersten Login anlegen
pam-auth-update --enable mkhomedir                                         # Debian/Ubuntu
authselect select sssd with-mkhomedir --force                              # RHEL
systemctl enable --now oddjobd                                             # RHEL
```

In `/etc/nsswitch.conf` muss `sss` stehen:

```text
passwd: files systemd sss
group:  files systemd sss
shadow: files sss
```

### Prüfen

```bash
ldapsearch -x -H ldap://ldap.example.com -b dc=example,dc=com '(uid=anna)'
getent passwd anna; id anna
sssctl domain-status example
sss_cache -E                           # Cache für ungültig erklären
journalctl -u sssd
```

**Stolperfallen**

- `getent passwd` ohne Namen listet LDAP-Benutzer standardmäßig nicht auf (`enumerate = false`). Immer mit Namen prüfen.
- SSSD meldet Benutzer nicht über unverschlüsseltes LDAP an. TLS oder `ldaps://` ist für die Anmeldung nötig.
- Ältere Alternative: `nslcd` mit `libnss-ldapd` und `libpam-ldapd`, konfiguriert in `/etc/nslcd.conf`.
