# Theorie-Happen 4 – fetch und async/await

> **Happen 4** von 6 an Tag 2. Dauer: ~10 min.

## Lernziel

Du kannst mit **`fetch()`** und **`async/await`** Daten von einem
Server (oder aus einer Datei) laden.

## Was ist `fetch`?

**`fetch`** ist eine eingebaute Funktion im Browser. Sie ruft eine
**URL** auf und liefert die **Antwort**.

```javascript
const response = await fetch('http://<host>:8080/api/v1/sensors');
```

Die Antwort ist erst ein **Response-Objekt** – noch keine Daten.
Daraus machen wir JSON:

```javascript
const data = await response.json();
```

## Warum `await`?

`fetch` ist **asynchron**: der Server braucht Zeit. Ohne
`await` würde JavaScript sofort weitermachen, **bevor** die
Antwort da ist.

Mit `await` sagst du: "Warte hier, bis die Antwort da ist".

`await` geht **nur in `async`-Funktionen**. So sieht es komplett
aus:

```javascript
async function getData() {
  const response = await fetch('http://<host>:8080/api/v1/sensors');
  const data = await response.json();
  return data;
}
```

## Fehler prüfen

Der Server kann einen **Fehler-Code** schicken (z. B. 404 oder
500). `fetch` wirft dann **keinen** Fehler, sondern liefert eine
Antwort mit `response.ok === false`. Deshalb prüfen wir:

```javascript
const response = await fetch('http://<host>:8080/api/v1/sensors');
if (!response.ok) {
  throw new Error('Server Fehler: ' + response.status);
}
```

## Komplettes Beispiel

```javascript
async function getBundles(serial) {
  try {
    const url = 'http://<host>:8080/api/v1/sensors/' + serial + '/readings';
    const response = await fetch(url);
    if (!response.ok) throw new Error('API ' + response.status);
    const data = await response.json();
    return data.items;
  } catch (err) {
    console.warn('Konnte Daten nicht laden:', err);
    return [];
  }
}
```

## Probier es aus

Ersetze `<host>` durch Hostname/IP der Plattform vom Trainer.
Die Beispiele oben verwenden vollständige Endpunkt-URLs;
`API_BASE` wäre nur `http://<host>:8080/api/v1`.
`localhost` bezeichnet deinen eigenen Laptop, nicht den entfernten Server.

Im Browser (F12 → Console) – aber nur falls die API bereits
erreichbar ist. Sonst wartet das auf Tag 3. Dieses isolierte
Fetch-Beispiel gibt bei Fehlern eine leere Liste zurück; den
Datei-Fallback zeigt das Hauptprojekt separat.
