# Lokale Fallback-Daten

## Wozu ein Fallback?

Das **SuvaSense-Backend** liefert die Live-Daten der Sensoren. Wenn der
API-Aufruf fehlschlägt (z. B. Netzwerkfehler oder HTTP 500),
soll eure App trotzdem etwas Anständiges anzeigen.

Dafür gibt es zwei Stufen:

1. **API** – Messwerte vom gewählten Plattformhost laden.
2. **Datei `data.json`** – bei API-Fehlern feste Demo-Daten laden,
   auch beim ersten Start ohne Sensorliste. Kein `localStorage`
   im Pflichtpfad. Live Server und Datei müssen erreichbar bleiben.

Ein ausgefallener Broker kann dazu führen, dass die API weiterhin
alte Daten erfolgreich liefert. Das löst diesen Fallback nicht aus.

!!! tip "Reihenfolge ist wichtig"
    Im Tag-3-Leitfaden lernt ihr die exakte Implementierung. Hier nur
    das Datenformat.

## Datenformat

Die Datei enthält wie die Antwort von
`GET /api/v1/sensors/{serial}/readings` ein **Objekt mit `items`**.
Diese Liste enthält **Push-Bundles** mit denselben Messwertfeldern.

### Einzelner Eintrag (ein Push-Bundle)

```json
{
  "recorded_at": "2026-08-06T10:30:00Z",
  "readings": {
    "bme680": {
      "temp_c": 23.4,
      "hum_pct": 51
    }
  }
}
```

### Objekt mit Bundle-Liste (typischer Antwortauszug)

```json
{ "items": [
  { "recorded_at": "2026-08-06T10:30:00Z",
    "readings": { "bme680": { "temp_c": 23.4, "hum_pct": 51 } } },
  { "recorded_at": "2026-08-06T10:29:50Z",
    "readings": { "bme680": { "temp_c": 23.3, "hum_pct": 51 } } },
  { "recorded_at": "2026-08-06T10:29:40Z",
    "readings": { "bme680": { "temp_c": 23.2, "hum_pct": 52 } } }
] }
```

Neueste zuerst.

## Was die App daraus liest

| Feld | Wofür in der App |
|---|---|
| `recorded_at` | Zeitstempel für die Verlaufsliste und «letzte Aktualisierung» |
| `readings.bme680.temp_c` | Temperatur in °C (Dashboard) |
| `readings.bme680.hum_pct` | Relative Feuchte in % (Dashboard) |

Weitere Sensortypen (`veml7700`, `mpu6050`, `system`) sind optional –
die App zeigt sie nur an, wenn sie vorhanden sind.

## Dateidaten (auch für den Start ohne API)

Datei: `app/data.json` (im Codebase-Repo, legt ihr am Tag 2 selbst an).

```json
{ "items": [
  { "recorded_at": "2026-08-06T10:00:00Z",
    "readings": { "bme680": { "temp_c": 22.5, "hum_pct": 50 } } },
  { "recorded_at": "2026-08-06T09:45:00Z",
    "readings": { "bme680": { "temp_c": 22.1, "hum_pct": 51 } } },
  { "recorded_at": "2026-08-06T09:30:00Z",
    "readings": { "bme680": { "temp_c": 21.8, "hum_pct": 53 } } }
] }
```

Diese Datei ist der **Datei-Fallback bei jedem API-Fehler**.
Sie wird nicht durch Live-Daten überschrieben. Kennzeichne ihre
Demo-Zuordnung: Im Hauptprojekt springt die Auswahl beim Fallback
auf den bekannten Demo-/Dateieintrag zurück.

## Test-Werte für die Statuslogik

Diese Werte helfen beim manuellen Testen der Status-Anzeige. Echte
Sensordaten sind Schwankungen unterworfen – diese Zahlen sind reproduzierbar.

| `temp_c` | `hum_pct` | Erwarteter Status |
|---|---|---|
| 22.0 | 50 | :material-check-circle: Gut |
| 25.5 | 45 | :material-check-circle: Gut |
| 18.5 | 55 | :material-alert: Kritisch |
| 30.0 | 20 | :material-close-circle: Schlecht |
| 15.0 | 80 | :material-close-circle: Schlecht |

## Daten laden (im Code)

```javascript
// Ausschnitt aus dem catch von getBundles: Datei-Fallback
const response = await fetch('data.json');
const data = await response.json();
const items = data.items;
// → items[0] ist das neueste Bundle in der Datei
```

Die vollständige Strategie mit API-Aufruf zuerst, dann Datei,
baut ihr in [Integration](../tag-3/integration.md). Beide Pfade
geben `data.items` zurück; R1 nutzt nur `temp_c`, nicht `hum_pct`.
