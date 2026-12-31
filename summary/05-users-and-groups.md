# Chapter 5: Users and Groups (10%)

Official competencies:

1. [Manage local users and groups](#1-local-users-and-groups)
2. [Personal and system-wide environment profiles](#2-environment-profiles)
3. [Resource limits for users](#3-resource-limits)
4. [Configure ACLs](#4-acls)
5. [Integrate LDAP users and groups](#5-ldap)

---

## 1. Local users and groups

```mermaid
flowchart LR
  A["useradd<br/>create"] --> B["passwd<br/>set a password"] --> C["usermod<br/>change"] --> D["usermod -L -e 1<br/>lock"] --> E["userdel -r<br/>delete"]
```

> [!TIP]
> **Start here**
>
> - `useradd -m -s /bin/bash anna`: create
> - `usermod -aG dev anna`: add to a group, never forget the `-a`
> - `id anna`: check
> - `chage -l anna`: show the password rules
> - `visudo -f /etc/sudoers.d/dev`: grant sudo rights safely

**What is it?** Accounts are stored in four files:

| File | Contents |
|---|---|
| `/etc/passwd` | `name:x:UID:GID:comment:home:shell` |
| `/etc/shadow` | password hash and expiry data, readable by root only |
| `/etc/group` | groups and supplementary members |
| `/etc/gshadow` | group passwords and group administrators |

Human users usually start at UID 1000, system accounts are below that. Defaults are in `/etc/login.defs` and `/etc/default/useradd`, the template for home directories is in `/etc/skel`.

**Use cases:** create an employee account, set up a service account without login, enforce password expiry, lock an account.

**Create**

```bash
useradd -m -s /bin/bash -c "Anna Schmidt" anna   # -m creates the home directory
useradd -u 1500 -g dev -G docker,wheel max       # UID, primary and additional groups
useradd -r -s /usr/sbin/nologin svcuser          # system account without login
passwd anna
echo 'anna:Secret123!' | chpasswd                # non-interactive
```

**Change, lock, delete**

```bash
usermod -aG dev anna          # ADD a group
usermod -s /bin/zsh anna      # change the shell
usermod -d /srv/anna -m anna  # move the home directory
usermod -l new old            # rename
usermod -L anna; usermod -U anna                 # lock / unlock the password
usermod -e 2027-12-31 anna                       # expiry date of the account
userdel -r anna                                  # delete including home and mail spool
```

**Groups and checks**

```bash
groupadd -g 2000 dev; groupmod -n new old; groupdel dev
gpasswd -a anna dev; gpasswd -d anna dev         # add / remove a member
id anna; groups anna; getent passwd anna; getent group dev
```

**Password aging** with `chage`:

```bash
chage -l anna                       # display
chage -M 90 -m 7 -W 14 anna         # maximum 90, minimum 7 days, 14 days warning
chage -d 0 anna                     # force a change at the next login
chage -E 2027-12-31 anna            # account expires
```

**sudo**

```bash
visudo -f /etc/sudoers.d/dev        # checks the syntax before saving
visudo -c                           # check all files
sudo -l -U anna                     # show a user's privileges
```

```text
anna   ALL=(ALL:ALL) ALL
%dev   ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

The administrators' group is called `sudo` on Debian/Ubuntu and `wheel` on RHEL.

> [!WARNING]
> **Pitfalls**
>
> - `usermod -G` **without** `-a` replaces all supplementary groups.
> - New groups only take effect after logging in again or with `newgrp dev`.
> - `usermod -L` only locks the password. Login with an SSH key may still work. Lock completely: `usermod -L -e 1 anna`.
> - On Debian/Ubuntu, `useradd` without `-m` does not create a home directory and often sets `/bin/sh`. `adduser` is the interactive helper script there.
> - Files in `/etc/sudoers.d/` whose names contain a dot or end in `~` are ignored.

**Practise now:** [5.1 Users and groups](../exercises/05-users-and-groups.md#51-users-and-groups-easy) · [5.2 Password rules](../exercises/05-users-and-groups.md#52-password-rules-easy) · [5.3 sudo](../exercises/05-users-and-groups.md#53-sudo-medium) · [5.7 Locking an account](../exercises/05-users-and-groups.md#57-locking-an-account-easy)

---

## 2. Environment profiles

**What is it?** Files that set variables, paths and aliases when the shell starts.

```mermaid
flowchart TD
  A{"How was the<br/>shell started?"} -- "login, ssh, su -" --> B["/etc/profile<br/>/etc/profile.d/*.sh"] --> C["~/.bash_profile or ~/.profile"]
  A -- "new terminal window, su" --> D["system-wide bashrc"] --> E["~/.bashrc"]
```

> [!TIP]
> **Start here**
>
> - For everyone: a `.sh` file in `/etc/profile.d/`
> - For one user: `~/.bashrc`
> - For future users: `/etc/skel/`
> - `source ~/.bashrc`: apply right away

| File | Scope | Read by |
|---|---|---|
| `/etc/environment` | system-wide, only `NAME=value` | PAM at login |
| `/etc/profile`, `/etc/profile.d/*.sh` | system-wide | login shells |
| `/etc/bash.bashrc` (Debian), `/etc/bashrc` (RHEL) | system-wide | interactive Bash |
| `~/.bash_profile`, else `~/.bash_login`, else `~/.profile` | user | login shell, only the first one found |
| `~/.bashrc` | user | interactive non-login shell |
| `~/.bash_logout` | user | end of the login shell |
| `/etc/skel/` | template | copied when new users are created |

**Use cases:** set a proxy or `JAVA_HOME` for everyone, extend `PATH`, default aliases for new users.

```bash
echo 'export EDITOR=vim' > /etc/profile.d/editor.sh    # system-wide
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc      # personal
source ~/.bashrc                                       # apply immediately
env; printenv PATH; export VAR=value; unset VAR
su - anna                                              # login shell, loads the profile
su anna                                                # not a login shell
```

> [!WARNING]
> **Pitfalls**
>
> - Files in `/etc/profile.d/` must end in `.sh`, execute permission is not needed.
> - Changes in `/etc/skel` only affect **new** users.
> - Without `export`, child processes do not see the variable.

**Practise now:** [5.4 Profiles](../exercises/05-users-and-groups.md#54-profiles-medium)

---

## 3. Resource limits

**What is it?** Limits per user session, set by the PAM module `pam_limits`.

**Use cases:** prevent fork bombs, allow a database more open files, limit concurrent logins.

```mermaid
flowchart LR
  A["Soft limit<br/>applies now"] -- "user may raise it" --> B["Hard limit<br/>upper boundary"]
  B -- "only root<br/>may raise it" --> C["Higher"]
```

> [!TIP]
> **Start here**
>
> - Permanent: a file in `/etc/security/limits.d/`
> - `ulimit -Sn` and `ulimit -Hn`: show soft and hard
> - Log in again, otherwise nothing changes

`/etc/security/limits.conf` or preferably a file in `/etc/security/limits.d/*.conf`:

```text
# <domain>  <type>  <item>      <value>
anna        soft    nofile      4096
anna        hard    nofile      8192
@dev        hard    nproc       200
*           hard    core        0
@students  -       maxlogins   2
```

- Users may raise `soft` themselves up to `hard`, `-` sets both.
- `@group` applies to a group, `*` to everyone except root.

| Item | Meaning |
|---|---|
| `nofile` | open files |
| `nproc` | processes |
| `fsize` | maximum file size in KB |
| `as` | address space in KB |
| `cpu` | CPU time in minutes |
| `maxlogins` | concurrent logins |

```bash
ulimit -a                         # all limits of the current shell
ulimit -Sn; ulimit -Hn            # open files, soft and hard
ulimit -n 4096                    # for this shell only
su - anna -c 'ulimit -Hn'         # check as the user
```

> [!WARNING]
> **Pitfall:** only takes effect at a new login and not for systemd services (use `LimitNOFILE=` there, see [Chapter 4](04-essential-commands.md#4-constraints-of-applications-and-services)).

**Practise now:** [5.5 Limits](../exercises/05-users-and-groups.md#55-limits-medium)

---

## 4. ACLs

**What is it?** Access control lists extend the classic permissions with entries for any number of users and groups.

**Use cases:** a single user needs read access without being added to the group. New files in a project folder should automatically get the right permissions.

```mermaid
flowchart LR
  A["ACL entry<br/>u:anna:rw"] --> C{"mask<br/>r--"}
  C --> D["Effective<br/>anna: r--"]
```

> [!TIP]
> **Start here**
>
> - `getfacl file`: show
> - `setfacl -m u:anna:rw file`: grant
> - `setfacl -d -m …`: also for **future** files in this directory
> - `setfacl -b file`: remove everything

```bash
getfacl file
setfacl -m u:anna:rw file             # user
setfacl -m g:dev:rx directory         # group
setfacl -R -m g:dev:rwX /srv/project  # recursive, X only for directories and programs
setfacl -d -m g:dev:rwX /srv/project  # default ACL: inherited by new entries
setfacl -x u:anna file                # remove an entry
setfacl -k directory                  # remove the default ACL
setfacl -b file                       # remove all ACLs
getfacl source | setfacl --set-file=- target   # copy an ACL
```

A `+` at the end of the permissions in `ls -l` indicates that an ACL exists.

**Mask:** the `mask` limits the effective permissions of all named users, all groups and the owning group. `getfacl` then shows `#effective:`. If an ACL exists, a `chmod` on the group permissions changes the mask.

> [!WARNING]
> **Pitfalls**
>
> - A default ACL only applies to new files. For existing ones, also run `-R -m`.
> - The user needs `x` on all parent directories.
> - `cp` without `-a` or `--preserve=all` and `tar` without `--acls` do not preserve ACLs.

**Practise now:** [5.6 ACLs](../exercises/05-users-and-groups.md#56-acls-medium)

---

## 5. LDAP

**What is it?** A central directory for users and groups. On the client, **SSSD** usually handles lookups, authentication and caching.

**Use cases:** one account for all servers, central group management, login even when the LDAP server is briefly unreachable.

```mermaid
flowchart LR
  A["Who is this user?"] --> N["NSS"]
  B["May they log in?"] --> P["PAM"]
  N --> S["SSSD<br/>with cache"]
  P --> S
  S --> L["LDAP server"]
```

> [!TIP]
> **Start here**
>
> - `/etc/sssd/sssd.conf`: the main file, permissions `600`
> - `sssctl config-check`: check it
> - `getent passwd anna`: is the user found?

**How it fits together:** NSS (`/etc/nsswitch.conf`) answers "Who is this user?", PAM (`/etc/pam.d/`) answers "May they log in?". Both ask SSSD.

### Setup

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
chmod 600 /etc/sssd/sssd.conf          # otherwise SSSD does not start
sssctl config-check
systemctl enable --now sssd

# Create the home directory at first login
pam-auth-update --enable mkhomedir                                         # Debian/Ubuntu
authselect select sssd with-mkhomedir --force                              # RHEL
systemctl enable --now oddjobd                                             # RHEL
```

`/etc/nsswitch.conf` must contain `sss`:

```text
passwd: files systemd sss
group:  files systemd sss
shadow: files sss
```

### Checking

```bash
ldapsearch -x -H ldap://ldap.example.com -b dc=example,dc=com '(uid=anna)'
getent passwd anna; id anna
sssctl domain-status example
sss_cache -E                           # invalidate the cache
journalctl -u sssd
```

> [!WARNING]
> **Pitfalls**
>
> - `getent passwd` without a name does not list LDAP users by default (`enumerate = false`). Always check with a name.
> - SSSD does not authenticate users over unencrypted LDAP. TLS or `ldaps://` is required for logins.
> - Older alternative: `nslcd` with `libnss-ldapd` and `libpam-ldapd`, configured in `/etc/nslcd.conf`.

**Practise now:** [5.8 LDAP](../exercises/05-users-and-groups.md#58-ldap-hard)
