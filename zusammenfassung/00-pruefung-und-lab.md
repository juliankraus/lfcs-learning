# Prüfung, Strategie und Lab-Aufbau

## Eckdaten der Prüfung

| Punkt | Wert |
|---|---|
| Format | Praktische Aufgaben im Terminal, online beaufsichtigt |
| Dauer | 2 Stunden |
| Anzahl Aufgaben | 17 bis 20 |
| Bestehensgrenze | 67 % |
| Gültigkeit | 2 Jahre |
| Wiederholung | 1 Wiederholungsversuch inklusive |
| Zeitfenster | 12 Monate ab Kauf |
| Simulator | 2 Sitzungen bei killer.sh, je 36 Stunden Zugang |
| Preis | 445 USD, nur Prüfung (Stand Dezember 2026) |
| Distribution | Distributionsunabhängig, keine Auswahl mehr nötig |
| Ergebnis | Per E-Mail innerhalb von 24 Stunden |

Quellen: [LFCS-Produktseite](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/),
[Prüfungsanweisungen](https://docs.linuxfoundation.org/tc-docs/certification/instructions-lfcs-and-lfce),
[Erlaubte Hilfsmittel](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed),
[FAQ](https://training.linuxfoundation.org/about-us/faqs/certification-faq/).
Vor der Anmeldung dort noch einmal nachsehen, da sich Preis und Regeln ändern können.

### Ablauf in der Prüfungsumgebung

- Jede Aufgabe nennt den Host, auf dem sie zu lösen ist. Verbinden mit `ssh <nodename>`.
- Verschachteltes SSH wird nicht unterstützt: nach jeder Aufgabe mit `exit` zurück auf das Basissystem.
- root-Rechte mit `sudo -i`.
- Das Basissystem (Hostname `base`) **nie** neu starten.
- Kopieren und Einfügen im Terminal: `Ctrl+Shift+C` und `Ctrl+Shift+V`. `Ctrl+W` schließt den Browser-Tab, stattdessen `Ctrl+Alt+W`.

### Erlaubte Hilfsmittel

Man-Pages, von der Distribution installierte Dokumente unter `/usr/share` und Pakete der Distribution. Alles muss vom Prüfungsterminal aus erreichbar sein. Eine Websuche ist nicht vorgesehen, deshalb gehört das Arbeiten mit `man` zum Lernstoff.

## Hilfe im System finden

```bash
man -k <begriff>              # Man-Pages nach Stichwort durchsuchen (wie apropos)
man 5 crontab                 # Sektion 5: Dateiformate
man -K 'WantedBy='            # Volltextsuche in allen Man-Pages (langsam)
<kommando> --help | less
ls /usr/share/doc/<paket>/    # oft mit examples/
dpkg -L <paket> | grep -Ei 'man|example'   # Debian/Ubuntu
rpm -qd <paket>                            # RHEL: nur Dokumentation
```

Innerhalb von `man`: `/muster` sucht, `n` springt weiter. Viele Seiten haben am Ende einen Abschnitt `EXAMPLES`.

Besonders ergiebige Seiten:

| Thema | Man-Page |
|---|---|
| systemd-Units | `systemd.unit(5)`, `systemd.service(5)`, `systemd.exec(5)`, `systemd.resource-control(5)` |
| Timer, Zeitangaben | `systemd.timer(5)`, `systemd.time(7)`, `crontab(5)` |
| Netzwerk | `netplan(5)`, `nmcli-examples(7)`, `ip-route(8)` |
| Firewall | `nft(8)`, `iptables-extensions(8)`, `firewall-cmd(1)` |
| LVM | `lvm(8)`, `lvcreate(8)`, `lvmraid(7)`, `lvmthin(7)` |
| Mounts | `fstab(5)`, `mount(8)`, `nfs(5)`, `systemd.automount(5)`, `autofs(5)` |
| SELinux | `semanage-fcontext(8)`, `semanage-port(8)`, `booleans(8)` |
| TLS | `openssl-req(1)`, `openssl-x509(1)` (Ubuntu: `openssl-req(1ssl)`) |

## Strategie

1. **Punkte zuerst.** Leichte Aufgaben sofort lösen, schwere markieren und später angehen. Bei 17 bis 20 Aufgaben bleiben im Schnitt rund 6 bis 7 Minuten.
2. **Host prüfen.** Vor jeder Aufgabe `hostname` ansehen. Eine richtige Lösung auf dem falschen Host zählt nicht.
3. **Persistenz.** Muss die Einstellung einen Neustart überleben? Im Zweifel ja: `systemctl enable`, `/etc/fstab`, `/etc/sysctl.d/`.
4. **Ergebnis prüfen.** Nach jeder Änderung kontrollieren, etwa `findmnt --verify`, `sshd -t`, `nginx -t`, `systemctl is-enabled`.
5. **Vor riskanten Änderungen sichern:** `cp -a datei{,.bak}`.
6. **Exakt lesen.** Pfade, Namen, Größen und Rechte genau wie verlangt übernehmen.

## Lab aufbauen

Für die Übungen genügen zwei virtuelle Maschinen, zum Beispiel mit VirtualBox, UTM, Hyper-V, VMware oder libvirt:

| VM | System | Ressourcen | Zusatzplatten |
|---|---|---|---|
| `lab1` | Ubuntu Server 24.04 LTS | 2 vCPU, 2 bis 4 GB RAM | 2 × 5 GB |
| `lab2` | Rocky Linux 9 oder AlmaLinux 9 | 2 vCPU, 2 GB RAM | 2 × 5 GB |

Beide VMs brauchen Internetzugang und müssen sich gegenseitig erreichen. Für Bridge, Bonding und statische Routen ist je eine zweite Netzwerkkarte hilfreich.

- **Snapshot anlegen**, bevor es losgeht, und vor Übungen zu fstab, Bootloader oder Firewall erneut.
- Konsole der VM offen halten: Wer sich per SSH aussperrt, kommt nur noch darüber hinein.
- Die Übungen nennen die Zusatzplatten `/dev/vdb` und `/dev/vdc`. Je nach Hypervisor heißen sie `/dev/sdb` und `/dev/sdc`. **Immer zuerst `lsblk` prüfen**, sonst wird die falsche Platte überschrieben.

### Ohne Zusatzplatten: Loop-Devices

```bash
truncate -s 2G /var/tmp/disk1.img
losetup -fP --show /var/tmp/disk1.img   # gibt z. B. /dev/loop5 aus
losetup -a                              # Übersicht
losetup -d /dev/loop5                   # wieder lösen
```

Loop-Devices sind nach einem Neustart nicht mehr verbunden. Für dauerhafte fstab-Einträge sind echte Zusatzplatten besser.
