# Übungen 5: Users and Groups

[Zusammenfassung](../zusammenfassung/05-users-and-groups.md) · [Lösungen](../loesungen/05-users-and-groups.md)

Alle Aufgaben laufen auf lab1.

## 5.1 Benutzer und Gruppen (leicht)

1. Lege die Gruppe `dev` mit GID 3000 an.
2. Lege `clara` mit UID 3001, primärer Gruppe `dev`, Home-Verzeichnis und Bash an.
3. Lege das Systemkonto `appsvc` ohne Login-Möglichkeit an.
4. Nimm `clara` zusätzlich in die Gruppe `adm` auf, ohne andere Mitgliedschaften zu verändern.

## 5.2 Passwortregeln (leicht)

1. `clara` muss ihr Passwort alle 60 Tage ändern und wird 10 Tage vorher gewarnt.
2. Beim nächsten Login muss sie ein neues Passwort setzen. (Nach der Kontrolle als root ein neues Passwort setzen, sonst scheitern die folgenden Aufgaben.)
3. Das Konto läuft am 30.06.2027 ab.
4. Neu angelegte Benutzer sollen standardmäßig ein maximales Passwortalter von 90 Tagen haben.

## 5.3 sudo (mittel)

Mitglieder von `dev` dürfen ohne Passwort den Dienst `cron` neu starten und seinen Status anzeigen, sonst nichts. Verwende eine eigene Datei.

## 5.4 Profile (mittel)

1. Für alle Benutzer soll in Login-Shells die Variable `LAB_ENV=training` gesetzt sein.
2. Neue Benutzer sollen automatisch eine Datei `WILLKOMMEN.txt` im Home-Verzeichnis und den Alias `ll='ls -la'` haben.
3. Nur für `clara` soll `~/bin` am Anfang des `PATH` stehen.

## 5.5 Limits (mittel)

1. `clara` darf höchstens 2048 Dateien (soft) und 4096 Dateien (hard) öffnen.
2. Mitglieder von `dev` dürfen höchstens 150 Prozesse starten.
3. Weise beide Limits nach.

## 5.6 ACLs (mittel)

Der Ordner `/srv/projekt` gehört `root:dev` mit den Rechten `770`.

1. Der Benutzer `pruefer`, der nicht in `dev` ist, soll alles lesen, aber nichts ändern können. Das gilt auch für künftige Dateien.
2. Mitglieder von `dev` sollen auch in neuen Dateien schreiben können.
3. Danach führt jemand `chmod g-w /srv/projekt/a.txt` aus. Was ändert sich für wen?

## 5.7 Konto sperren (leicht)

`clara` ist im Urlaub. Sperre das Konto so, dass auch eine Anmeldung per SSH-Schlüssel nicht möglich ist, und entsperre es danach wieder.

## 5.8 LDAP (schwer)

Ein LDAP-Server läuft unter `ldap://ldap.lab.local` mit der Basis `dc=lab,dc=local` und StartTLS. Das CA-Zertifikat liegt unter `/etc/ssl/certs/lab-ca.pem`. Richte lab1 so ein, dass LDAP-Benutzer aufgelöst werden, sich anmelden können und beim ersten Login ein Home-Verzeichnis erhalten.

Ohne eigenen LDAP-Server lässt sich die Konfiguration mit `sssctl config-check` prüfen. Für einen echten Test eignet sich `slapd` auf einer weiteren VM.
