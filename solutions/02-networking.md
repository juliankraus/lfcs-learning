# Solutions 2: Networking

[Exercises](../exercises/02-networking.md) · [Summary](../summary/02-networking.md)

## 2.1 Static IP addresses

[Back to the exercise](../exercises/02-networking.md#21-static-ip-addresses-lab1-and-lab2-easy)

lab1, `/etc/netplan/60-lab.yaml`:

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
        - fd00:56::10/64
```

```bash
chmod 600 /etc/netplan/60-lab.yaml
netplan try
```

lab2:

```bash
nmcli con add type ethernet ifname enp0s8 con-name lab \
  ipv4.method manual ipv4.addresses 192.168.56.11/24 \
  ipv6.method manual ipv6.addresses fd00:56::11/64
nmcli con up lab
```

**Check:** from lab1, `ping -c2 192.168.56.11` and `ping -c2 fd00:56::11`.

## 2.2 Hostname and name resolution

[Back to the exercise](../exercises/02-networking.md#22-hostname-and-name-resolution-lab1-easy)

```bash
hostnamectl set-hostname lab1.lab.local
echo '192.168.56.11 lab2.lab.local lab2' >> /etc/hosts
getent hosts lab2
```

`dig` queries a DNS server directly and does not read `/etc/hosts`. `getent`, `ping` and most programs go through `/etc/nsswitch.conf` and find the entry. Exception: if `systemd-resolved` is running as a local DNS server, it also answers entries from `/etc/hosts`, so on Ubuntu `dig lab2` does return a result.

## 2.3 Time synchronization

[Back to the exercise](../exercises/02-networking.md#23-time-synchronization-lab1-and-lab2-medium)

```bash
# both
timedatectl set-timezone Europe/Berlin

# lab1
apt install -y chrony
cat > /etc/chrony/conf.d/lab.conf <<'CONF'
pool pool.ntp.org iburst
allow 192.168.56.0/24
CONF
systemctl enable chrony; systemctl restart chrony
# If a firewall is active: open UDP 123

# lab2: comment out existing pool and server lines
sed -i -E 's/^(pool|server|sourcedir) /#&/' /etc/chrony.conf
echo 'server 192.168.56.10 iburst' >> /etc/chrony.conf
systemctl enable chronyd; systemctl restart chronyd
```

**Check:** on lab2, `chronyc sources` shows only `192.168.56.10`, marked `^*` after a short time. On lab1, `chronyc clients` lists lab2.

## 2.4 Troubleshooting

[Back to the exercise](../exercises/02-networking.md#24-troubleshooting-lab2-medium)

```bash
# from lab1
ping -c2 192.168.56.11          # host answers
nc -zv 192.168.56.11 80         # port not reachable

# on lab2
ss -tlnp | grep :80             # cause 1: only listens on 127.0.0.1
firewall-cmd --list-all         # cause 2: http is missing

sed -i 's/listen 127.0.0.1:80;/listen 80;/' /etc/nginx/nginx.conf
nginx -t && systemctl restart nginx
systemctl enable nginx
firewall-cmd --permanent --add-service=http && firewall-cmd --reload
```

**Check:** `curl -I http://192.168.56.11` from lab1 returns `200`.

## 2.5 Securing SSH

[Back to the exercise](../exercises/02-networking.md#25-securing-ssh-lab1-medium)

Transfer the key first, while password login is still possible. `anna` must exist on both systems.

```bash
# lab2, as anna
ssh-keygen -t ed25519
ssh-copy-id anna@192.168.56.10
ssh anna@192.168.56.10 hostname
```

lab1, `/etc/ssh/sshd_config.d/10-lab.conf`:

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

```bash
sshd -t
sshd -T | grep -Ei '^(port|permitrootlogin|passwordauthentication)'
systemctl daemon-reload
systemctl restart ssh.socket        # Ubuntu 24.04, otherwise: systemctl restart ssh
```

The name `10-…` ensures that the file is read before `50-cloud-init.conf` and therefore wins.

lab2, `/home/anna/.ssh/config` with permissions `600`:

```text
Host l1
    HostName 192.168.56.10
    User anna
    Port 2222
```

**Check:** `ssh l1` works. `ssh -p 2222 -o PubkeyAuthentication=no anna@192.168.56.10` is rejected with `Permission denied`. `ss -tlnp | grep 2222` shows the port.

## 2.6 SSH tunnel

[Back to the exercise](../exercises/02-networking.md#26-ssh-tunnel-lab1-easy)

```bash
ssh -fN -L 9080:127.0.0.1:80 anna@192.168.56.11
curl localhost:9080
```

`-N` runs no command, `-f` goes to the background. Stop it with `pkill -f 9080:127.0.0.1:80`.

## 2.7 Packet filtering with nftables

[Back to the exercise](../exercises/02-networking.md#27-packet-filtering-with-nftables-lab1-hard)

`/etc/nftables.conf`:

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
    ip saddr 192.168.56.0/24 tcp dport 2222 accept
    tcp dport 80 accept
  }
}

table inet nat {
  chain prerouting {
    type nat hook prerouting priority dstnat;
    tcp dport 8080 redirect to :80
  }
}
```

```bash
nft -c -f /etc/nftables.conf
systemctl enable nftables; systemctl restart nftables
```

Port 8080 needs no rule of its own, because the redirect takes effect before the `input` chain.

**Check:** from lab2, `curl http://192.168.56.10:8080` and `ssh -p 2222 anna@192.168.56.10`. `flush ruleset` also deletes Docker's rules. If necessary, run `systemctl restart docker` after the exercise.

## 2.8 NAT router

[Back to the exercise](../exercises/02-networking.md#28-nat-router-lab1-and-lab2-hard)

lab1:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/90-forward.conf
sysctl --system
```

Add to `/etc/nftables.conf`:

```text
table inet forwarding {
  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    iifname "enp0s8" oifname "enp0s3" accept
  }
}

table ip masq {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    oifname "enp0s3" masquerade
  }
}
```

```bash
nft -c -f /etc/nftables.conf && systemctl restart nftables
```

lab2. For testing, temporarily disconnect the VM's own internet access:

```bash
nmcli con mod lab ipv4.gateway 192.168.56.10 ipv4.dns 1.1.1.1
nmcli con up lab
nmcli device disconnect enp0s3
```

**Check:** on lab2, `ip route get 1.1.1.1` goes through `192.168.56.10`, and `ping -c2 1.1.1.1` works. On lab1, `tcpdump -ni enp0s3 icmp` shows the address of lab1 as the sender.

## 2.9 Static route

[Back to the exercise](../exercises/02-networking.md#29-static-route-lab2-easy)

```bash
nmcli con mod lab +ipv4.routes "10.50.0.0/16 192.168.56.10"
nmcli con up lab
ip route get 10.50.1.1
```

With netplan, this would go under the interface:

```yaml
routes:
  - to: 10.50.0.0/16
    via: 192.168.56.10
```

**Check:** the output contains `via 192.168.56.10 dev enp0s8`.

## 2.10 Bridge and bond

[Back to the exercise](../exercises/02-networking.md#210-bridge-and-bond-lab1-medium)

```bash
ip link add bond0 type bond mode active-backup miimon 100
ip link set dum0 down; ip link set dum1 down
ip link set dum0 master bond0; ip link set dum1 master bond0
ip link set bond0 up

ip link add br0 type bridge
ip link set dum2 master br0
ip link set dum2 up; ip link set br0 up
ip addr add 172.16.0.1/24 dev br0

grep 'Currently Active Slave' /proc/net/bonding/bond0
bridge link
```

Members must be down before they are added to a bond.

Persistent with netplan:

```yaml
network:
  version: 2
  ethernets:
    enp0s8: {dhcp4: false}
    enp0s9: {dhcp4: false}
  bonds:
    bond0:
      interfaces: [enp0s8, enp0s9]
      addresses: [192.168.56.10/24]
      parameters:
        mode: active-backup
        mii-monitor-interval: 100
```

Clean up: `ip link del br0; ip link del bond0; ip link del dum0; ip link del dum1; ip link del dum2`

## 2.11 Load balancer

[Back to the exercise](../exercises/02-networking.md#211-load-balancer-lab1-medium)

`/etc/nginx/conf.d/app.conf`:

```nginx
upstream app_backend {
    zone app_backend 64k;             # counters shared by all workers
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
}

server {
    listen 80;
    server_name app.lab.local;

    location / {
        proxy_pass http://app_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
nginx -t && systemctl reload nginx
for i in 1 2 3 4; do curl -s -H 'Host: app.lab.local' http://localhost/; done
```

Append to `/etc/haproxy/haproxy.cfg`:

```text
frontend web_in
    bind *:8090
    mode http
    default_backend web_out

backend web_out
    mode http
    balance roundrobin
    option httpchk GET /
    server b1 127.0.0.1:8001 check
    server b2 127.0.0.1:8002 check
```

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl restart haproxy
for i in 1 2 3 4; do curl -s localhost:8090; done
```

**Check:** both loops output `one` and `two` alternately.

Without `zone`, each nginx worker counts on its own. With only a few requests, the same backend may then answer several times.

**Failure:** HAProxy checks actively and removes the backend after three failed attempts. nginx only notices the failure on a real request, then tries the next server and avoids the failed one for `fail_timeout` (10 seconds by default).
