# Kapitel 2: Networking (25 %)

Offizielle Kompetenzen:

1. [IPv4, IPv6 und Namensauflösung](#1-ip-adressen-und-namensauflösung)
2. [Systemzeit synchronisieren](#2-zeitsynchronisation)
3. [Netzwerk überwachen und Fehler beheben](#3-überwachen-und-fehler-beheben)
4. [OpenSSH-Server und -Client](#4-openssh)
5. [Paketfilter, Port-Weiterleitung und NAT](#5-paketfilter-port-weiterleitung-und-nat)
6. [Statisches Routing](#6-statisches-routing)
7. [Bridge und Bonding](#7-bridge-und-bonding)
8. [Reverse Proxy und Load Balancer](#8-reverse-proxy-und-load-balancer)

---

## 1. IP-Adressen und Namensauflösung

**Welches Werkzeug ist zuständig?**

| System | Konfiguration | Werkzeug |
|---|---|---|
| Ubuntu Server | `/etc/netplan/*.yaml` | `netplan` |
| Debian | `/etc/network/interfaces` | `ifup`, `ifdown` |
| RHEL-Familie | `/etc/NetworkManager/system-connections/` | `nmcli`, `nmtui` |

`ip` ändert nur den laufenden Zustand, nach einem Neustart ist alles weg.

**Use Cases:** Server mit fester Adresse, zweite Adresse auf einer Schnittstelle, interne Hostnamen auflösen.

### Anzeigen und temporär ändern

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
netplan try          # setzt nach 120 Sekunden zurück, wenn nicht bestätigt wird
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
nmcli con up lab                     # Änderungen anwenden
```

### Hostname und Namensauflösung

```bash
hostnamectl set-hostname web1.lab.local
echo '192.168.56.11 lab2.lab.local lab2' >> /etc/hosts
getent hosts lab2                    # so löst das System auf (inklusive /etc/hosts)
resolvectl status                    # bei systemd-resolved
dig +short example.com; dig @1.1.1.1 example.com MX; dig -x 1.1.1.1
```

- Die Reihenfolge der Quellen steht in `/etc/nsswitch.conf`: `hosts: files dns`.
- `/etc/resolv.conf` wird meist automatisch erzeugt. Nameserver deshalb in netplan oder nmcli setzen.

**Stolperfallen**

- `dig` und `nslookup` fragen nur DNS und ignorieren `/etc/hosts`. Für den echten Weg `getent hosts` verwenden.
- YAML verlangt Leerzeichen, keine Tabs.
- Die Präfixlänge nicht vergessen: `ip addr add 10.0.0.5` ohne `/24` ergibt `/32`.

---

## 2. Zeitsynchronisation

**Was ist das?** NTP gleicht die Uhr mit Zeitservern ab. Üblich sind **chrony** und das einfachere **systemd-timesyncd** (nur Client).

**Use Cases:** gültige TLS-Zertifikate, vergleichbare Logs, Kerberos (toleriert standardmäßig nur 5 Minuten Abweichung), Cluster.

```bash
timedatectl
timedatectl list-timezones | grep Berlin
timedatectl set-timezone Europe/Berlin
timedatectl set-ntp true
```

### chrony

Konfiguration: `/etc/chrony/chrony.conf` (Debian/Ubuntu, Dienst `chrony`), `/etc/chrony.conf` (RHEL, Dienst `chronyd`).

```text
pool 2.pool.ntp.org iburst
server ntp.example.com iburst prefer
makestep 1.0 3
allow 192.168.56.0/24        # nur als Server für andere: UDP 123 öffnen
```

```bash
systemctl restart chronyd            # Debian/Ubuntu: chrony
chronyc sources -v                   # ^* ist die gewählte Quelle
chronyc tracking
chronyc makestep                     # Uhr sofort stellen
```

### systemd-timesyncd

In `/etc/systemd/timesyncd.conf` unter `[Time]` den Eintrag `NTP=ntp.example.com` setzen, dann `systemctl restart systemd-timesyncd` und mit `timedatectl timesync-status` prüfen.

**Stolperfalle:** Nur **ein** Zeitdienst darf laufen. Unter Ubuntu ersetzt das Paket `chrony` das Paket `systemd-timesyncd`.

---

## 3. Überwachen und Fehler beheben

**Systematisch von unten nach oben:**

| Schritt | Frage | Kommando |
|---|---|---|
| 1 | Link vorhanden? | `ip -br link`, `ethtool enp0s8` |
| 2 | IP-Adresse richtig? | `ip -br addr` |
| 3 | Nachbar erreichbar? | `ip neigh`, `ping <gateway>` |
| 4 | Route vorhanden? | `ip route get 1.1.1.1` |
| 5 | Internet per IP? | `ping -c3 1.1.1.1`, `tracepath 1.1.1.1`, `mtr` |
| 6 | DNS? | `getent hosts example.com`, `dig` |
| 7 | Dienst lauscht? | `ss -tlnp` auf dem Server |
| 8 | Port erreichbar? | `nc -zv host 443`, `curl -v https://host` |
| 9 | Firewall? | `nft list ruleset`, `firewall-cmd --list-all` |
| 10 | Kommen Pakete an? | `tcpdump` |

```bash
ss -tulpn                                    # lauschende TCP- und UDP-Ports mit Prozess
ss -tn state established '( dport = :443 )'
tcpdump -ni enp0s8 port 80 and host 192.168.56.11
tcpdump -ni any -c 20 -w /tmp/mitschnitt.pcap icmp
ip -s link show enp0s8                       # Fehler und verworfene Pakete
nmap -p 1-1000 lab2                          # nur eigene Systeme scannen
```

**Fehlerbilder**

- `Connection refused`: Der Host antwortet, aber nichts lauscht (oder die Firewall weist aktiv ab).
- `Connection timed out`: Firewall verwirft Pakete, falsche Route oder Host aus.
- `No route to host`: Route fehlt, Nachbar antwortet nicht oder Firewall weist mit ICMP ab.
- Dienst lauscht auf `127.0.0.1` statt `0.0.0.0`: nur lokal erreichbar.

---

## 4. OpenSSH

**Use Cases:** Server fernverwalten, Dateien kopieren, Tunnel zu internen Diensten, Login nur mit Schlüssel erzwingen.

### Client

```bash
ssh-keygen -t ed25519 -C "anna@lab"
ssh-copy-id anna@lab2
ssh -p 2222 -i ~/.ssh/id_ed25519 anna@lab2
scp datei anna@lab2:/tmp/; rsync -av verz/ anna@lab2:/srv/verz/
ssh -L 8080:localhost:80 lab2        # lokal: mein Port 8080 → Port 80 auf lab2
ssh -R 9000:localhost:3000 lab2      # entfernt: Port 9000 auf lab2 → mein Port 3000
ssh -D 1080 lab2                     # SOCKS-Proxy
ssh -J bastion ziel                  # über einen Sprungserver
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

`/etc/ssh/sshd_config` oder ein Drop-in, z. B. `/etc/ssh/sshd_config.d/10-lab.conf`:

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
sshd -t                              # Syntax prüfen, IMMER vor dem Neustart
sshd -T | grep -i passwordauth       # tatsächlich wirksame Werte
systemctl reload ssh                 # Debian/Ubuntu; RHEL: sshd
```

**Port ändern**

- **Ubuntu ab 22.10** (also auch 24.04) startet SSH über einen Socket. Nach einer Portänderung: `systemctl daemon-reload && systemctl restart ssh.socket`
- **RHEL:** `semanage port -a -t ssh_port_t -p tcp 2222` und Firewall öffnen: `firewall-cmd --permanent --add-port=2222/tcp && firewall-cmd --reload`

**Stolperfallen**

- Bei `sshd_config` gilt der **erste** gefundene Wert. Drop-ins werden oben eingebunden und gewinnen daher. Eine vorhandene Datei wie `50-cloud-init.conf` kann `PasswordAuthentication yes` setzen.
- `Match`-Blöcke reichen bis zum nächsten `Match` oder Dateiende, also gehören sie ans Ende.
- Rechte: `~/.ssh` auf `700`, `authorized_keys` und private Schlüssel auf `600`.
- Bestehende Sitzung offen lassen und den Login in einer zweiten testen.

---

## 5. Paketfilter, Port-Weiterleitung und NAT

**Was ist das?** Der Kernel filtert Pakete mit **netfilter**. Werkzeuge dafür:

| Werkzeug | Typisch bei | Bemerkung |
|---|---|---|
| `nft` | überall | aktueller Standard |
| `iptables` | überall | heute meist Übersetzung nach nftables |
| `firewall-cmd` (firewalld) | RHEL | Zonen und Dienste |
| `ufw` | Ubuntu | einfache Oberfläche |

**Nur eines davon** verwenden, sonst überlagern sich die Regeln.

**Use Cases:** nur SSH und HTTPS zulassen, Port 8080 auf 80 umleiten, ein internes Netz über einen Router ins Internet bringen, einen internen Webserver veröffentlichen.

**Weg der Pakete**

```text
eingehend für uns:   prerouting → input → Prozess
weitergeleitet:      prerouting → forward → postrouting
ausgehend von uns:   output → postrouting
```

DNAT und Umleitungen passieren in `prerouting`, SNAT und Masquerading in `postrouting`.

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
nft -c -f /etc/nftables.conf         # nur prüfen
systemctl enable --now nftables
nft list ruleset
nft -a list chain inet filter input  # mit Handles
nft add rule inet filter input tcp dport 8080 accept
nft delete rule inet filter input handle 12
```

### iptables

```bash
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -P INPUT DROP                               # erst ganz zum Schluss
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j REDIRECT --to-ports 80
iptables -t nat -A PREROUTING -p tcp --dport 8443 -j DNAT --to-destination 192.168.56.11:443
iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
iptables -L -n -v --line-numbers; iptables -t nat -L -n -v
apt install iptables-persistent; netfilter-persistent save     # dauerhaft, Debian/Ubuntu
```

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

```bash
ufw allow OpenSSH; ufw allow 443/tcp
ufw allow from 192.168.56.0/24 to any port 5432 proto tcp
ufw enable; ufw status numbered; ufw delete 2
```

### IP-Weiterleitung

Ohne sie funktionieren Routing und NAT für andere Hosts nicht:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/90-forward.conf
sysctl --system
```

**Stolperfallen**

- SSH erlauben, **bevor** die Standardregel auf Verwerfen gesetzt wird.
- `firewall-cmd --permanent` wirkt erst nach `--reload`. Ohne `--permanent` ist die Regel nach dem Neuladen weg.
- Eine Umleitung in `prerouting` gilt nicht für lokal erzeugte Verbindungen (`curl localhost:8080`). Von einem anderen Host testen.
- `REDIRECT` ändert den Zielport vor `input`. Erlaubt werden muss der **neue** Port.

---

## 6. Statisches Routing

**Use Cases:** ein Netz ist nur über einen bestimmten Router erreichbar, VPN-Netze, Trennung von Management- und Datenverkehr.

```bash
ip route add 10.20.0.0/16 via 192.168.56.1 dev enp0s8     # temporär
ip route del 10.20.0.0/16
ip route get 10.20.1.5                                    # welcher Weg wird genommen?
```

Dauerhaft:

```yaml
# netplan, unter der Schnittstelle
routes:
  - to: 10.20.0.0/16
    via: 192.168.56.1
    metric: 100
```

```bash
nmcli con mod lab +ipv4.routes "10.20.0.0/16 192.168.56.1 100"
nmcli con up lab
```

Es gewinnt die Route mit dem **längsten Präfix**, bei gleichem Präfix die mit der **kleinsten Metrik**.

**Stolperfalle:** Der Rückweg muss ebenfalls bekannt sein. Fehlt die Route auf der Gegenseite, kommt keine Antwort an.

---

## 7. Bridge und Bonding

**Bridge:** virtueller Switch, der mehrere Schnittstellen zu einem Netz verbindet. *Use Case:* VMs direkt ins LAN bringen.

**Bonding:** mehrere Netzwerkkarten zu einer logischen Verbindung zusammenfassen. *Use Case:* Ausfallsicherheit oder mehr Durchsatz.

| Bond-Modus | Zweck | Switch-Konfiguration |
|---|---|---|
| `balance-rr` (0) | Pakete reihum | nötig |
| `active-backup` (1) | Ausfallsicherheit | keine |
| `802.3ad` (4) | LACP, Durchsatz und Ausfallsicherheit | nötig (LACP) |
| `balance-alb` (6) | Lastverteilung | keine |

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

```bash
# Bridge
nmcli con add type bridge ifname br0 con-name br0 ipv4.method manual ipv4.addresses 192.168.56.50/24
nmcli con add type ethernet ifname enp0s8 con-name br0-p1 master br0
nmcli con up br0; nmcli con up br0-p1

# Bond
nmcli con add type bond ifname bond0 con-name bond0 bond.options "mode=active-backup,miimon=100" \
  ipv4.method manual ipv4.addresses 192.168.56.60/24
nmcli con add type ethernet ifname enp0s8 con-name bond0-p1 master bond0
nmcli con add type ethernet ifname enp0s9 con-name bond0-p2 master bond0
nmcli con up bond0-p1; nmcli con up bond0-p2; nmcli con up bond0
```

### Temporär mit ip

```bash
ip link add br0 type bridge
ip link set enp0s8 master br0
ip link set br0 up
ip addr add 192.168.56.50/24 dev br0
```

### Prüfen

```bash
bridge link; ip -d link show br0
cat /proc/net/bonding/bond0          # aktive Schnittstelle, Zustand der Links
```

**Stolperfallen**

- Die IP-Adresse gehört auf die Bridge oder den Bond, nicht auf die Mitglieder.
- In VirtualBox und VMware braucht eine Bridge den Promiscuous Mode auf dem Adapter.

---

## 8. Reverse Proxy und Load Balancer

**Was ist das?** Ein Reverse Proxy nimmt Anfragen entgegen und reicht sie an interne Server weiter. Ein Load Balancer verteilt sie auf mehrere Server.

**Use Cases:** TLS an einer Stelle beenden, mehrere Anwendungen unter einer Adresse, Ausfall eines Backends abfangen.

### nginx

`/etc/nginx/conf.d/app.conf`:

```nginx
upstream backend {
    zone backend 64k;                             # Zustand für alle Worker gemeinsam
    least_conn;                                   # Standard ist Round Robin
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

Mit TLS: `listen 443 ssl;`, `ssl_certificate /etc/ssl/certs/app.crt;`, `ssl_certificate_key /etc/ssl/private/app.key;`

```bash
nginx -t && systemctl reload nginx
curl -H 'Host: app.lab.local' http://localhost/
```

### HAProxy

An `/etc/haproxy/haproxy.cfg` anhängen:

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

```apache
<VirtualHost *:80>
    ServerName app.lab.local
    ProxyPreserveHost On
    ProxyPass        / http://192.168.56.11:8080/
    ProxyPassReverse / http://192.168.56.11:8080/
</VirtualHost>
```

Debian/Ubuntu: vorher `a2enmod proxy proxy_http`.

**Stolperfallen**

- SELinux verbietet dem Webserver ausgehende Verbindungen. Zeichen dafür ist `502 Bad Gateway`. Lösung: `setsebool -P httpd_can_network_connect on`
- Ohne `zone` im `upstream` verteilt jeder Worker für sich, was bei wenigen Testanfragen ungleichmäßig aussieht.
- `proxy_pass http://backend/;` mit Schrägstrich am Ende ersetzt den Pfad der `location`, ohne bleibt er erhalten.
- Unter Ubuntu beantwortet `/etc/nginx/sites-enabled/default` Anfragen ohne passenden Hostnamen.
