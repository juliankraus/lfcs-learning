# Lösungen 2: Networking

[Übungen](../uebungen/02-networking.md) · [Zusammenfassung](../zusammenfassung/02-networking.md)

## 2.1 Feste IP-Adressen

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

**Prüfen:** von lab1 aus `ping -c2 192.168.56.11` und `ping -c2 fd00:56::11`.

## 2.2 Hostname und Namensauflösung

```bash
hostnamectl set-hostname lab1.lab.local
echo '192.168.56.11 lab2.lab.local lab2' >> /etc/hosts
getent hosts lab2
```

`dig` fragt direkt einen DNS-Server und liest `/etc/hosts` nicht. `getent`, `ping` und die meisten Programme gehen über `/etc/nsswitch.conf` und finden den Eintrag. Ausnahme: Läuft `systemd-resolved` als lokaler DNS-Server, beantwortet dieser auch Einträge aus `/etc/hosts`, dann liefert `dig lab2` unter Ubuntu doch ein Ergebnis.

## 2.3 Zeitsynchronisation

```bash
# beide
timedatectl set-timezone Europe/Berlin

# lab1
apt install -y chrony
cat > /etc/chrony/conf.d/lab.conf <<'CONF'
pool pool.ntp.org iburst
allow 192.168.56.0/24
CONF
systemctl enable chrony; systemctl restart chrony
# Falls eine Firewall aktiv ist: UDP 123 öffnen

# lab2: vorhandene pool- und server-Zeilen auskommentieren
sed -i -E 's/^(pool|server|sourcedir) /#&/' /etc/chrony.conf
echo 'server 192.168.56.10 iburst' >> /etc/chrony.conf
systemctl enable chronyd; systemctl restart chronyd
```

**Prüfen:** Auf lab2 zeigt `chronyc sources` nur `192.168.56.10`, nach kurzer Zeit mit `^*`. Auf lab1 listet `chronyc clients` lab2 auf.

## 2.4 Fehlersuche

```bash
# von lab1
ping -c2 192.168.56.11          # Host antwortet
nc -zv 192.168.56.11 80         # Port nicht erreichbar

# auf lab2
ss -tlnp | grep :80             # Ursache 1: lauscht nur auf 127.0.0.1
firewall-cmd --list-all         # Ursache 2: http fehlt

sed -i 's/listen 127.0.0.1:80;/listen 80;/' /etc/nginx/nginx.conf
nginx -t && systemctl restart nginx
systemctl enable nginx
firewall-cmd --permanent --add-service=http && firewall-cmd --reload
```

**Prüfen:** `curl -I http://192.168.56.11` von lab1 liefert `200`.

## 2.5 SSH absichern

Zuerst den Schlüssel übertragen, solange die Passwortanmeldung noch möglich ist. `anna` muss auf beiden Systemen existieren.

```bash
# lab2, als anna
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
systemctl restart ssh.socket        # Ubuntu 24.04, sonst: systemctl restart ssh
```

Der Name `10-…` sorgt dafür, dass die Datei vor `50-cloud-init.conf` gelesen wird und damit gewinnt.

lab2, `/home/anna/.ssh/config` mit Rechten `600`:

```text
Host l1
    HostName 192.168.56.10
    User anna
    Port 2222
```

**Prüfen:** `ssh l1` funktioniert. `ssh -p 2222 -o PubkeyAuthentication=no anna@192.168.56.10` wird mit `Permission denied` abgelehnt. `ss -tlnp | grep 2222` zeigt den Port.

## 2.6 SSH-Tunnel

```bash
ssh -fN -L 9080:127.0.0.1:80 anna@192.168.56.11
curl localhost:9080
```

`-N` führt kein Kommando aus, `-f` geht in den Hintergrund. Beenden mit `pkill -f 9080:127.0.0.1:80`.

## 2.7 Paketfilter mit nftables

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

Port 8080 braucht keine eigene Freigabe, weil die Umleitung vor der `input`-Kette greift.

**Prüfen:** von lab2 aus `curl http://192.168.56.10:8080` und `ssh -p 2222 anna@192.168.56.10`. `flush ruleset` löscht auch die Regeln von Docker. Nach der Übung gegebenenfalls `systemctl restart docker`.

## 2.8 NAT-Router

lab1:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/90-forward.conf
sysctl --system
```

In `/etc/nftables.conf` ergänzen:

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

lab2. Zum Testen den eigenen Internetzugang der VM vorübergehend trennen:

```bash
nmcli con mod lab ipv4.gateway 192.168.56.10 ipv4.dns 1.1.1.1
nmcli con up lab
nmcli device disconnect enp0s3
```

**Prüfen:** Auf lab2 geht `ip route get 1.1.1.1` über `192.168.56.10`, und `ping -c2 1.1.1.1` klappt. Auf lab1 zeigt `tcpdump -ni enp0s3 icmp` die Adresse von lab1 als Absender.

## 2.9 Statische Route

```bash
nmcli con mod lab +ipv4.routes "10.50.0.0/16 192.168.56.10"
nmcli con up lab
ip route get 10.50.1.1
```

Mit netplan stünde unter der Schnittstelle:

```yaml
routes:
  - to: 10.50.0.0/16
    via: 192.168.56.10
```

**Prüfen:** Die Ausgabe enthält `via 192.168.56.10 dev enp0s8`.

## 2.10 Bridge und Bond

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

Mitglieder müssen ausgeschaltet sein, bevor sie in einen Bond aufgenommen werden.

Dauerhaft mit netplan:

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

Aufräumen: `ip link del br0; ip link del bond0; ip link del dum0; ip link del dum1; ip link del dum2`

## 2.11 Load Balancer

`/etc/nginx/conf.d/app.conf`:

```nginx
upstream app_backend {
    zone app_backend 64k;             # Zähler für alle Worker gemeinsam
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

An `/etc/haproxy/haproxy.cfg` anhängen:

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

**Prüfen:** Beide Schleifen geben `eins` und `zwei` im Wechsel aus.

Ohne `zone` zählt jeder nginx-Worker für sich. Bei wenigen Anfragen kann dann mehrmals dasselbe Backend antworten.

**Ausfall:** HAProxy prüft aktiv und nimmt das Backend nach drei Fehlversuchen heraus. nginx bemerkt den Ausfall erst bei einer echten Anfrage, versucht dann den nächsten Server und meidet den ausgefallenen für `fail_timeout` (Standard 10 Sekunden).
