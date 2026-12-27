# Exercises 2: Networking

[Summary](../summary/02-networking.md) · [Solutions](../solutions/02-networking.md)

Example network: `192.168.56.0/24`, lab1 = `.10`, lab2 = `.11`, second interface `enp0s8`. Adapt names and addresses to your own lab. Keep the VM console open.

## 2.1 Static IP addresses (lab1 and lab2, easy)

1. Give lab1 the persistent addresses `192.168.56.10/24` and `fd00:56::10/64` on the second interface.
2. Give lab2 the persistent addresses `192.168.56.11/24` and `fd00:56::11/64`.
3. Check the connection over IPv4 and IPv6.

## 2.2 Hostname and name resolution (lab1, easy)

1. Set the hostname persistently to `lab1.lab.local`.
2. `lab2` and `lab2.lab.local` should point to `192.168.56.11` without DNS.
3. Why does `dig lab2` still return nothing?

## 2.3 Time synchronization (lab1 and lab2, medium)

1. Set the time zone `Europe/Berlin` on both systems.
2. lab1 should synchronize with `pool.ntp.org` and act as a time server for `192.168.56.0/24`.
3. lab2 should use only lab1 as its source.

## 2.4 Troubleshooting (lab2, medium)

Setup on lab2:

```bash
dnf install -y nginx nc
sed -i 's/listen       80;/listen 127.0.0.1:80;/; /listen       \[::\]:80;/d' /etc/nginx/nginx.conf
systemctl restart nginx
firewall-cmd --permanent --remove-service=http; firewall-cmd --reload
```

From lab1, `curl http://192.168.56.11` fails. Find both causes with suitable commands and fix them permanently.

## 2.5 Securing SSH (lab1, medium)

1. The user `anna` on lab2 should be able to log in to lab1 without a password, using an Ed25519 key.
2. lab1 should allow neither root logins nor password logins over SSH.
3. SSH on lab1 should listen on port `2222`.
4. On lab2, the command `ssh l1` should be enough for `anna`.

## 2.6 SSH tunnel (lab1, easy)

On lab2, a web server is running on `127.0.0.1:80` only. Make it reachable on lab1 at `localhost:9080` without changing the configuration of lab2.

## 2.7 Packet filtering with nftables (lab1, hard)

Create a persistent ruleset:

1. All incoming traffic is forbidden except: established connections, loopback, ICMP and ICMPv6, SSH (port 2222) and HTTP.
2. SSH is only allowed from `192.168.56.0/24`.
3. Requests to TCP port 8080 are redirected to port 80.

## 2.8 NAT router (lab1 and lab2, hard)

lab1 has internet access through `enp0s3`. lab2 should reach the internet through `enp0s8` of lab1. Set up lab1 persistently as a NAT router.

## 2.9 Static route (lab2, easy)

The network `10.50.0.0/16` is reachable through `192.168.56.10`. Set up the route persistently and show which path a packet to `10.50.1.1` takes.

## 2.10 Bridge and bond (lab1, medium)

Dummy interfaces are suitable for this exercise, so you need no additional network cards:

```bash
modprobe dummy
ip link add dum0 type dummy; ip link add dum1 type dummy; ip link add dum2 type dummy
```

1. Temporarily create a bond `bond0` in `active-backup` mode from `dum0` and `dum1`.
2. Create a bridge `br0` with `dum2` as a member and the address `172.16.0.1/24`.
3. Show the active interface of the bond.
4. Also write down what a persistent netplan configuration looks like for a bond of `enp0s8` and `enp0s9` with the address `192.168.56.10/24`.

## 2.11 Load balancer (lab1, medium)

Start two test backends:

```bash
mkdir -p /srv/b1 /srv/b2; echo one > /srv/b1/index.html; echo two > /srv/b2/index.html
python3 -m http.server 8001 -d /srv/b1 &
python3 -m http.server 8002 -d /srv/b2 &
```

1. Configure nginx so that requests for `app.lab.local` are distributed evenly across both backends. The original host name and the client IP should be passed on.
2. Implement the same distribution with HAProxy on port 8090, with health checks for the backends.
3. What happens if a backend fails?
