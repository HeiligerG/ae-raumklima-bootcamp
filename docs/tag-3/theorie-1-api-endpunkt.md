# Theorie-Happen 1 – API-Endpunkt verstehen

> **Happen 1** von 6 an Tag 3. Dauer: ~10 min.

## Lernziel

Du kannst eine **API-URL** lesen und weisst, **welche Daten** der
Server zurückgibt.

## Was ist eine API?

**API** steht für *Application Programming Interface*. Für uns
heisst das: ein **URL-Schema**, mit dem der Server Daten liefert.
Du schickst eine URL, der Server antwortet mit **JSON**.

## Beispiel: Sensormesswerte laden

```
GET http://<host>:8080/api/v1/sensors/abc-123/readings?page=1&page_size=10
```

So liest du die URL:

| Teil | Was es bedeutet |
|---|---|
| `GET` | HTTP-Methode. Wir **holen** Daten. |
| `http://<host>:8080/api/v1` | API-Basisadresse der gewählten Plattform. |
| `/sensors/abc-123/readings` | Pfad. Sensor mit der ID `abc-123`. |
| `?page=1&page_size=10` | Query-Parameter. Seite 1, 10 Einträge pro Seite. |

## Wie der Server antwortet

Der Server liefert **JSON**:

```json
{
  "page": 1,
  "page_size": 10,
  "items": [
    {
      "recorded_at": "2024-01-01T08:30:00Z",
      "readings": { "bme680": { "temp_c": 23.4, "hum_pct": 42.0 } }
    }
  ]
}
```

- `page` und `page_size` sind Meta-Daten (hier ein Antwortauszug).
- `items` ist die **Liste** der Messwerte.
- `recorded_at` ist die Messzeit; `readings.bme680` enthält
  `temp_c` und `hum_pct`, wie in `app/data.json`.

> Hinweis: Das Datum oben ist ein **technisches Beispiel** für die
> ISO-8601-Form. Es ist **kein** Bootcamp-Datum.

## In JavaScript: URL bauen

Du baust die URL **zusammen**. Nimm nicht die volle URL als
String, sondern **kombiniere** Teile:

```javascript
const API_BASE = 'http://<host>:8080/api/v1';
const serial = 'abc-123';
const url = API_BASE + '/sensors/' + serial + '/readings?page=1&page_size=10';
```

Oder mit **Template-String** (Backticks, `${...}`):

```javascript
const url = `${API_BASE}/sensors/${serial}/readings?page=1&page_size=10`;
```

Beides ist gleich. Template-Strings sind **lesbarer**.

## Probier es aus

Konsole (F12):

```javascript
const API_BASE = 'http://<host>:8080/api/v1';
const url = `${API_BASE}/sensors/abc-123/readings?page=1&page_size=10`;
url;
```

Du siehst die fertige URL als String.

Ersetze `<host>` durch die Hostname/IP-Angabe vom Trainer.
Auf deinem Laptop wäre `localhost` dein eigener Rechner, nicht
der entfernte Plattformhost. Die API-Basis endet bei `/api/v1`;
erst mit `/sensors/...` und Query wird sie zum vollständigen Endpunkt.

## Mehr Infos

- [`api-vertrag.md`](../projekt/api-vertrag.md) – Vollständiger API-Vertrag.
