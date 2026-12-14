# Checkpoint Tag 2

## :material-clipboard-check-outline: Tagesabschluss

Nimm dir 10 Minuten Zeit und geh diese Liste durch.

## Was habe ich heute gelernt?

- [ ] Ich weiss, was JSON ist und wie es aufgebaut ist
- [ ] Ich kann Daten mit `fetch()` laden
- [ ] Ich verstehe `async/await`
- [ ] Ich kann eine Statuslogik mit `if`-Bedingungen schreiben
- [ ] Ich kann eine Liste dynamisch mit JavaScript erzeugen

## Was habe ich heute gebaut?

- [ ] Eine `data.json` mit Test-Daten
- [ ] `getBundles()` lädt die Daten; `showCurrent()` zeigt sie
- [ ] `tempStatus()` berechnet den Temperaturstatus nach R1
- [ ] Die Statusfarbe ändert sich korrekt
- [ ] Die Verlaufsliste zeigt mehrere Einträge
- [ ] Die erwartete Fallback-Warnung erscheint in der Konsole

## Technische Checks

- [ ] `fetch('data.json')` funktioniert
- [ ] Das Dashboard zeigt keine statischen Werte mehr
- [ ] `git status` ist sauber oder zeigt meine Änderungen
- [ ] Ich habe heute mindestens einen Commit gemacht und gepusht

## Teste deine Statuslogik

Probier diese Werte in `data.json` (im ersten Eintrag unter
`readings.bme680`) und prüf die Statusfarbe. Nur `temp_c` geht in R1 ein:

| Temp | Hum | Erwartet |
|------|-----|----------|
| 22.0 | 50 | :large_green_circle: Gut |
| 25.5 | 45 | :large_green_circle: Gut |
| 30.0 | 20 | :red_circle: Schlecht |

## Fragen zum Nachdenken

- Habe ich verstanden, warum `fetch()` asynchron ist?
- Weiss ich, was passiert, wenn die JSON-Datei fehlt?
- Was war heute die grösste Herausforderung?

## Offene Punkte

- [ ] …
- [ ] …
- [ ] …

## Vorschau Tag 3

Morgen tauschst du dich mit anderen Lernenden aus und integrierst deine App mit einer echten API (oder bleibst bei Mock-Daten). Ausserdem startet die Demo-Vorbereitung.

!!! success "Halbzeit!"
    Zwei Tage geschafft! Deine App kann schon richtig was.  
    Bis morgen :material-clock-outline: 08:00!
