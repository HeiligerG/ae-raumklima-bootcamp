# Architektur

Das Bootcamp-Projekt besteht aus vier klar getrennten Schichten, die unabhängig voneinander gebaut und gewartet werden. PE baut seine **Lernplattform**; SuvaSense liefert den unveränderten Backend-/Firmwarestand. Vor U3 wählen die Trainer ausdrücklich die PE-Lernplattform oder eine getrennte Referenzplattform als Ziel der AE-App. Die Nachweise bleiben nach Umgebung getrennt.

## 4 Schichten aus AE-Sicht

```mermaid
flowchart TB
    subgraph S1[Schicht 1: Sensor / Hardware<br/>Plattformentwickler]
        ESP[ESP32 DevKitC<br/>+ BME680, MPU6050, VEML7700]
    end

    subgraph S2[Schicht 2: MQTT-Broker<br/>PE / gewählte Plattform]
        BR[Mosquitto<br/>tcp://0.0.0.0:1883]
    end

    subgraph S3[Schicht 3: Backend + DB<br/>PE / gewählte Plattform]
        BE[Go-Service<br/>HTTP :8080]
        DB[(PostgreSQL)]
        BE -.persistiert.-> DB
    end

    subgraph S4[Schicht 4: Web-App<br/>== DU BAUST DIESE ==]
        APP[Deine Web-App<br/>HTML/CSS/JS]
    end

    ESP -->|"MQTT publish<br/>suva/serial/data"| BR
    BR -->|"subscribe"| BE
    BE -->|"REST API<br/>GET /api/v1/..."| APP
```

**Die 4 Schichten aus AE-Sicht:**

- **Schicht 1 + 2 + 3** baust du **nicht** – die sind vorgegeben
- **Schicht 4** ist deine Aufgabe: die Web-App, die die REST-API konsumiert

## Datenfluss: vom Sensor zu deiner App

```mermaid
sequenceDiagram
    participant ESP as ESP32
    participant BR as Mosquitto-Broker
    participant BE as Backend (Go)
    participant DB as Postgres
    participant APP as Deine Web-App

    loop Alle 10 Sekunden
        ESP->>BR: PUBLISH suva/SN12345/data (JSON)
        BR->>BE: notify (Subscriber)
        BE->>BE: JSON parsen, Topic → serial_number
        BE->>DB: INSERT INTO readings ...
        DB-->>BE: OK
    end

    Note over APP: Deine App holt aktiv Daten
    APP->>BE: GET /api/v1/sensors/SN12345/readings?page_size=10
    BE->>DB: SELECT ...
    DB-->>BE: rows
    BE-->>APP: 200 OK + JSON (Push-Bundles)
```

**Drei wichtige Eigenschaften:**

1. **Push vom Sensor zum Server:** deine App sieht das nie direkt.
   Sensoren publishen, Backend speichert.
2. **Pull von deiner App:** du machst `GET /api/v1/sensors/...`
   wenn du Daten brauchst (z. B. bei Page-Load oder Auto-Refresh).
3. **Asynchron:** Sensor und App sind **entkoppelt**. Sensor
   pusht, wann er will; App pullt, wann sie will.

Die DB speichert **eine Reading-Zeile pro vorhandenem Sensortyp**.
Die API gruppiert diese Zeilen als Push-Bundles; sie speichert
nicht einfach ein Bundle als eine DB-Zeile. Firmware-Publishes
garantieren keinen verlustfreien Nachtransport bei Ausfällen.

## Verantwortlichkeiten

| Schicht          | Wer                  | Liefert |
|------------------|----------------------|---------|
| Sensor (Firmware)| PE mit vorbereiteter Firmware | Konfiguration und nachgewiesener MQTT-Publish auf `suva/<serial>/data`, keine Firmware-Neuentwicklung |
| Broker           | PE auf Lernplattform; Trainer auf getrennter Referenz | Mosquitto (Port 1883), Umgebung und Zuständigkeit benannt |
| Backend          | PE auf Lernplattform; Trainer auf getrennter Referenz | Unverändertes Backend, Postgres und REST-API |
| App              | Lernende             | Web-Frontend, das die REST-API konsumiert |

