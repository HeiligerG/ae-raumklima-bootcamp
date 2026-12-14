# SuvaSense-Backend (Übersicht)

Diese Seite ist eine **kurze Übersicht** für Lernende. Die ausführliche
Doku der Endpoints und Datenformate steht im
[API-Vertrag](api-vertrag.md); die MQTT-Seite der Sensoren im
[Ingest-Vertrag](ingest-vertrag.md).

## Was ist SuvaSense?

SuvaSense ist die zentrale Daten- und Broker-Plattform des Bootcamps.
Sie besteht aus drei Docker-Services plus Postgres:

| Service    | Port (Host) | Zweck |
|------------|-------------|-------|
| backend    | 8080        | REST-API für die Lernenden-App (Go) |
| mosquitto  | 1883 / 9001 | MQTT-Broker für ESP32-Publishes |
| postgres   | 5432        | Persistenz (Tabellen `sensors`, `readings`) |
| pgadmin    | 5050        | Web-UI für die Postgres-DB |

PE baut die **Lernplattform**. Vor dem AE-Live-Schritt wählen die
Trainer diese oder eine getrennte Trainer-Referenz als Ziel. Du
brauchst die benannte Umgebung, API-Adresse und Seriennummer;
du baust als AE weder Backend noch Firmware um.

## Wo Aufbau und Betrieb dokumentiert sind

Nutze den aktiven PE-Kursstand, insbesondere
[Docker-Stack Tag 3](https://github.com/HeiligerG/pe-raumklima-bootcamp/blob/master/docs/tag-3/hands-on-docker-stack.md).
Diese Seite erweitert ihn nicht um eine zweite Betriebsanleitung.

Für die benannte Plattform prüfen die Verantwortlichen beispielsweise:

```bash
curl http://localhost:8080/health           # → {"status":"ok"}
docker compose ps                          # Status je Dienst prüfen, nicht alle haben Healthchecks
```

## Datenmodell in einem Satz

Pro MQTT-Message legt das Backend **eine Reading-Zeile pro vorhandenem
Sensortyp** (`bme680`, `veml7700`, `mpu6050`, `system`) in der DB ab.
Die API gruppiert diese Zeilen zu Push-Bundles mit gemeinsamem
`recorded_at`-Zeitstempel. Ein Bundle ist keine einzelne DB-Zeile.

## Wie eine Demo-Message reinkommt

Falls kein echtes ESP32 verfügbar ist, können die Plattformverantwortlichen
eine Message simulieren. Dafür eine **eigene Test-Seriennummer**
verwenden, nicht die Werte eines aktiven Geräts überschreiben:

```bash
docker compose exec mosquitto mosquitto_pub \
  -t suva/AE-TEST-001/data \
  -m '{"bme680":{"temp":23.4,"hum":51,"press":1013.2,"gas":145.6}}'
```

Anschliessend im Backend-Log sichtbar:

```
ingest ok serial=AE-TEST-001 topic=suva/AE-TEST-001/data
```

In der API sichtbar:

```bash
curl http://localhost:8080/api/v1/sensors
# {"page":1,"page_size":50,"items":[{"serial_number":"AE-TEST-001","status":"online",...}]}
```

## Wie Lernende die Daten sehen

```javascript
const API_BASE = 'http://<vom-trainer-bekanntgegeben>:8080/api/v1';

// Liste aller Sensoren
await fetch(`${API_BASE}/sensors`);

// Push-Bundles eines Sensors
await fetch(`${API_BASE}/sensors/SN12345/readings?page=1&page_size=10`);
// → { items: [{ recorded_at, readings: { bme680: { temp_c, hum_pct, … } } }, …] }
```

## Was ist mit `mock-api` im Codebase-Repo?

Im aktuellen Codebase-Repo gibt es **kein `mock-api/`**. Du brauchst
keinen zusätzlichen Server. Der Pflichtpfad nutzt die ausgewählte
SuvaSense-API und bei API-Fehlern die selbst angelegte `data.json`.

## Verweise

- [API-Vertrag](api-vertrag.md) – vollständige Endpoint-Liste und JSON-Schemas
- [Ingest-Vertrag](ingest-vertrag.md) – MQTT-Topic-Format und Payload
- [Architektur](architektur.md) – Schichten und Rollen
- Trainer-only: [Demo-Sensor-Setup](https://github.com/HeiligerG/ae-trainer-briefing/blob/master/docs/demo-sensor.md)
