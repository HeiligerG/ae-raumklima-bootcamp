# Theorie-Happen 6 – Live-Integration mit SuvaSense

> **Happen 6** von 6 an Tag 3. **Stretch – optional.**
> Dauer: ~10 min.

## Lernziel

Du weisst, wie die App mit dem **SuvaSense-Backend** verbunden
wird und was du brauchst, um sie lokal laufen zu lassen.

## Was ist SuvaSense?

**SuvaSense** ist unser eigenes Backend. Es liefert die
Sensordaten über eine REST-API. Das Backend ist in einem
**eigenen Repo** (`SuvaSense/`) und bleibt **unverändert**.

Wir nutzen es nur als Daten-Quelle.

## Was du brauchst

1. Der **SuvaSense-Server** läuft lokal (oder im Netzwerk).
2. Die **Basis-URL** des Servers steht in `API_BASE`.
3. Die App nutzt **dieselbe `getBundles`-Funktion** wie im
   Happen 2 (Fallback-Strategie).

```javascript
const API_BASE = 'http://<host>:8080/api/v1';
```

## Wie die App verbunden wird

```javascript
// Ersetzt die bisherigen Startaufrufe, nicht zusätzlich einfügen.
fillSensors();                         // Sensorliste separat laden
loadAndRender('DEMO-001');              // Start auch ohne Sensorliste
```

Dieses Anschlussbeispiel verwendet `fillSensors` und die
gemeinsame Ladefunktion `loadAndRender` aus dem Hauptprojekt.
Sie sperrt die Auswahl bis nach API-/Dateiabruf und Darstellung;
`finally` gibt sie auch bei Fehlern frei. Die Default-Option
hat den Wert `DEMO-001` (bekannte Seriennummer vom Trainer);
die Sensorliste wählt nicht still einen anderen Sensor aus.
Beim Datei-Fallback setzt `getBundles` die Auswahl wieder auf
diesen Demo-/Dateieintrag zurück, wie im [Projekt](integration.md).
`<host>` ist der Plattformhost vom Trainer. `API_BASE` enthält
Port und `/api/v1`, aber keinen vollständigen Sensor-Endpunkt.
Eine andere Demo-Seriennummer muss an allen Stellen passen:
HTML-Option (Wert/Text), `fillSensors`-`querySelector` und
Demo-Überspringen, `getBundles`-Fallback, Startaufruf und Konsolentests.

## Wenn der Server **nicht** läuft

Die App nutzt den **Fallback** aus Happen 2 und holt die Daten
aus `data.json`. Du kannst also auch ohne Server entwickeln und
testen.

**Test-Variante** mit gezieltem API-Ausfall:

1. App öffnen, Console (F12) öffnen.
2. In den DevTools nur `http://<host>:8080/api/v1/*` blockieren
   oder `API_BASE` vorübergehend auf einen falschen API-Pfad setzen.
   Lokalen Live Server und `data.json` erreichbar lassen.
3. Nach einem Live-Lauf Sensor wechseln; danach frisch neu laden,
   nun auch ohne Sensorliste.
4. Daten kommen aus `data.json`. In der Console steht eine
   Warnung. Die Auswahl zeigt den Demo-/Dateieintrag.
5. Blockierung aufheben bzw. Originaladresse wiederherstellen.

## Was noch fehlt (Stretch)

- **Auto-Refresh** alle 30 Sekunden (`setInterval`).
- **Lade-Spinner** während die Daten unterwegs sind.
- **Bessere Fehlermeldungen** im UI, nicht nur in der Konsole.
- **Chart.js** für eine hübsche Verlaufsgrafik.

Diese Features sind **freiwillig** und kommen in Tag 4 dran.

## Probier es aus

Im Idealfall ist die gewählte SuvaSense-Plattform bereits
erreichbar (Adresse vom Trainer). Falls nein: nicht schlimm,
der Fallback greift, solange lokaler Live Server und Datei erreichbar sind.

## Mehr Infos

- [`suvasense-backend.md`](../projekt/suvasense-backend.md) – Was
  das Backend liefert.
- [`api-vertrag.md`](../projekt/api-vertrag.md) – Wie die Endpunkte
  aussehen.
- [`fallback-strategie.md`](../projekt/fallback-strategie.md) –
  Wie der Fallback funktioniert.