## Warum diese Trennung?

- **Plattformentwickler** müssen sich nicht mit Web-Apps auskennen
- **Lernende** müssen sich nicht mit Sensoren und MQTT auseinandersetzen
- **SuvaSense-Backend** ist die einzige Schnittstelle – der Vertrag steht in [API-Vertrag](api-vertrag.md)
- Jede Schicht kann unabhängig ersetzt werden, solange Topic- und JSON-Schema eingehalten werden

## Drei Repositories

```mermaid
flowchart LR
    DOK[ae-raumklima-bootcamp<br/>== Diese Doku hier ==]
    CB[ae-raumklima-bootcamp-codebase<br/>== Dein Code hier ==]
    SU[SuvaSense<br/>== unveränderter Plattformcode ==]

    DOK -.dokumentiert.-> CB
    DOK -.referenziert.-> SU
    CB -.konsumiert.-> SU
```

| Repo                                     | Inhalt                                         | Wer arbeitet hier               |
|------------------------------------------|------------------------------------------------|---------------------------------|
| `ae-raumklima-bootcamp`                  | Dieser Lernleitfaden (MkDocs)                  | Trainer (Doku)                  |
| `ae-raumklima-bootcamp-codebase`         | Lernenden-Code (`app/`)                        | Lernende                        |
| `SuvaSense`                              | Backend, Broker, vorbereitete Firmware         | PE integriert; Trainer betreut getrennte Referenz |

## SuvaSense-Stack

Den Aufbau der PE-Lernplattform beschreibt der aktive PE-Kursstand,
insbesondere [Docker-Stack Tag 3](https://github.com/HeiligerG/pe-raumklima-bootcamp/blob/master/docs/tag-3/hands-on-docker-stack.md).
Eine getrennte Trainer-Referenz ist ein Ersatz für die AE-Anbindung,
kein Nachweis für die PE-Umgebung. Diese AE-Seite ist keine zweite
Betriebsanleitung. Die vier Dienste erfüllen folgende Aufgaben:

| Service     | Port (Host) | Zweck                                  |
|-------------|-------------|----------------------------------------|
| backend     | 8080        | REST-API für die Lernenden-App         |
| mosquitto   | 1883, 9001  | MQTT-Broker für ESP32-Publishes        |
| postgres    | 5432        | Persistenz (Sensoren + Messwerte)      |
| pgadmin     | 5050        | Web-UI für die Postgres-DB (Inspektion)|

AE-Lernende bekommen API-Basisadresse, vollständigen Messwertendpunkt,
Seriennummer, Datenquelle und Betriebsansprechperson. Betrieb und
Abschalten stimmen die zuständigen Trainer nach der gemeinsamen Nutzung ab.

## Verbindung SuvaSense ↔ Lernenden-Workspace

- **API-URL**: vom Trainer zu Tag 3 mitgeteilt (typisch `http://192.168.1.42:8080/api/v1`)
- **Demo-Seriennummer**: vom Trainer zu Tag 3 mitgeteilt (typisch `SN12345` oder `DEMO-001`)
- **Datei-Fallback**: `app/data.json` wird im Projekt selbst angelegt.
  Ein `mock-api/` ist im aktuellen Codebase-Repo nicht vorhanden und
  wird für den Lernweg nicht benötigt.

## Verwandte Seiten

- [API-Vertrag](api-vertrag.md) – die REST-API im Detail
- [MQTT-Ingest-Vertrag](ingest-vertrag.md) – der Topic- und
  Payload-Vertrag (Schwester zum API-Vertrag)
- [Schnittstellen klären](../tag-2/schnittstellen.md) – wie der
  Datenvertrag mit den PE-Teams entsteht
