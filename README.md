# LFCS-Lernunterlagen

Zusammenfassung, Übungen und Lösungen für den **Linux Foundation Certified System Administrator (LFCS)**.
Die Gliederung folgt den fünf offiziellen Prüfungsdomänen mit ihren 34 Kompetenzen (Stand: Dezember 2026).

## Inhalt

| Domäne | Gewicht | Zusammenfassung | Übungen | Lösungen |
|---|---|---|---|---|
| Operations Deployment | 25 % | [Kapitel 1](zusammenfassung/01-operations-deployment.md) | [Übungen 1](uebungen/01-operations-deployment.md) | [Lösungen 1](loesungen/01-operations-deployment.md) |
| Networking | 25 % | [Kapitel 2](zusammenfassung/02-networking.md) | [Übungen 2](uebungen/02-networking.md) | [Lösungen 2](loesungen/02-networking.md) |
| Storage | 20 % | [Kapitel 3](zusammenfassung/03-storage.md) | [Übungen 3](uebungen/03-storage.md) | [Lösungen 3](loesungen/03-storage.md) |
| Essential Commands | 20 % | [Kapitel 4](zusammenfassung/04-essential-commands.md) | [Übungen 4](uebungen/04-essential-commands.md) | [Lösungen 4](loesungen/04-essential-commands.md) |
| Users and Groups | 10 % | [Kapitel 5](zusammenfassung/05-users-and-groups.md) | [Übungen 5](uebungen/05-users-and-groups.md) | [Lösungen 5](loesungen/05-users-and-groups.md) |
| Probeprüfung (alle Domänen) | | | [Probeprüfung](uebungen/06-probepruefung.md) | [Lösungen Probeprüfung](loesungen/06-probepruefung.md) |

Außerdem:

- [Prüfung, Strategie und Lab-Aufbau](zusammenfassung/00-pruefung-und-lab.md): zuerst lesen
- [Spickzettel](spickzettel.md): die wichtigsten Kommandos auf einen Blick

## Empfohlene Reihenfolge

Die offizielle Reihenfolge ist nicht die didaktisch beste. Wer bei null anfängt, fährt so besser:

1. [Prüfung und Lab](zusammenfassung/00-pruefung-und-lab.md): Lab aufsetzen und einen Snapshot anlegen
2. Essential Commands (Kapitel 4), weil Shell-Grundlagen und systemd überall gebraucht werden
3. Users and Groups (Kapitel 5)
4. Storage (Kapitel 3)
5. Networking (Kapitel 2)
6. Operations Deployment (Kapitel 1)
7. Probeprüfung unter Zeitdruck, 2 Stunden

Pro Kapitel: lesen, Kommandos abtippen, Übungen **ohne** Lösungen bearbeiten, prüfen, Lücken nacharbeiten.

## Konventionen

- `#` am Zeilenanfang in Codeblöcken ist ein Kommentar. Fast alle Kommandos brauchen root-Rechte (`sudo -i`).
- **Debian/Ubuntu** und **RHEL-Familie** (Rocky, Alma, Fedora) werden getrennt genannt, wo sie sich unterscheiden.
- `<wert>` ist ein Platzhalter.
