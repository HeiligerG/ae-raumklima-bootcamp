# Datenvertrag klären

Diese technische Referenz ist kein zusätzlicher 90–120-Minuten-
Pflichttermin. Nutzt bei Bedarf einzelne Teile innerhalb der
vereinbarten Übergaben: **U2** übergibt eine tatsächlich empfangene
MQTT-Nachricht mit Quelle, Zeitpunkt und Feldern an EDB und
AE-Trainer. Das belegt noch keine API. **U3** ergänzt das technisch
geprüfte Verbindungspaket mit API-Adresse, Zuständigkeit und
Datenweg auf der gewählten Plattform. Bestehende Verträge werden
gelesen, nicht neu verhandelt. Die Tagesstruktur von AE bleibt bestehen.

## :material-target: Ziel

Sicherstellen, dass alle Beteiligten das gleiche Verständnis vom
Datenfluss haben: Sensor → MQTT → Backend → App. In dieser Session
wird das Vertragspapier **empirisch** validiert (eine reale Message
fliegt durch den Stack).

## Möglicher Ablauf zur Orientierung

```mermaid
sequenceDiagram
    participant PE as PE-Team (Plattformentwickler)
    participant TR as Trainer (Moderator)
    participant AE as AE-Lernende (Einzelarbeit)

    Note over PE,AE: Plattform zeigen

    PE->>TR: Zeigt ESP-Firmware und Seriennummer
    PE->>TR: Zeigt Live-Serial-Monitor
    PE->>AE: Erklärt MQTT-Topic-Format
    PE->>AE: Zeigt JSON-Payload-Format

    Note over PE,AE: AE-Anforderungen abgleichen

    AE->>TR: Welche Informationen benötigen wir?
    AE->>TR: Liste der Sensoren, aktueller Wert und Verlauf
    AE->>PE: Wir wollen die letzten 10 Messungen anzeigen.

    Note over PE,AE: Offene Fragen zur Nachricht klären

    PE->>AE: Welche Sensortypen sind Pflicht?
    AE->>PE: Wie heissen die Felder im JSON?
    PE->>AE: Was passiert bei einem Sensorausfall?
    TR->>PE: Ist eine Authentifizierung erforderlich?
    TR->>AE: Ist eine Authentifizierung erforderlich?

    Note over PE,AE: Vereinbarungen festhalten

    AE->>TR: Dokumentiert den vereinbarten Vertrag
    PE->>TR: Topic-Format
    AE->>TR: Payload-Felder
    TR->>AE: REST-Endpunkte
    TR->>PE: Demo-Seriennummer

    Note over PE,AE: Empirische Validierung (U3)

    PE->>PE: Test-Publish mit mosquitto_pub
    AE->>PE: GET /api/v1/sensors/SN12345/readings
    AE->>AE: Daten sind verfügbar – Vertrag ist validiert.
```

**Was jede Phase macht:**

| Phase | Wer leitet | Ergebnis |
|-------|-----------|----------|
| 1. PE-Team zeigt Plattform | PE-Vertreter | AE versteht Topic + Payload |
| 2. AE zeigt Anforderungen | AE-Lernende | PE versteht UX-Anforderungen |
| 3. Nachricht übergeben (U2) | PE an EDB/AE-Trainer | Quelle, Zeitpunkt und Felder erklärt; API noch offen |
| 4. Vertrag festhalten | Beteiligte | Markdown-Datei mit vereinbarten Werten |
| 5. Empirischer Test (U3) | Trainer | Datenweg auf gewählter Plattform geprüft |

## Technische Schritte als Nachschlagewerk

### 1. PE-Team zeigt vorbereitete ESP-Firmware

- Welche Sensoren sind angeschlossen?
- Welche Seriennummer hat das Gerät?
- Wie wird das Topic gebildet? (Erinnerung: `suva/<serial>/data`)
- Wie sieht das JSON aus? Vergleich mit der `ingest-vertrag.md`.

### 2. Plattformverantwortliche zeigen Backend-Logs

```bash
docker compose -f SuvaSense/docker-compose.yml logs -f backend
```

Was passiert, wenn der ESP publiziert? Antwort:

```
ingest ok serial=SN12345 topic=suva/SN12345/data
```

### 3. Plattformverantwortliche zeigen pgAdmin oder `curl`

```bash
curl http://localhost:8080/api/v1/sensors
```

- Liste der Sensoren
- Welche Sensortypen haben Readings?
- Wie viele Readings total?

### 4. Lernende sehen Live-Daten in ihrer App (U3)

- Wenn die App bereits lädt: nach erneutem Laden neue Messwerte prüfen;
  Auto-Refresh ist freiwillig, das Publish-Intervall ist kein App-Timer
- Wenn nicht: Trainer publiziert manuell via `mosquitto_pub` und zeigt, dass
  die App das nächste Refresh übernimmt

### 5. Q&A und Vereinbarungen festhalten

Häufige Fragen:

- **Sensor liefert keine Werte?** → im `docker compose logs mosquitto` prüfen
- **Falsche Seriennummer?** → mit `mosquitto_sub -t 'suva/+/data' -v` schauen, was wirklich kommt
- **Topic-Format falsch?** → muss exakt `suva/<serial>/data` sein, sonst verwirft das Backend

## Optionale API-Endpoints (für Fortgeschrittene)

SuvaSense bietet mehr als die zwei Pflicht-Endpoints. Wer seine App
früh ausbauen will, kann schon hier einen Blick riskieren:

| Zweck | Endpoint |
|---|---|
| Alle Sensoren | `GET /api/v1/sensors` |
| Ein Sensor | `GET /api/v1/sensors/SN12345` |
| Aktuellster Stand pro Sensortyp | `GET /api/v1/sensors/SN12345/latest` |
| Verlauf nur BME680 | `GET /api/v1/sensors/SN12345/readings/bme680` |
| Filter Temperatur | `GET /api/v1/sensors/SN12345/readings/bme680?temp_c_min=20&temp_c_max=25` |

Details siehe [API-Vertrag](../projekt/api-vertrag.md).

## :material-check-all: Prüfpunkte bei Verwendung dieser Referenz

- [ ] Demo-Sensor läuft stabil (Trainer prüft Logs)
- [ ] Alle Lernenden wissen ihre API-URL und Demo-Seriennummer
- [ ] Für U3: tatsächlicher Browserfetch am zweiten Laptop geprüft;
      AE-App-Stand separat benennen, keine spontane AE-Pflichtsitzung

## Nächster Schritt

[Projekt: Integration](../tag-3/integration.md)
