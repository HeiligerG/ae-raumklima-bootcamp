# Projektübersicht

## Raumklima-Monitor

Du baust eine Web-App, die das Raumklima in Lernräumen überwacht. Die
App greift live auf reale Sensoren zu, die im Schulungsraum verteilt
sind, und zeigt deren **Temperatur** und **Luftfeuchtigkeit** an.
Weitere Sensortypen (Licht, Bewegung, Gas-Widerstand) sind optional und
können in der App als Bonus angezeigt werden.

### Wie die Daten zu deiner App kommen

```mermaid
flowchart LR
    subgraph PE[PE-Team: baut die Plattform]
        ESP[ESP32 mit Sensoren]
        BR[MQTT-Broker<br/>Mosquitto]
        BE[Backend<br/>Go-Service]
        DB[(PostgreSQL)]
        ESP -->|publish<br/>suva/serial/data| BR
        BR -->|subscribe| BE
        BE -->|INSERT| DB
    end

    subgraph DU[AE-Lernende: bauen die App]
        APP[Deine Web-App]
    end

    BE -->|REST API<br/>/api/v1/sensors/...| APP
    APP -->|HTTP GET| BE
```

**Was du als AE-Lernender baust:** die Web-App rechts (das grosse
Rechteck "Deine Web-App"). Die Plattform links ist vom
PE-Team vorgegeben – du **konsumierst** sie nur über die
REST-API.

### Was die App können muss (Pflichtumfang)

- [ ] Dashboard mit Temperatur und Luftfeuchtigkeit, Sensor-Auswahl nach Seriennummer
- [ ] Temperaturstatus: gut / kritisch / schlecht nach dem abgestimmten [Bootcampmodell R1](edb.md)
- [ ] Daten vom **SuvaSense-Backend** laden
- [ ] Datei-Fallback aus `data.json`, wenn der API-Aufruf fehlschlägt
- [ ] Fehler in der Konsole nachvollziehen (zusätzliche Fehler-UI optional)
- [ ] Verlauf der letzten Messungen anzeigen (Push-Bundle-Modus)
- [ ] Einfaches Admin-Panel mit Sensor-Dropdown
- [ ] Demo an Tag 5 vorbereiten und präsentieren

### Was die App zusätzlich können kann (optional)

- [ ] Weitere Sensortypen anzeigen (`veml7700.lux`, `system.cpu_temp_c`, …)
- [ ] Diagramm / Chart für Temperatur- und Feuchtigkeitsverlauf
- [ ] Auto-Refresh der Daten
- [ ] Dark Mode
- [ ] Snapshot in LocalStorage persistieren
- [ ] Benachrichtigungs-Banner bei kritischen Werten
- [ ] Schönere UI (Animationen, Icons, Farben)
- [ ] Präsentationsmodus (grosse Schrift, Vollbild)

## Technische Basis

Die App besteht aus drei Dateien:

| Datei | Zweck |
|-------|-------|
| `index.html` | Struktur der Seite |
| `style.css` | Aussehen und Layout |
| `script.js` | Logik und Daten |

Keine Frameworks, kein Build-Tool – reines HTML, CSS und JavaScript.

## Statuslogik

Das abgestimmte Bootcampmodell **R1** bewertet ausschliesslich die
Temperatur. Die Feuchte wird angezeigt, fliesst aber nicht in diesen Status ein:

| Status | Bedingung |
|--------|-----------|
| :material-check-circle: Gut | 20–26 °C einschliesslich beider Grenzen |
| :material-alert: Kritisch | 18 bis unter 20 °C oder über 26 bis 28 °C |
| :material-close-circle: Schlecht | Unter 18 °C oder über 28 °C |

`tempStatus` bleibt unverändert. Der Temperaturwert kommt aus
`readings.bme680.temp_c`, die separate Feuchteanzeige aus
`readings.bme680.hum_pct`. R1 ist ein Lernmodell, keine umfassende
Bewertung der Luftqualität oder Gesundheitswarnung.

## Datenquelle

Die App lädt ihre Daten vom **SuvaSense-Backend** unter
`http://<vom-trainer-bekanntgegeben>:8080/api/v1`. Die
konkrete URL und die Demo-Seriennummer werden am Tag 3 vom Trainer
bekanntgegeben. Vollständiger Vertrag: [API-Vertrag](api-vertrag.md),
Architektur-Überblick: [Architektur](architektur.md).

```jsonc
// Antwort von GET /api/v1/sensors/SN12345/readings?page=1&page_size=10
{
  "serial_number": "SN12345",
  "mode": "push-bundles",
  "items": [
    {
      "recorded_at": "2026-08-06T10:30:00Z",
      "readings": {
        "bme680": { "temp_c": 23.4, "hum_pct": 51 }
      }
    }
    /* … weitere Push-Bundles, neueste zuerst … */
  ]
}
```

Im Bootcamp sind die **BME680-Werte** (`temp_c`, `hum_pct`) garantiert.
Andere Sensortypen können vorhanden sein oder nicht – die App behandelt
sie als optional.

!!! info "Datei-Fallback"
    Schlägt der API-Aufruf fehl, lädt die App `data.json` mit
    demselben Objekt-mit-`items`-Aufbau. Kein `localStorage` im
    Pflichtpfad. Lokaler Live Server und Datei müssen erreichbar
    bleiben; das ist keine Garantie für vollständigen Offlinebetrieb.

## Datenmodell (App-Seite)

Jede Messung, die die App anzeigt, hat diese Felder:

```jsonc
{
  "recorded_at": "2026-08-06T10:30:00Z",   // Zeitpunkt
  "readings": {
    "bme680": { "temp_c": 23.4, "hum_pct": 51 }
    // weitere Typen möglich, aber nicht garantiert
  }
}
```

Optional können weitere Sensortypen vorhanden sein (`veml7700`, `mpu6050`, `system`). Die App behandelt sie als Bonus und zeigt sie nur an, wenn sie vorhanden sind.

## Meilensteine

| Tag | Meilenstein |
|-----|-------------|
| Tag 1 | Dashboard-Grundlayout steht, ein Sensor wird statisch angezeigt |
| Tag 2 | Daten werden geladen, Statuslogik funktioniert, Verlauf sichtbar |
| Tag 3 | Sensor-Dropdown und Datei-Fallback getestet, Layout finalisiert, API angebunden |
| Tag 4 | Freies Arbeiten: offene Punkte, Tests, Polish, optionale Features oder Demo-Vorbereitung |
| Tag 5 | Präsentation & Abschluss |
