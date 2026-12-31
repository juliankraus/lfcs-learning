# Chapter 4: Essential Commands (20%)

Official competencies:

1. [Basic Git operations](#1-git)
2. [Create, configure and troubleshoot services](#2-services-with-systemd)
3. [Monitor system performance and services](#3-monitoring-performance)
4. [Determine application and service specific constraints](#4-constraints-of-applications-and-services)
5. [Troubleshoot disk space issues](#5-disk-space)
6. [Work with SSL certificates](#6-ssltls-certificates)

In addition there are the [shell basics](#0-shell-basics). They are not listed as a separate item, but almost every task needs them.

---

## 0. Shell basics

**What for?** Finding files, filtering text, evaluating logs, setting permissions, creating archives.

```mermaid
flowchart LR
  A["cat file"] -- "stdout" --> P{{"pipe"}} --> B["grep error"] -- "stdout" --> C["> result.txt"]
  A -- "stderr" --> D["2> errors.txt"]
```

> [!TIP]
> **Start here**
>
> - `find /etc -name '*.conf'`: find files
> - `grep -rin 'error' /var/log`: find text in files
> - `sed -i.bak 's/old/new/g' file`: replace, with a backup
> - `tar -czf backup.tar.gz -C / etc`: create an archive

### Finding files

```bash
find /etc -type f -name '*.conf'                 # by name
find /var -type f -size +100M                    # larger than 100 MiB
find /home -user anna -mtime -7                  # modified in the last 7 days
find / -xdev -perm -4000 -type f 2>/dev/null     # SUID files, this filesystem only
find /srv -type d -exec chmod 750 {} +           # action on all matches
find /tmp -name '*.tmp' -mmin +60 -delete        # always put -delete last
```

`-perm -4000` means: at least this bit is set.

#### Time ranges and specific points in time

```bash
# Relative: age in days (-mtime) or minutes (-mmin)
find / -type f -mtime +5 -mtime -10 2>/dev/null            # between 6 and 10 days old
find /var/log -type f -mmin +30 -mmin -60                  # between 30 and 60 minutes old
find /etc -type f -daystart -mtime 0                       # modified today (since midnight)

# Absolute: date and time (-newermt)
find / -type f -newermt '2026-12-01 00:00:00' 2>/dev/null  # modified after this point in time
find /etc -type f ! -newermt '2026-12-01'                  # not modified since 1 December, 00:00
find /var -type f -newermt '2026-12-01' ! -newermt '2026-12-15 12:00:00'   # between two points in time
find /etc -type f -newermt '2 hours ago'                   # relative expressions work too

# Compared with another file
find /etc -type f -newer /etc/hostname                     # modified more recently than this file
```

`-mtime` counts completed 24-hour periods and ignores fractions:

| Test | Matches files modified |
|---|---|
| `-mtime -7` | less than 7 days ago |
| `-mtime 7` | at least 7 but less than 8 days ago |
| `-mtime +7` | at least 8 days ago |

#### Timestamps: atime, mtime, ctime, btime

<details>
<summary>Reference: open it when you need it</summary>

| Timestamp | Meaning | Updated by, for example | In `find` |
|---|---|---|---|
| `atime` (access) | last read of the content | `cat`, `grep`, `cp` (on the source) | `-atime`, `-amin`, `-newerat` |
| `mtime` (modify) | last change of the **content** | `echo >>`, saving in an editor | `-mtime`, `-mmin`, `-newermt` |
| `ctime` (change) | last change of the **inode**: content or metadata | everything that changes `mtime`, plus `chmod`, `chown`, `ln`, usually `mv` | `-ctime`, `-cmin`, `-newerct` |
| `btime` (birth) | creation of the file in this filesystem | never updated afterwards | `-newerBt`, often unsupported on Linux |

For directories, `mtime` changes when entries are created, deleted or renamed in them, not when the content of a file inside changes.

```bash
stat file                              # all four: Access, Modify, Change, Birth
stat -c '%x | %y | %z | %w' file       # atime | mtime | ctime | btime
ls -l file                             # mtime (default)
ls -lu file; ls -lc file               # atime; ctime
ls -l --time=birth file                # btime (newer coreutils)

touch file                             # set atime and mtime to now
touch -d '2026-12-01 08:00' file       # set both to a specific time
touch -a file; touch -m file           # only atime; only mtime

find /etc -type f -ctime -1            # content, permissions or owner changed in the last 24 hours
```

**Use cases:** `mtime` for backups and cleaning up old files, `ctime` for finding changed permissions or files with a backdated `mtime`, `atime` for finding unused files, `btime` for finding out when a file was created.

> [!WARNING]
> **Pitfalls**
>
> - `ctime` means *change*, not *creation*. The creation time is `btime`.
> - `ctime` cannot be set with `touch`. Even `touch -d` with an old date sets `ctime` to now.
> - `cp` creates a new file with new timestamps. `cp -p` and `cp -a` preserve `atime` and `mtime`, but not `ctime` and `btime`.
> - `atime` is unreliable: with `relatime` (default) it is only updated if it is not newer than `mtime` or `ctime`, or is more than 24 hours old. With `noatime` it is not updated at all.
> - `stat` shows `-` for `Birth` if the filesystem or kernel does not provide `btime`. `find` may reject `-newerBt` even if `stat` shows a value.
> - `-newermt` uses the system's local time zone. Without a time, `00:00:00` applies.
> - Put `-daystart` before the time test, because it only affects the tests that follow it.

</details>

### Processing text

```bash
grep -rin 'error' /var/log           # recursive, ignore case, with line numbers
grep -Ev '^\s*(#|$)' file.conf       # hide comments and blank lines
grep -c pattern file                 # number of matching lines
sed -i.bak 's/old/new/g' file        # replace, backup in file.bak
sed -n '10,20p' file                # only lines 10 to 20
awk -F: '$3>=1000 {print $1,$7}' /etc/passwd
cut -d: -f1 /etc/passwd | sort | uniq -c | sort -rn
tr 'a-z' 'A-Z' < file
diff -u old.conf new.conf
```

### Redirection and pipes

| Syntax | Meaning |
|---|---|
| `> file` / `>> file` | overwrite / append stdout |
| `2> file` | stderr |
| `> file 2>&1` or `&> file` | both. In the first form the order matters. |
| `cmd \| tee -a file` | display and append |
| `cmd1 && cmd2` / `cmd1 \|\| cmd2` | on success / on failure |

`sudo echo x > /etc/file` fails because the redirection runs without sudo. Correct: `echo x | sudo tee /etc/file`.

### Permissions, links, archives

```bash
chmod 640 file; chmod u+x,o-rwx script; chown anna:dev file
chmod 2770 /srv/team      # SGID: new files inherit the group
chmod 1777 /srv/shared    # sticky bit: only the owner may delete
umask 027                 # new files 640, new directories 750
ln source hardlink; ln -s /target/path symlink

tar -czf backup.tar.gz -C / etc            # gzip, with relative paths
tar -cJf backup.tar.xz directory/          # xz
tar -tf backup.tar.gz                      # list the contents
tar -xf backup.tar.gz -C /target           # extract
rsync -aHAX --delete /source/ /target/     # mirror, with ACLs and xattrs
```

Hard links share the inode, only work within the same filesystem and not for directories. Symlinks store a path and can dangle.

**Practise now:** [4.1 Finding files](../exercises/04-essential-commands.md#41-finding-files-easy) · [4.2 Processing text](../exercises/04-essential-commands.md#42-processing-text-medium) · [4.3 Permissions and links](../exercises/04-essential-commands.md#43-permissions-and-links-easy) · [4.4 Archives](../exercises/04-essential-commands.md#44-archives-easy)

---

## 1. Git

**What is it?** A distributed version control system. Every clone contains the complete history.

**Use cases:** track changes to configurations under `/etc`, maintain scripts as a team, go back from a faulty state.

```mermaid
flowchart LR
  A["Working directory"] -- "git add" --> B["Staging area"]
  B -- "git commit" --> C["Local repository"]
  C -- "git push" --> D["Remote"]
  D -- "git pull" --> A
```

> [!TIP]
> **Start here**
>
> - `git status`: where am I? Use it all the time
> - `git add file`, then `git commit -m "Message"`: save
> - `git switch -c feature`: new branch
> - `git merge feature`: bring it into the current branch

**Set up once**

```bash
git config --global user.name  "Max Muster"
git config --global user.email "max@example.com"
```

**Start and save**

```bash
git init project                     # new repository
git clone <url> [directory]
git status; git diff; git diff --staged
git add file; git add -A
git commit -m "Message"
git log --oneline --graph --all
git show <commit>
```

**Branches**

```bash
git switch -c feature                # create and switch to a branch (old: checkout -b)
git switch main
git merge feature                    # merge feature into the current branch
git branch -d feature                # delete a merged branch
```

**Remote**

```bash
git remote add origin <url>; git remote -v
git push -u origin main
git fetch; git pull
```

**Undo, park, mark**

```bash
git restore file                    # discard changes in the working directory
git restore --staged file           # remove from the staging area
git revert <commit>                  # reverse commit, safe with shared history
git reset --hard <commit>            # reset the history, discards changes
git stash; git stash pop
git tag -a v1.0 -m "Release 1.0"
```

**Resolving a merge conflict:** open the file, clean up the blocks between `<<<<<<<`, `=======` and `>>>>>>>`, then `git add file` and `git commit`. Abort with `git merge --abort`.

> [!WARNING]
> **Pitfalls**
>
> - `.gitignore` has no effect on files that are already tracked. Fix: `git rm --cached file`.
> - `git reset --hard` irrevocably deletes uncommitted changes.
> - Empty directories are not versioned.

**Practise now:** [4.5 Git](../exercises/04-essential-commands.md#45-git-medium)

---

## 2. Services with systemd

**What is it?** systemd is PID 1 and manages services, timers, mounts and sockets as *units*.

**Use cases:** start your own application at boot, restart it automatically after crashes, investigate a faulty service.

```mermaid
flowchart LR
  A["systemctl status<br/>what is wrong?"] --> B["journalctl -xeu<br/>why?"] --> C["Fix it"] --> D["daemon-reload<br/>if the unit changed"] --> E["restart"] --> F{"Running?"}
  F -- no --> A
  F -- yes --> G["enable"]
```

> [!TIP]
> **Start here**
>
> - `systemctl status nginx`: is it running?
> - `systemctl enable --now nginx`: start now **and** at boot
> - `journalctl -xeu nginx`: why did it fail?
> - `systemctl daemon-reload`: after every change to a unit file

| Path | Contents |
|---|---|
| `/usr/lib/systemd/system/` | units from packages, do not edit |
| `/etc/systemd/system/` | your own units and customizations, take precedence |
| `/run/systemd/system/` | runtime units |

### Managing

```bash
systemctl status nginx
systemctl start|stop|restart|reload nginx
systemctl enable --now nginx          # start at boot and right now
systemctl disable --now nginx
systemctl mask nginx                  # prevent starting completely
```

**Check and list**

```bash
systemctl is-active nginx; systemctl is-enabled nginx
systemctl --failed
systemctl list-unit-files --type=service
```

**Read and change units**

```bash
systemctl cat nginx                   # effective unit including drop-ins
systemctl edit nginx                  # create a drop-in (override.conf)
systemctl daemon-reload               # after manual changes to unit files
systemctl list-dependencies nginx
```

### Your own unit

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My application
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/run.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemd-analyze verify /etc/systemd/system/myapp.service
systemctl daemon-reload
systemctl enable --now myapp
```

| Directive | Meaning |
|---|---|
| `Type=simple` | the started process is the service (default) |
| `Type=oneshot` | runs through once, often with `RemainAfterExit=yes` |
| `Type=forking` | classic daemon that puts itself in the background |
| `Requires=` / `Wants=` | hard / soft dependency |
| `After=` / `Before=` | order only, no dependency |
| `Restart=` | `no`, `on-failure`, `always` |

### Troubleshooting

1. `systemctl status service`: state, exit code, last log lines
2. `journalctl -xeu service`: detailed log
3. Test the configuration with the service's own tool: `nginx -t`, `sshd -t`, `apachectl configtest`, `named-checkconf`
4. Port in use? `ss -tlnp`
5. Permissions, paths, SELinux: `ls -lZ`, `ausearch -m AVC -ts recent`

| Status | Common cause |
|---|---|
| `203/EXEC` | program is missing, not executable or has a wrong shebang line |
| `200/CHDIR` | `WorkingDirectory` does not exist |
| `217/USER` | the user from `User=` does not exist |
| `start-limit-hit` | too many restarts, then run `systemctl reset-failed service` |

> [!WARNING]
> **Pitfalls**
>
> - `ExecStart` needs an absolute path (or a name from the fixed search path) and does not run in a shell. Pipes and `&&` only work with `/bin/bash -c '...'`.
> - To replace `ExecStart` in a drop-in, first reset it with an empty `ExecStart=` line.
> - `enable` does not start a service, and `start` does not enable it permanently.

**Practise now:** [4.6 Your own service](../exercises/04-essential-commands.md#46-your-own-service-medium) · [4.7 Broken service](../exercises/04-essential-commands.md#47-broken-service-medium)

---

## 3. Monitoring performance

**Use cases:** a system is slow, a process hogs the CPU, memory is running out.

```mermaid
flowchart TD
  A["System is slow<br/>vmstat 1 5"] --> B{"Which column is high?"}
  B -- "r" --> C["CPU<br/>ps aux --sort=-%cpu"]
  B -- "si, so" --> D["RAM<br/>free -h"]
  B -- "wa" --> E["Disk<br/>iostat -xz 1"]
```

> [!TIP]
> **Start here**
>
> - `top` or `htop`: first overview
> - `free -h`: look at `available`
> - `vmstat 1 5`: CPU, RAM or disk?
> - `journalctl -p err -b`: errors since the last boot

| Resource | Commands |
|---|---|
| Overview | `uptime`, `top`, `htop`, `vmstat 1 5` |
| CPU | `ps aux --sort=-%cpu \| head`, `mpstat -P ALL 1`, `pidstat 1` |
| RAM | `free -h`, `ps aux --sort=-%mem \| head`, `vmstat` (columns `si`, `so`) |
| Disk | `iostat -xz 1`, `iotop`, `pidstat -d 1` |
| Network | `ss -tunap`, `sar -n DEV 1`, `ip -s link` |
| Services | `systemd-cgtop`, `systemd-analyze blame` |
| History | `sar` from the `sysstat` package |

**Load average** (`uptime`): running and waiting processes averaged over 1, 5 and 15 minutes. On Linux, processes waiting for I/O count as well. Compare with `nproc`: a load of 4 on 4 cores is roughly full utilization.

**`free -h`:** what matters is `available`, not `free`. Linux uses free RAM as cache and releases it when needed.

**`vmstat`:** high `wa` points to waiting for the disk, permanently high `si`/`so` to a lack of memory, high `r` to too little CPU.

### Logs

```bash
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b                # errors since the last boot
journalctl -b -1                    # previous boot (needs a persistent journal)
journalctl -f                       # follow live
journalctl -k                       # kernel messages, like dmesg
```

Persistent journal: set `Storage=persistent` in `/etc/systemd/journald.conf`, then run `systemctl restart systemd-journald`. Classic logs: `/var/log/syslog` (Debian/Ubuntu), `/var/log/messages` (RHEL).

**Practise now:** [4.10 Performance and logs](../exercises/04-essential-commands.md#410-performance-and-logs-easy)

---

## 4. Constraints of applications and services

**What is it about?** Finding out which limits apply to a service and whether they make it fail: open files, processes, RAM, CPU, ports, dependencies.

**Use cases:** "Too many open files", a service is killed by the OOM killer, a service should use no more than 512 MB of RAM.

```mermaid
flowchart LR
  A["Service hits a limit"] --> B["Check it<br/>/proc/PID/limits"] --> C["Change it<br/>systemctl edit service"] --> D["systemctl restart service"] --> E["Check it again"]
```

> [!TIP]
> **Start here**
>
> - `cat /proc/<pid>/limits`: which limits apply right now?
> - `systemctl edit service`: set limits without touching the original unit
> - `LimitNOFILE=`, `MemoryMax=`, `CPUQuota=`: the most common ones

```bash
cat /proc/<pid>/limits                    # limits actually in effect
prlimit --pid <pid>
prlimit --pid <pid> --nofile=4096:8192    # change at runtime
ls /proc/<pid>/fd | wc -l                 # currently open files
systemctl show nginx -p LimitNOFILE -p MemoryMax -p TasksMax -p CPUQuotaPerSecUSec
systemctl show nginx -p Requires -p After # dependencies
journalctl -k | grep -iE 'oom|killed process'
ldd /usr/sbin/nginx                       # required libraries
```

Setting limits with `systemctl edit service`:

```ini
[Service]
LimitNOFILE=65535
MemoryMax=512M
CPUQuota=50%
TasksMax=200
```

```bash
systemctl restart service
systemctl set-property service MemoryMax=512M   # takes effect immediately and persistently
```

> [!WARNING]
> **Pitfall:** `/etc/security/limits.conf` only applies to PAM logins, **not** to systemd services. User limits are covered in [Chapter 5](05-users-and-groups.md#3-resource-limits).

**Practise now:** [4.8 Limiting a service](../exercises/04-essential-commands.md#48-limiting-a-service-medium)

---

## 5. Disk space

**Use cases:** "No space left on device", services no longer start, logs grow out of control.

```mermaid
flowchart TD
  A["No space left on device"] --> B{"df -hT: full?"}
  B -- no --> C{"df -i: full?"}
  C -- yes --> D["Too many small files"]
  B -- yes --> E{"du: finds the files?"}
  E -- yes --> F["Clean them up"]
  E -- no --> G["lsof +L1<br/>deleted but still open"]
```

> [!TIP]
> **Start here**
>
> - `df -hT`: which filesystem is full?
> - `du -xh --max-depth=1 / | sort -h`: which directory is big?
> - `df -i`: out of inodes?
> - `lsof +L1`: deleted files that still use space

```bash
df -hT                                   # usage per filesystem
df -i                                    # Inodes
du -xsh /var/* 2>/dev/null | sort -h     # large directories, one filesystem
du -xh --max-depth=2 /var | sort -h | tail
find / -xdev -type f -size +500M -exec ls -lh {} +
lsof +L1                                 # deleted files that are still open
```

| Symptom | Cause | Solution |
|---|---|---|
| `df` full, `du` finds nothing | deleted file still open | restart the service |
| `df` full, `du` finds nothing | data hidden under a mount point | `mount --bind / /mnt`, then search there |
| space available, still errors | out of inodes (`df -i`) | delete many small files |
| root can write, others cannot | reserved blocks on ext4 (5%) | `tune2fs -m 1 /dev/...` |

Cleaning up:

```bash
journalctl --disk-usage
journalctl --vacuum-size=200M            # or --vacuum-time=7d
apt clean                                # Debian/Ubuntu
dnf clean all                            # RHEL
truncate -s 0 /var/log/large.log         # empties a file that is still open
logrotate -d /etc/logrotate.conf         # dry run, -f forces the rotation
```

Example `/etc/logrotate.d/myapp`:

```text
/var/log/myapp/*.log {
    weekly
    rotate 4
    compress
    missingok
    notifempty
}
```

**Practise now:** [4.9 Full disk](../exercises/04-essential-commands.md#49-full-disk-medium)

---

## 6. SSL/TLS certificates

**What is it?** An X.509 certificate links a public key to an identity and is signed by a CA (or by itself).

**Use cases:** HTTPS for a web server, internal CA, checking the expiry date, finding errors in the certificate chain.

```mermaid
flowchart LR
  A["Private key<br/>.key<br/>stays secret"] --> B["Request<br/>.csr"]
  B -- "CA signs" --> C["Certificate<br/>.crt, .pem"]
  C --> D["Server uses<br/>.crt and .key"]
```

> [!TIP]
> **Start here**
>
> - `openssl req -x509 …`: key and self-signed certificate in one step
> - `openssl x509 -in server.crt -noout -text`: read a certificate
> - `openssl verify -CAfile ca.crt server.crt`: check the chain
> - The host name must be in the SAN

**Self-signed**

```bash
# Key and self-signed certificate in one step
openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
  -keyout server.key -out server.crt \
  -subj "/C=DE/O=Example/CN=web.example.com" \
  -addext "subjectAltName=DNS:web.example.com,DNS:www.example.com"
```

**Key and request**

```bash
# Key and CSR separately
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out server.key
openssl req -new -key server.key -out server.csr -subj "/CN=web.example.com" \
  -addext "subjectAltName=DNS:web.example.com"
```

**Sign with your own CA**

```bash
# Sign the CSR with your own CA, take the SAN from the CSR (OpenSSL 3)
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 365 -copy_extensions copy -out server.crt
```

**Inspect**

```bash
# Inspect
openssl x509 -in server.crt -noout -text
openssl x509 -in server.crt -noout -subject -issuer -dates -ext subjectAltName
openssl req  -in server.csr -noout -text -verify
openssl x509 -in server.crt -noout -checkend 2592000   # does it expire within 30 days?
```

**Verify**

```bash
# Verify
openssl verify -CAfile ca.crt server.crt
openssl s_client -connect host:443 -servername host </dev/null
```

**Compare key and certificate**

```bash
# Does the key belong to the certificate? Both hashes must be equal
openssl x509 -in server.crt -noout -pubkey | sha256sum
openssl pkey -in server.key -pubout        | sha256sum
```

**Trusting your own CA system-wide**

| System | Location | Command |
|---|---|---|
| Debian/Ubuntu | `/usr/local/share/ca-certificates/name.crt` (`.crt` extension required) | `update-ca-certificates` |
| RHEL | `/etc/pki/ca-trust/source/anchors/` | `update-ca-trust` |

> [!WARNING]
> **Pitfalls**
>
> - Modern clients check the name in the SAN. The CN alone is not enough.
> - Set private keys to `600`.
> - `-nodes` leaves the key unencrypted. Otherwise the web server asks for a password at startup.

**Practise now:** [4.11 Certificates](../exercises/04-essential-commands.md#411-certificates-hard)
