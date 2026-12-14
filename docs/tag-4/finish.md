# Pflichtumfang fertigstellen

## :material-target: Ziel

Tag 4 bleibt frei. Wenn du offene Pflichtaufgaben aus Tag 1–3
fertigstellen willst, nutze diese Liste und die Definition of Done.

## Pflicht-Checkliste

Geh diese Liste Punkt für Punkt durch. Alles muss abgehakt sein.

### Dashboard

- [ ] Sensor ist im Dropdown durch seine Seriennummer erkennbar
- [ ] Temperatur wird in °C angezeigt
- [ ] Luftfeuchtigkeit wird in % angezeigt
- [ ] Temperaturstatus wird nach R1 berechnet (gut/kritisch/schlecht)
- [ ] Statusfarbe passt zum Status (grün/orange/rot)

### Daten

- [ ] Daten werden aus `data.json` oder API geladen
- [ ] Fallback-Strategie funktioniert
- [ ] Fehler werden in der Konsole geloggt; eine zusätzliche Fehler-UI ist optional
- [ ] Verlaufsliste zeigt die letzten Messungen

### Admin

- [ ] Admin-Panel mit Sensor-Dropdown existiert
- [ ] Sensor kann gewechselt werden, Daten passen zur Auswahl
- [ ] Auswahl bleibt während API-/Dateiabruf gesperrt und wird danach freigegeben

### Allgemein

- [ ] App startet ohne Fehler
- [ ] Keine statischen Werte mehr (alles aus JSON/API)
- [ ] Git-Commit vorhanden und gepusht

## Letzte offene Punkte

Notiere, was noch fehlt, und arbeite es ab:

| Aufgabe | Status |
|---------|--------|
| | :material-circle-outline: |
| | :material-circle-outline: |
| | :material-circle-outline: |

## Typische Lücken

??? bug "Status ändert sich nicht"
    Prüf: Wird `showStatus()` nach dem Laden aufgerufen und liest es `readings.bme680.temp_c` für `tempStatus()`?
    Prüf: Wird die CSS-Klasse korrekt gesetzt (`element.className = 'status ' + status`)?

??? bug "Verlaufsliste ist leer"
    Prüf: Ist `renderHistory()` nach dem Laden aufgerufen?  
    Prüf: Existiert das HTML-Element mit der ID `history-list`?

??? bug "Datei-Fallback zeigt nichts"
    Prüf: Greift das `catch` in `getBundles` (Konsole)?
    Prüf: Bleiben Live Server und `data.json` erreichbar und geben
    beide Ladepfade `data.items` zurück? Eine Fehler-UI ist optional.

## Nach dem Abhaken

Wenn alles grün ist:

1. Nochmal alle Tests durchlaufen (siehe [Testen](testen.md))
2. Code committen und auf deinen Branch pushen
3. Ab zu den [optionalen Features](optionale-features.md) oder direkt zur Demo!
