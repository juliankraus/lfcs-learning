# Exam, Strategy and Lab Setup

> [!TIP]
> **In short**
>
> - 2 hours, 17 to 20 hands-on tasks, 67% to pass
> - Only man pages and local documentation are allowed
> - Want to start practising? Go straight to [Setting up the lab](#setting-up-the-lab)

## Exam facts

| Item | Value |
|---|---|
| Format | Hands-on tasks in a terminal, proctored online |
| Duration | 2 hours |
| Number of tasks | 17 to 20 |
| Passing score | 67% |
| Validity | 2 years |
| Retake | 1 retake included |
| Eligibility window | 12 months from purchase |
| Simulator | 2 sessions on killer.sh, 36 hours of access each |
| Price | USD 445, exam only (as of December 2026) |
| Distribution | Distribution-independent, no choice needed any more |
| Result | By email within 24 hours |

Sources: [LFCS product page](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/),
[exam instructions](https://docs.linuxfoundation.org/tc-docs/certification/instructions-lfcs-and-lfce),
[allowed resources](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed),
[FAQ](https://training.linuxfoundation.org/about-us/faqs/certification-faq/).
Check these again before you register, because prices and rules can change.

### How the exam environment works

The same loop for every task:

```mermaid
flowchart LR
  A["Read the task"] --> B["ssh to the host"] --> C["sudo -i"] --> D["Solve it"] --> E["Verify it"] --> F["exit back<br/>to base"] --> A
```

- Each task names the host it must be solved on. Connect with `ssh <nodename>`.
- Nested SSH is not supported: after each task, return to the base system with `exit`.
- Get root privileges with `sudo -i`.
- **Never** reboot the base system (hostname `base`).
- Copy and paste in the terminal: `Ctrl+Shift+C` and `Ctrl+Shift+V`. `Ctrl+W` closes the browser tab, use `Ctrl+Alt+W` instead.

### Allowed resources

Man pages, documents installed by the distribution under `/usr/share`, and packages from the distribution. Everything must be reachable from the exam terminal. Web searches are not permitted, so working with `man` is part of what you need to learn.

## Finding help on the system

```bash
man -k <keyword>              # search man pages by keyword (like apropos)
man 5 crontab                 # section 5: file formats
man -K 'WantedBy='            # full-text search in all man pages (slow)
<command> --help | less
ls /usr/share/doc/<package>/    # often contains examples/
dpkg -L <package> | grep -Ei 'man|example'   # Debian/Ubuntu
rpm -qd <package>                            # RHEL: documentation only
```

Inside `man`: `/pattern` searches, `n` jumps to the next match. Many pages end with an `EXAMPLES` section.

Particularly useful pages:

| Topic | Man page |
|---|---|
| systemd units | `systemd.unit(5)`, `systemd.service(5)`, `systemd.exec(5)`, `systemd.resource-control(5)` |
| Timers, time formats | `systemd.timer(5)`, `systemd.time(7)`, `crontab(5)` |
| Networking | `netplan(5)`, `nmcli-examples(7)`, `ip-route(8)` |
| Firewall | `nft(8)`, `iptables-extensions(8)`, `firewall-cmd(1)` |
| LVM | `lvm(8)`, `lvcreate(8)`, `lvmraid(7)`, `lvmthin(7)` |
| Mounts | `fstab(5)`, `mount(8)`, `nfs(5)`, `systemd.automount(5)`, `autofs(5)` |
| SELinux | `semanage-fcontext(8)`, `semanage-port(8)`, `booleans(8)` |
| TLS | `openssl-req(1)`, `openssl-x509(1)` (Ubuntu: `openssl-req(1ssl)`) |

## Strategy

1. **Points first.** Solve easy tasks right away, flag hard ones and come back later. With 17 to 20 tasks you have about 6 to 7 minutes per task on average.
2. **Check the host.** Look at `hostname` before every task. A correct solution on the wrong host does not count.
3. **Persistence.** Does the setting have to survive a reboot? If in doubt, yes: `systemctl enable`, `/etc/fstab`, `/etc/sysctl.d/`.
4. **Verify the result.** Check after every change, for example with `findmnt --verify`, `sshd -t`, `nginx -t`, `systemctl is-enabled`.
5. **Back up before risky changes:** `cp -a file{,.bak}`.
6. **Read precisely.** Use paths, names, sizes and permissions exactly as requested.

## Setting up the lab

Two virtual machines are enough for the exercises, for example with VirtualBox, UTM, Hyper-V, VMware or libvirt:

| VM | System | Resources | Extra disks |
|---|---|---|---|
| `lab1` | Ubuntu Server 24.04 LTS | 2 vCPUs, 2 to 4 GB RAM | 2 × 5 GB |
| `lab2` | Rocky Linux 9 or AlmaLinux 9 | 2 vCPUs, 2 GB RAM | 2 × 5 GB |

Both VMs need internet access and must be able to reach each other. A second network card in each is helpful for bridges, bonding and static routes.

- **Take a snapshot** before you start, and again before exercises on fstab, the boot loader or the firewall.
- Keep the VM console open: if you lock yourself out of SSH, it is the only way back in.
- The exercises call the extra disks `/dev/vdb` and `/dev/vdc`. Depending on the hypervisor they may be `/dev/sdb` and `/dev/sdc`. **Always check `lsblk` first**, otherwise you will overwrite the wrong disk.

### Without extra disks: loop devices

```bash
truncate -s 2G /var/tmp/disk1.img
losetup -fP --show /var/tmp/disk1.img   # prints e.g. /dev/loop5
losetup -a                              # overview
losetup -d /dev/loop5                   # detach again
```

Loop devices are no longer attached after a reboot. Real extra disks are better for persistent fstab entries.
