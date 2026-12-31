# Chapter 2: Networking (25%)

Official competencies:

1. [IPv4, IPv6 and name resolution](#1-ip-addresses-and-name-resolution)
2. [Synchronize system time](#2-time-synchronization)
3. [Monitor and troubleshoot networking](#3-monitoring-and-troubleshooting)
4. [OpenSSH server and client](#4-openssh)
5. [Packet filtering, port forwarding and NAT](#5-packet-filtering-port-forwarding-and-nat)
6. [Static routing](#6-static-routing)
7. [Bridging and bonding](#7-bridging-and-bonding)
8. [Reverse proxies and load balancers](#8-reverse-proxies-and-load-balancers)

---

## 1. IP addresses and name resolution

```mermaid
flowchart LR
  A["Program asks<br/>for a name"] --> B["/etc/hosts"]
  B -- "not found" --> C["DNS server"]
  D["getent hosts"] -. "follows the whole path" .-> B
  E["dig"] -. "asks DNS only" .-> C
```

> [!TIP]
> **Start here**
>
> - `ip -br addr`: which addresses do I have?
> - `ip route`: which routes do I have?
> - Permanent on Ubuntu: `/etc/netplan/*.yaml`, then `netplan try`
> - Permanent on RHEL: `nmcli con mod`, then `nmcli con up`

**Which tool is responsible?**

| System | Configuration | Tool |
|---|---|---|
| Ubuntu Server | `/etc/netplan/*.yaml` | `netplan` |
| Debian | `/etc/network/interfaces` | `ifup`, `ifdown` |
| RHEL family | `/etc/NetworkManager/system-connections/` | `nmcli`, `nmtui` |

`ip` only changes the running state. After a reboot everything is gone.

**Use cases:** server with a fixed address, second address on an interface, resolving internal host names.

### Displaying and changing temporarily

```bash
ip -br addr; ip -br link; ip route; ip -6 route
ip addr add 192.168.56.50/24 dev enp0s8
ip addr add fd00:56::50/64 dev enp0s8
ip addr del 192.168.56.50/24 dev enp0s8
ip link set enp0s8 up
```

### netplan (Ubuntu)

`/etc/netplan/60-lab.yaml`:

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.50/24
        - fd00:56::50/64
      routes:
        - to: default
          via: 192.168.56.1
      nameservers:
        search: [lab.local]
        addresses: [192.168.56.1, 1.1.1.1]
```

```bash
chmod 600 /etc/netplan/60-lab.yaml
netplan try          # reverts after 120 seconds unless confirmed
netplan apply
netplan get; netplan status
```

### nmcli (RHEL)

```bash
nmcli device status; nmcli connection show
nmcli con add type ethernet ifname enp0s8 con-name lab \
  ipv4.method manual ipv4.addresses 192.168.56.50/24 \
  ipv4.gateway 192.168.56.1 ipv4.dns 192.168.56.1
nmcli con mod lab +ipv4.addresses 192.168.56.51/24
nmcli con mod lab ipv6.method manual ipv6.addresses fd00:56::50/64
nmcli con up lab                     # apply changes
```

### Hostname and name resolution

```bash
hostnamectl set-hostname web1.lab.local
echo '192.168.56.11 lab2.lab.local lab2' >> /etc/hosts
getent hosts lab2                    # how the system resolves names (including /etc/hosts)
resolvectl status                    # with systemd-resolved
dig +short example.com; dig @1.1.1.1 example.com MX; dig -x 1.1.1.1
```

- The order of sources is set in `/etc/nsswitch.conf`: `hosts: files dns`.
- `/etc/resolv.conf` is usually generated automatically, so set name servers in netplan or nmcli.

> [!WARNING]
> **Pitfalls**
>
> - `dig` and `nslookup` only query DNS and ignore `/etc/hosts`. Use `getent hosts` to follow the real path.
> - YAML requires spaces, not tabs.
> - Do not forget the prefix length: `ip addr add 10.0.0.5` without `/24` results in `/32`.

**Practise now:** [2.1 Static IP addresses](../exercises/02-networking.md#21-static-ip-addresses-lab1-and-lab2-easy) · [2.2 Hostname and name resolution](../exercises/02-networking.md#22-hostname-and-name-resolution-lab1-easy)

---

## 2. Time synchronization

**What is it?** NTP synchronizes the clock with time servers. Common choices are **chrony** and the simpler **systemd-timesyncd** (client only).

**Use cases:** valid TLS certificates, comparable logs, Kerberos (tolerates only 5 minutes of drift by default), clusters.

```mermaid
flowchart LR
  A["Internet time servers"] -- "UDP 123" --> B["Your time server<br/>chrony with allow"]
  B -- "UDP 123" --> C["Clients<br/>chrony or timesyncd"]
```

> [!TIP]
> **Start here**
>
> - `timedatectl`: show time, zone and sync status
> - `timedatectl set-timezone Europe/Berlin`
> - `chronyc sources`: `^*` marks the selected source

```bash
timedatectl
timedatectl list-timezones | grep Berlin
timedatectl set-timezone Europe/Berlin
timedatectl set-ntp true
```

### chrony

Configuration: `/etc/chrony/chrony.conf` (Debian/Ubuntu, service `chrony`), `/etc/chrony.conf` (RHEL, service `chronyd`).

```text
pool 2.pool.ntp.org iburst
server ntp.example.com iburst prefer
makestep 1.0 3
allow 192.168.56.0/24        # only when serving others: open UDP 123
```

```bash
systemctl restart chronyd            # Debian/Ubuntu: chrony
chronyc sources -v                   # ^* is the selected source
chronyc tracking
chronyc makestep                     # set the clock immediately
```

### systemd-timesyncd

<details>
<summary>Reference: open it when you need it</summary>

In `/etc/systemd/timesyncd.conf`, set `NTP=ntp.example.com` under `[Time]`, then run `systemctl restart systemd-timesyncd` and check with `timedatectl timesync-status`.

> [!WARNING]
> **Pitfall:** only **one** time service may run. On Ubuntu, the `chrony` package replaces the `systemd-timesyncd` package.

</details>

**Practise now:** [2.3 Time synchronization](../exercises/02-networking.md#23-time-synchronization-lab1-and-lab2-medium)

---

## 3. Monitoring and troubleshooting

```mermaid
flowchart LR
  A["Link"] --> B["IP address"] --> C["Route"] --> D["DNS"] --> E["Service listens"] --> F["Firewall"]
```

> [!TIP]
> **Start here**
>
> - Always go from left to right and stop at the first error
> - `ip -br addr`, `ip route get 1.1.1.1`: address and route
> - `getent hosts example.com`: name resolution
> - `ss -tlnp`: is the service listening, and on which address?

**Systematically from bottom to top:**

| Step | Question | Command |
|---|---|---|
| 1 | Is there a link? | `ip -br link`, `ethtool enp0s8` |
| 2 | Is the IP address correct? | `ip -br addr` |
| 3 | Is the neighbor reachable? | `ip neigh`, `ping <gateway>` |
| 4 | Is there a route? | `ip route get 1.1.1.1` |
| 5 | Internet by IP? | `ping -c3 1.1.1.1`, `tracepath 1.1.1.1`, `mtr` |
| 6 | DNS? | `getent hosts example.com`, `dig` |
| 7 | Is the service listening? | `ss -tlnp` on the server |
| 8 | Is the port reachable? | `nc -zv host 443`, `curl -v https://host` |
| 9 | Firewall? | `nft list ruleset`, `firewall-cmd --list-all` |
| 10 | Do packets arrive? | `tcpdump` |

```bash
ss -tulpn                                    # listening TCP and UDP ports with process
ss -tn state established '( dport = :443 )'
tcpdump -ni enp0s8 port 80 and host 192.168.56.11
tcpdump -ni any -c 20 -w /tmp/capture.pcap icmp
ip -s link show enp0s8                       # errors and dropped packets
nmap -p 1-1000 lab2                          # only scan your own systems
```

**Error patterns**

- `Connection refused`: the host answers but nothing is listening (or the firewall actively rejects).
- `Connection timed out`: the firewall drops packets, the route is wrong or the host is down.
- `No route to host`: the route is missing, the neighbor does not answer or the firewall rejects with ICMP.
- Service listens on `127.0.0.1` instead of `0.0.0.0`: only reachable locally.

**Practise now:** [2.4 Troubleshooting](../exercises/02-networking.md#24-troubleshooting-lab2-medium)

---

## 4. OpenSSH

**Use cases:** manage servers remotely, copy files, tunnel to internal services, enforce key-only login.

```mermaid
flowchart LR
  subgraph L["Your computer"]
    A["localhost:8080"]
  end
  subgraph R["lab2"]
    B["sshd"] --> C["localhost:80"]
  end
  A == "ssh -L 8080:localhost:80 lab2" ==> B
```

> [!TIP]
> **Start here**
>
> - `ssh-keygen -t ed25519`: create a key
> - `ssh-copy-id user@host`: install it on the server
> - `sshd -t`: check the configuration **before** every reload
> - Keep your session open and test the login in a second one

### Client

```bash
ssh-keygen -t ed25519 -C "anna@lab"
ssh-copy-id anna@lab2
ssh -p 2222 -i ~/.ssh/id_ed25519 anna@lab2
scp file anna@lab2:/tmp/; rsync -av dir/ anna@lab2:/srv/dir/
```

**Tunnels and jump hosts**

```bash
ssh -L 8080:localhost:80 lab2        # local: my port 8080 → port 80 on lab2
ssh -R 9000:localhost:3000 lab2      # remote: port 9000 on lab2 → my port 3000
ssh -D 1080 lab2                     # SOCKS proxy
ssh -J bastion target                # through a jump host
```

`~/.ssh/config`:

```text
Host web
    HostName 192.168.56.11
    User anna
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

### Server

`/etc/ssh/sshd_config` or a drop-in, e.g. `/etc/ssh/sshd_config.d/10-lab.conf`:

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers anna max
MaxAuthTries 3

Match Address 192.168.56.0/24
    PasswordAuthentication yes
```

```bash
sshd -t                              # check the syntax, ALWAYS before a restart
sshd -T | grep -i passwordauth       # values actually in effect
systemctl reload ssh                 # Debian/Ubuntu; RHEL: sshd
```

**Changing the port**

- **Ubuntu 22.10 and later** (including 24.04) starts SSH through a socket. After changing the port: `systemctl daemon-reload && systemctl restart ssh.socket`
- **RHEL:** `semanage port -a -t ssh_port_t -p tcp 2222` and open the firewall: `firewall-cmd --permanent --add-port=2222/tcp && firewall-cmd --reload`

> [!WARNING]
> **Pitfalls**
>
> - In `sshd_config` the **first** value found applies. Drop-ins are included at the top and therefore win. An existing file such as `50-cloud-init.conf` may set `PasswordAuthentication yes`.
> - `Match` blocks extend to the next `Match` or the end of the file, so they belong at the end.
> - Permissions: `~/.ssh` to `700`, `authorized_keys` and private keys to `600`.
> - Keep the existing session open and test the login in a second one.

**Practise now:** [2.5 Securing SSH](../exercises/02-networking.md#25-securing-ssh-lab1-medium) · [2.6 SSH tunnel](../exercises/02-networking.md#26-ssh-tunnel-lab1-easy)

---

## 5. Packet filtering, port forwarding and NAT

```mermaid
flowchart LR
  IN(["Packet arrives"]) --> PRE["prerouting<br/>DNAT, redirect"]
  PRE -- "for us" --> INP["input"] --> P["Process"]
  PRE -- "for others" --> FWD["forward"] --> POST["postrouting<br/>SNAT, masquerade"]
  P --> OUT["output"] --> POST
  POST --> X(["Packet leaves"])
```

> [!TIP]
> **Start here**
>
> - Pick **one** tool. RHEL: `firewall-cmd`, everywhere else: `nft`
> - `nft list ruleset`: show all rules
> - `nft -c -f file`: check a file without loading it
> - `firewall-cmd --permanent …`, then `firewall-cmd --reload`
> - Allow SSH first, block everything else last

**What is it?** The kernel filters packets with **netfilter**. Tools for this:

| Tool | Typical on | Remark |
|---|---|---|
| `nft` | everywhere | current standard |
| `iptables` | everywhere | today mostly translated to nftables |
| `firewall-cmd` (firewalld) | RHEL | zones and services |
| `ufw` | Ubuntu | simple front end |

Use **only one of them**, otherwise the rules overlap.

**Use cases:** allow only SSH and HTTPS, redirect port 8080 to 80, connect an internal network to the internet through a router, publish an internal web server.

DNAT and redirects happen in `prerouting`, SNAT and masquerading in `postrouting`.

### nftables

`/etc/nftables.conf` (RHEL: `/etc/sysconfig/nftables.conf`):

```text
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept
    tcp dport { 22, 80, 443 } accept
  }
  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    iifname "enp0s8" oifname "enp0s3" accept
    ct status dnat accept
  }
}

table ip nat {
  chain prerouting {
    type nat hook prerouting priority dstnat;
    tcp dport 8080 redirect to :80
    iifname "enp0s3" tcp dport 8443 dnat to 192.168.56.11:443
  }
  chain postrouting {
    type nat hook postrouting priority srcnat;
    oifname "enp0s3" masquerade
  }
}
```

```bash
nft -c -f /etc/nftables.conf         # check only
systemctl enable --now nftables
nft list ruleset
nft -a list chain inet filter input  # with handles
nft add rule inet filter input tcp dport 8080 accept
nft delete rule inet filter input handle 12
```

### iptables

<details>
<summary>Reference: open it when you need it</summary>

```bash
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -P INPUT DROP                               # only at the very end
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j REDIRECT --to-ports 80
iptables -t nat -A PREROUTING -p tcp --dport 8443 -j DNAT --to-destination 192.168.56.11:443
iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
iptables -L -n -v --line-numbers; iptables -t nat -L -n -v
apt install iptables-persistent; netfilter-persistent save     # persistent, Debian/Ubuntu
```

</details>

### firewalld

```bash
firewall-cmd --get-active-zones; firewall-cmd --list-all
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --permanent --add-forward-port=port=8080:proto=tcp:toport=80
firewall-cmd --permanent --add-masquerade
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=10.0.0.0/8 service name=ssh accept'
firewall-cmd --reload
```

### ufw

<details>
<summary>Reference: open it when you need it</summary>

```bash
ufw allow OpenSSH; ufw allow 443/tcp
ufw allow from 192.168.56.0/24 to any port 5432 proto tcp
ufw enable; ufw status numbered; ufw delete 2
```

</details>

### IP forwarding

Without it, routing and NAT for other hosts do not work:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/90-forward.conf
sysctl --system
```

> [!WARNING]
> **Pitfalls**
>
> - Allow SSH **before** setting the default policy to drop.
> - `firewall-cmd --permanent` only takes effect after `--reload`. Without `--permanent`, the rule is gone after a reload.
> - A redirect in `prerouting` does not apply to locally generated connections (`curl localhost:8080`). Test from another host.
> - `REDIRECT` changes the destination port before `input`. You have to allow the **new** port.

**Practise now:** [2.7 Packet filtering with nftables](../exercises/02-networking.md#27-packet-filtering-with-nftables-lab1-hard) · [2.8 NAT router](../exercises/02-networking.md#28-nat-router-lab1-and-lab2-hard)

---

## 6. Static routing

**Use cases:** a network is only reachable through a specific router, VPN networks, separating management and data traffic.

```mermaid
flowchart TD
  A["Packet to 10.20.1.5"] --> B{"Which routes match?"}
  B --> C["Longest prefix wins"]
  C -- "still equal" --> D["Lowest metric wins"]
```

> [!TIP]
> **Start here**
>
> - `ip route add 10.20.0.0/16 via 192.168.56.1`: until the next reboot
> - `ip route get 10.20.1.5`: which path is taken?
> - Permanent: `routes` in netplan or `ipv4.routes` in nmcli

```bash
ip route add 10.20.0.0/16 via 192.168.56.1 dev enp0s8     # temporary
ip route del 10.20.0.0/16
ip route get 10.20.1.5                                    # which path is taken?
```

Persistent:

```yaml
# netplan, under the interface
routes:
  - to: 10.20.0.0/16
    via: 192.168.56.1
    metric: 100
```

```bash
nmcli con mod lab +ipv4.routes "10.20.0.0/16 192.168.56.1 100"
nmcli con up lab
```

The route with the **longest prefix** wins. If the prefixes are equal, the one with the **lowest metric** wins.

> [!WARNING]
> **Pitfall:** the return path must be known as well. If the other side lacks the route, no reply arrives.

**Practise now:** [2.9 Static route](../exercises/02-networking.md#29-static-route-lab2-easy)

---

## 7. Bridging and bonding

```mermaid
flowchart LR
  A["enp0s8"] --> B["bond0<br/>one link from several cards"]
  C["enp0s9"] --> B
  B --> D["br0<br/>virtual switch<br/>has the IP address"]
  V["VMs"] --> D
```

> [!TIP]
> **Start here**
>
> - **Bond** = several cards act as one
> - **Bridge** = virtual switch
> - The IP address belongs on the top layer, not on the members
> - `cat /proc/net/bonding/bond0`: which card is active?

**Bridge:** a virtual switch that joins several interfaces into one network. *Use case:* connect VMs directly to the LAN.

**Bonding:** combine several network cards into one logical link. *Use case:* fault tolerance or more throughput.

| Bond mode | Purpose | Switch configuration |
|---|---|---|
| `balance-rr` (0) | packets in turn | required |
| `active-backup` (1) | fault tolerance | none |
| `802.3ad` (4) | LACP, throughput and fault tolerance | required (LACP) |
| `balance-alb` (6) | load balancing | none |

### netplan

```yaml
network:
  version: 2
  ethernets:
    enp0s8: {dhcp4: false}
    enp0s9: {dhcp4: false}
  bonds:
    bond0:
      interfaces: [enp0s8, enp0s9]
      parameters:
        mode: active-backup
        primary: enp0s8
        mii-monitor-interval: 100
  bridges:
    br0:
      interfaces: [bond0]
      addresses: [192.168.56.50/24]
```

### nmcli

**Bridge**

```bash
# Bridge
nmcli con add type bridge ifname br0 con-name br0 ipv4.method manual ipv4.addresses 192.168.56.50/24
nmcli con add type ethernet ifname enp0s8 con-name br0-p1 master br0
nmcli con up br0; nmcli con up br0-p1
```

**Bond**

```bash
# Bond
nmcli con add type bond ifname bond0 con-name bond0 bond.options "mode=active-backup,miimon=100" \
  ipv4.method manual ipv4.addresses 192.168.56.60/24
nmcli con add type ethernet ifname enp0s8 con-name bond0-p1 master bond0
nmcli con add type ethernet ifname enp0s9 con-name bond0-p2 master bond0
nmcli con up bond0-p1; nmcli con up bond0-p2; nmcli con up bond0
```

### Temporarily with ip

<details>
<summary>Reference: open it when you need it</summary>

```bash
ip link add br0 type bridge
ip link set enp0s8 master br0
ip link set br0 up
ip addr add 192.168.56.50/24 dev br0
```

</details>

### Checking

```bash
bridge link; ip -d link show br0
cat /proc/net/bonding/bond0          # active interface, state of the links
```

> [!WARNING]
> **Pitfalls**
>
> - The IP address belongs on the bridge or bond, not on its members.
> - In VirtualBox and VMware, a bridge needs promiscuous mode on the adapter.

**Practise now:** [2.10 Bridge and bond](../exercises/02-networking.md#210-bridge-and-bond-lab1-medium)

---

## 8. Reverse proxies and load balancers

**What is it?** A reverse proxy accepts requests and passes them on to internal servers. A load balancer distributes them across several servers.

**Use cases:** terminate TLS in one place, several applications behind one address, absorb the failure of a backend.

```mermaid
flowchart LR
  C["Client"] --> P["nginx or HAProxy"]
  P --> B1["Backend 1"]
  P --> B2["Backend 2"]
  P -. "only if the others fail" .-> B3["Backup"]
```

> [!TIP]
> **Start here**
>
> - `upstream` lists the backends, `proxy_pass` sends requests there
> - `nginx -t && systemctl reload nginx`: check, then load
> - `curl -H 'Host: app.lab.local' http://localhost/`: test

### nginx

`/etc/nginx/conf.d/app.conf`:

```nginx
upstream backend {
    zone backend 64k;                             # state shared by all workers
    least_conn;                                   # default is round robin
    server 192.168.56.11:8080 weight=2;
    server 192.168.56.12:8080 max_fails=3 fail_timeout=30s;
    server 192.168.56.13:8080 backup;
}

server {
    listen 80;
    server_name app.lab.local;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

With TLS: `listen 443 ssl;`, `ssl_certificate /etc/ssl/certs/app.crt;`, `ssl_certificate_key /etc/ssl/private/app.key;`

```bash
nginx -t && systemctl reload nginx
curl -H 'Host: app.lab.local' http://localhost/
```

### HAProxy

Append to `/etc/haproxy/haproxy.cfg`:

```text
frontend web
    bind *:80
    mode http
    default_backend app

backend app
    mode http
    balance roundrobin
    option httpchk GET /
    server s1 192.168.56.11:8080 check
    server s2 192.168.56.12:8080 check
```

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl reload haproxy
```

### Apache httpd

<details>
<summary>Reference: open it when you need it</summary>

```apache
<VirtualHost *:80>
    ServerName app.lab.local
    ProxyPreserveHost On
    ProxyPass        / http://192.168.56.11:8080/
    ProxyPassReverse / http://192.168.56.11:8080/
</VirtualHost>
```

Debian/Ubuntu: run `a2enmod proxy proxy_http` first.

</details>

> [!WARNING]
> **Pitfalls**
>
> - SELinux forbids outgoing connections from the web server. The symptom is `502 Bad Gateway`. Fix: `setsebool -P httpd_can_network_connect on`
> - Without `zone` in the `upstream`, each worker balances on its own, which looks uneven with only a few test requests.
> - `proxy_pass http://backend/;` with a trailing slash replaces the path of the `location`. Without it, the path is kept.
> - On Ubuntu, `/etc/nginx/sites-enabled/default` answers requests without a matching host name.

**Practise now:** [2.11 Load balancer](../exercises/02-networking.md#211-load-balancer-lab1-medium)
