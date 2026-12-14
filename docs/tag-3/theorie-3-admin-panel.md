# Theorie-Happen 3 – Admin-Panel mit Dropdown

> **Happen 3** von 6 an Tag 3. Dauer: ~10 min.

## Lernziel

Du kannst ein **Dropdown** im HTML anlegen und sein **`change`-
Event** mit JavaScript behandeln.

## Was ist ein Admin-Panel?

Im Admin-Panel wählt man den **Sensor** aus, dessen Daten man
sehen will. Dafür gibt es ein Dropdown.

```
[Sensor wählen ▼]
  DEMO-001 (Demo / Datei)
  abc-123
  xyz-789
```

## HTML: das Dropdown

```html
<select id="sensor-select">
  <option value="DEMO-001">DEMO-001 (Demo / Datei)</option>
  <option value="abc-123">abc-123</option>
  <option value="xyz-789">xyz-789</option>
</select>
```

- `<select>` ist die Dropdown-Box.
- Jede `<option>` ist ein Eintrag. `value` ist die Sensor-ID.

## JavaScript: auf Auswahl reagieren

Wir wollen: wenn der Nutzer eine andere Option wählt, sollen die
Daten **neu geladen** werden.

```javascript
const select = document.getElementById('sensor-select');

select.addEventListener('change', () => {
  loadAndRender(select.value);
});
```

Schritt für Schritt:

1. **`addEventListener('change', …)`** – reagiert auf eine neue
   Auswahl.
2. **`select.value`** – die gewählte `value` (z. B. `"abc-123"`).
3. **`loadAndRender(serial)`** – die im [Hauptprojekt](integration.md)
   gezeigte gemeinsame Ladefunktion sperrt die Auswahl, lädt mit
   `getBundles` inklusive Fallback und ruft `showCurrent`,
   `renderHistory`, `showStatus` auf.
4. **`finally`** gibt die Auswahl auch bei Fehlern wieder frei.
   Der Guard verhindert überlappende Aufrufe, auch beim Start.

## Liste der Sensoren dynamisch

Oft kennen wir die Sensoren nicht im Voraus. Sie kommen von
**einem anderen Endpunkt derselben API** (`${API_BASE}/sensors`):

```javascript
async function fillSensors() {
  try {
    const response = await fetch(`${API_BASE}/sensors`);
    if (!response.ok) throw new Error('Sensors API ' + response.status);
    const data = await response.json();

    const select = document.getElementById('sensor-select');
    const selectedSerial = select.value;
    const demoOption = select.querySelector('option[value="DEMO-001"]');
    select.replaceChildren(demoOption); // Demo behalten – kein innerHTML

    for (const sensor of data.items) {
      if (sensor.serial_number === 'DEMO-001') continue;
      const option = document.createElement('option');
      option.value = sensor.serial_number;
      option.textContent = sensor.serial_number;
      select.appendChild(option);
    }
    select.value = selectedSerial;
  } catch (error) {
    console.warn('Sensor-Liste nicht ladbar:', error);
  }
}
```

Die API liefert ein Objekt mit `items`, darin Sensoren mit
`serial_number` (kein zugesichertes Raumfeld). Die bekannte
Demo-Option bleibt beim Start ausgewählt, passend zum initialen
Messwertaufruf. `selectedSerial` erhält bei verspäteter Listenantwort
die inzwischen aktuelle Auswahl.
Der Messwertaufruf startet im [Hauptprojekt](integration.md) separat,
unabhängig vom Erfolg von `fillSensors`. Dort setzt auch der
Datei-Fallback die Auswahl auf den Demo-/Dateieintrag zurück.

Falls der Trainer statt `DEMO-001` eine andere Demo-Seriennummer
vorgibt, alle Stellen zusammen anpassen: Wert und Text der
HTML-Option, `querySelector` und Demo-Überspringen in `fillSensors`,
Fallback-Zuweisung in `getBundles`, Startaufruf und Konsolentests.
Die lokale Datei enthält die Daten dieses Demos, nicht eines anderen Sensors.

**Wichtig**: Wir benutzen **`replaceChildren()`** zum Leeren, nicht
`innerHTML = ''`. Für die einzelnen Optionen setzen wir `value` und
`textContent` über Properties. **Niemals** `innerHTML` mit Daten.

## Probier es aus

Konsole (F12): lege im DOM zuerst ein `<select>` an, dann ändere
ihren Wert programmatisch:

```javascript
const s = document.body.appendChild(document.createElement('select'));
s.id = 'sensor-select';
s.addEventListener('change', () => console.log('gewählt:', s.value));
document.body.appendChild(document.createElement('option')).value = 'x';
```

(Hinweis: dieses Beispiel ist vereinfacht – es soll nur zeigen,
dass Events ankommen.)
