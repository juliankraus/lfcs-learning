# Übungen 2: Networking

[Zusammenfassung](../zusammenfassung/02-networking.md) · [Lösungen](../loesungen/02-networking.md)

Beispielnetz: `192.168.56.0/24`, lab1 = `.10`, lab2 = `.11`, zweite Schnittstelle `enp0s8`. Namen und Adressen an das eigene Lab anpassen. Die VM-Konsole offen halten.

## 2.1 Feste IP-Adressen (lab1 und lab2, leicht)

1. Gib lab1 dauerhaft `192.168.56.10/24` und `fd00:56::10/64` auf der zweiten Schnittstelle.
2. Gib lab2 dauerhaft `192.168.56.11/24` und `fd00:56::11/64`.
3. Prüfe die Verbindung über IPv4 und IPv6.

## 2.2 Hostname und Namensauflösung (lab1, leicht)

1. Setze den Hostnamen dauerhaft auf `lab1.lab.local`.
2. `lab2` und `lab2.lab.local` sollen ohne DNS auf `192.168.56.11` zeigen.
3. Warum liefert `dig lab2` trotzdem nichts?

## 2.3 Zeitsynchronisation (lab1 und lab2, mittel)

1. Stelle auf beiden Systemen die Zeitzone `Europe/Berlin` ein.
2. lab1 soll sich mit `pool.ntp.org` abgleichen und selbst Zeitserver für `192.168.56.0/24` sein.
3. lab2 soll ausschließlich lab1 als Quelle nutzen.

## 2.4 Fehlersuche (lab2, mittel)

Vorbereitung auf lab2:

```bash
dnf install -y nginx nc
sed -i 's/listen       80;/listen 127.0.0.1:80;/; /listen       \[::\]:80;/d' /etc/nginx/nginx.conf
systemctl restart nginx
firewall-cmd --permanent --remove-service=http; firewall-cmd --reload
```

Von lab1 aus schlägt `curl http://192.168.56.11` fehl. Finde beide Ursachen mit passenden Kommandos und behebe sie dauerhaft.

## 2.5 SSH absichern (lab1, mittel)

1. Der Benutzer `anna` auf lab2 soll sich ohne Passwort mit einem Ed25519-Schlüssel an lab1 anmelden können.
2. lab1 soll keine root-Anmeldung und keine Passwortanmeldung über SSH erlauben.
3. SSH soll auf lab1 auf Port `2222` lauschen.
4. Auf lab2 soll für `anna` das Kommando `ssh l1` genügen.

## 2.6 SSH-Tunnel (lab1, leicht)

Auf lab2 läuft ein Webserver nur auf `127.0.0.1:80`. Mache ihn auf lab1 unter `localhost:9080` erreichbar, ohne die Konfiguration von lab2 zu ändern.

## 2.7 Paketfilter mit nftables (lab1, schwer)

Erstelle einen dauerhaften Regelsatz:

1. Eingehend ist alles verboten außer: bestehende Verbindungen, Loopback, ICMP und ICMPv6, SSH (Port 2222) und HTTP.
2. SSH ist nur aus `192.168.56.0/24` erlaubt.
3. Anfragen an TCP-Port 8080 werden auf Port 80 umgeleitet.

## 2.8 NAT-Router (lab1 und lab2, schwer)

lab1 hat Internetzugang über `enp0s3`. lab2 soll über `enp0s8` von lab1 ins Internet gelangen. Richte lab1 dauerhaft als NAT-Router ein.

## 2.9 Statische Route (lab2, leicht)

Das Netz `10.50.0.0/16` ist über `192.168.56.10` erreichbar. Richte die Route dauerhaft ein und zeige, welchen Weg ein Paket an `10.50.1.1` nimmt.

## 2.10 Bridge und Bond (lab1, mittel)

Für diese Aufgabe eignen sich Dummy-Schnittstellen, dann braucht es keine weiteren Netzwerkkarten:

```bash
modprobe dummy
ip link add dum0 type dummy; ip link add dum1 type dummy; ip link add dum2 type dummy
```

1. Erstelle temporär einen Bond `bond0` im Modus `active-backup` aus `dum0` und `dum1`.
2. Erstelle eine Bridge `br0` mit `dum2` als Mitglied und der Adresse `172.16.0.1/24`.
3. Zeige die aktive Schnittstelle des Bonds.
4. Schreibe zusätzlich auf, wie eine dauerhafte netplan-Konfiguration für einen Bond aus `enp0s8` und `enp0s9` mit der Adresse `192.168.56.10/24` aussieht.

## 2.11 Load Balancer (lab1, mittel)

Starte zwei Test-Backends:

```bash
mkdir -p /srv/b1 /srv/b2; echo eins > /srv/b1/index.html; echo zwei > /srv/b2/index.html
python3 -m http.server 8001 -d /srv/b1 &
python3 -m http.server 8002 -d /srv/b2 &
```

1. Richte nginx so ein, dass Anfragen für `app.lab.local` gleichmäßig auf beide Backends verteilt werden. Der ursprüngliche Hostname und die Client-IP sollen weitergegeben werden.
2. Setze dieselbe Verteilung mit HAProxy auf Port 8090 um, mit Zustandsprüfung der Backends.
3. Was passiert, wenn ein Backend ausfällt?
