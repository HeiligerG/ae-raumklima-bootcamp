# Projekt Tag 3 – Sensor-Dropdown und API-Fallback

> Folgt [`projekt-anleitung-template.md`](../projekt/projekt-anleitung-template.md).

## Tagesziel

Am Ende des Tages hast du:

- Ein **Admin-Panel** mit Dropdown zur Sensor-Auswahl.
- Die echte **API-URL** als Ziel (nicht mehr `../api/`).
- Den **V2-Fallback** aktiv getestet (nur API-Anfragen stören,
  lokalen Live Server und Datei erreichbar lassen).
- Das **Layout finalisiert** – passt für die Demo am Tag 5.

Du arbeitest im **Hauptprojekt** `app/` weiter.

## Voraussetzungen

- Stand von Projekt Tag 2 ist fertig (Daten aus `data.json`
  oder API, Status, Verlauf).
- Die **API-URL** (vom Trainer aus dem
  [Trainer-Briefing](https://github.com/HeiligerG/ae-trainer-briefing))
  ist dir bekannt, z. B.
  `http://<host>:8080/api/v1`.
- Eine **Seriennummer** zum Testen (z. B. `DEMO-001`).
- Browser-Konsole offen (F12).

## Schritte

1. [Sensor-Dropdown im HTML](#schritt-1-sensor-dropdown-im-html)
2. [API-URL als Konstante](#schritt-2-api-url-als-konstante)
3. [Sensor-Liste dynamisch laden](#schritt-3-sensor-liste-dynamisch-laden)
4. [`change`-Event anbinden](#schritt-4-change-event-anbinden)
5. [Fallback aktiv testen](#schritt-5-fallback-aktiv-testen)
6. [Layout finalisieren](#schritt-6-layout-finalisieren)

---

## Schritt 1 – Sensor-Dropdown im HTML

**Lernziel**: Du kannst ein `<select>` mit einer bekannten
Demo-Option als Default anlegen.

**Was passiert**: Über den beiden Karten erscheint ein
Dropdown mit "DEMO-001 (Demo / Datei)".

### Datei

In `index.html`, **vor** `<main>` (oder oben in `<main>`):

```html
<header>
  <select id="sensor-select">
    <option value="DEMO-001">DEMO-001 (Demo / Datei)</option>
  </select>
</header>
```

### Probier es aus

Speichern, Browser neu laden. Über den Karten ist ein
Dropdown mit genau einer Option.

### Was schiefgehen kann

- **Dropdown erscheint nicht**. Das `<header>` ist ausserhalb
  von `<main>` und es gibt noch kein CSS dafür. Wir stylen es
  gleich in Schritt 6.

---

## Schritt 2 – API-URL als Konstante

**Lernziel**: Du kannst eine Konfiguration aus dem Code in
eine **Konstante oben** ziehen.

**Was passiert**: Die Konstante `API_BASE` ist da, und
`getBundles` benutzt sie.

### Datei

In `script.js`, **ganz oben**:

```javascript
const API_BASE = 'http://<host>:8080/api/v1';
```

> Ersetze `<host>` durch den Hostnamen oder die IP der gewählten
> Plattform vom Trainer. `API_BASE` enthält Port und `/api/v1`,
> aber noch keinen `/sensors/...`-Endpunkt. `localhost` wäre dein
> eigener Laptop, nicht der entfernte Plattformhost.

Im bestehenden `getBundles`, ersetze die URL-Zeile:

```javascript
const url = `${API_BASE}/sensors/${serial}/readings?page=1&page_size=10`;
```

Ergänze im bestehenden `catch` von `getBundles` vor dem Laden
der Datei diese Zeile:

```javascript
document.getElementById('sensor-select').value = 'DEMO-001';
```

Die Datei enthält die Demo-Daten aus Tag 2, nicht Messwerte des
zuletzt gewählten anderen Sensors. Beim Fallback springt die
Auswahl deshalb auf den klar bezeichneten Demo-/Dateieintrag
zurück. Die Konsolenwarnung zeigt, dass die Datei verwendet wird.
Beide Ladepfade geben weiterhin unverändert `data.items` zurück.

### Probier es aus

Konsole:

```javascript
getBundles('DEMO-001').then(items => console.log(items.length));
```

Wenn der Server läuft, kommt eine Zahl (10 oder so). Wenn der
Server down ist, kommt die gewohnte Fallback-Warnung.

---

## Schritt 3 – Sensor-Liste dynamisch laden

**Lernziel**: Du kannst mit `fetch` eine Liste holen und in
ein Dropdown einfügen.

**Was passiert**: Das Dropdown zeigt jetzt eine Liste echter
Sensoren vom Server (oder zumindest die Demo-/Dateioption, wenn
der Server down ist).

### Datei

In `script.js`:

```javascript
async function fillSensors() {
  try {
    const response = await fetch(`${API_BASE}/sensors`);
    if (!response.ok) throw new Error('Sensors API ' + response.status);
    const data = await response.json();

    const select = document.getElementById('sensor-select');
    const selectedSerial = select.value;
    const demoOption = select.querySelector('option[value="DEMO-001"]');
    select.replaceChildren(demoOption);

    data.items.forEach(s => {
      if (s.serial_number === 'DEMO-001') return;
      const opt = document.createElement('option');
      opt.value = s.serial_number;
      opt.textContent = s.serial_number;
      select.appendChild(opt);
    });
    select.value = selectedSerial;
  } catch (e) {
    console.warn('Sensor-Liste nicht ladbar:', e);
  }
}
```

`items` ist die Sensorliste; `serial_number` ist Wert und
Beschriftung. Die bekannte Demo-Option bleibt erhalten und
ausgewählt. `selectedSerial` erhält die aktuelle Auswahl auch dann,
wenn eine verspätete Listenantwort nach dem Start eintrifft.
Wir wählen nicht automatisch den ersten anderen
Sensor, während noch Demo-Daten angezeigt werden. Den einmaligen
Startaufruf ergänzen wir zusammen mit dem Haupt-Aufruf in Schritt 4.

### Probier es aus

Speichern, Browser neu laden und in der Konsole `fillSensors()`
zum Testen aufrufen. Wenn der Trainer-Server läuft:
das Dropdown zeigt Seriennummern neben dem Demo-/Dateieintrag.
Wenn nicht: nur die Demo-/Dateioption.

### Was schiefgehen kann

- **Nur Demo-/Dateioption sichtbar**. Sensorliste nicht erreichbar –
  die Messwerte werden trotzdem separat geladen.
- **`replaceChildren is not a function`**. Browser zu alt.

---

## Schritt 4 – `change`-Event anbinden

**Lernziel**: Du kannst auf eine Dropdown-Auswahl reagieren
und Daten neu laden.

**Was passiert**: Wenn du einen Sensor im Dropdown wählst,
laden die Karten und der Verlauf neu.

### Datei

In `script.js`, **ersetze** den Haupt-Aufruf am Ende:

```javascript
const select = document.getElementById('sensor-select');

async function loadAndRender(serial) {
  if (!serial || select.disabled) return;
  select.disabled = true;
  try {
    const items = await getBundles(serial);
    showCurrent(items);
    renderHistory(items);
    showStatus(items);
  } catch (error) {
    console.warn('Daten konnten nicht geladen werden:', error);
  } finally {
    select.disabled = false;
  }
}

select.addEventListener('change', () => {
  loadAndRender(select.value);
});

fillSensors();
loadAndRender('DEMO-001');
```

Dieser **eine initiale Messwertaufruf** ersetzt den Haupt-Aufruf
von Tag 2. Er wartet nicht auf `fillSensors`: Auch beim frischen
Start ohne Sensorliste erreicht die App die Dateidaten. Verwende
die vom Trainer bestätigte Demo-Seriennummer; im Beispiel ist es
`DEMO-001`. Falls sie anders lautet, ersetze **alle** Vorkommen:
in der HTML-Default-Option (Wert und Beschriftung), im
`querySelector` und im Überspringen des Demo-Eintrags in
`fillSensors`, im `catch` von `getBundles`, im Startaufruf und
in den Konsolentests. Die Beispieldatei muss zu diesem Demo gehören.

`loadAndRender` sperrt die Auswahl **vor** dem ersten `await`
bis nach dem gesamten Abruf inklusive Datei-Fallback und Darstellung.
Der Guard überspringt weitere Aufrufe währenddessen. So kann weder
die Startantwort noch eine langsamere Antwort einen neu gewählten
Sensor überschreiben. `finally` gibt die Auswahl auch dann frei,
wenn API **und** Datei fehlschlagen; eine zusätzliche Fehler-UI ist
nicht nötig. Auch der Start benutzt dieselbe Funktion.

### Probier es aus

Im Dropdown einen Sensor wählen. Karten und Verlauf
aktualisieren sich.

Mit gedrosselten API-Anfragen prüfen: Schon während des initialen
Abrufs ist das Dropdown gesperrt; auch bei einem späteren Wechsel
bleibt es bis nach dem Datei-Fallback gesperrt. Zum Fehlerpfad die
API gezielt blockieren und `data.json` kurz umbenennen: Trotz
Konsolenfehler muss die Auswahl wieder bedienbar werden. Danach
Dateiname und API-Adresse/Blockierung unbedingt wiederherstellen.

### Was schiefgehen kann

- **`change` wird nicht ausgelöst**. Browser hat den Tab nicht
  neu geladen. **`F5` drücken**.
- **`Cannot read property 'value' of null`**. Das `<select>`
  fehlt oder seine ID stimmt nicht; eine fehlende Sensorliste
  macht das vorhandene HTML-Element nicht zu `null`.

---

## Schritt 5 – Fallback aktiv testen

**Lernziel**: Du kannst **selber prüfen**, dass der Fallback
wirklich greift.

**Was passiert**: Du weisst, **wie** du den Fallback siehst.

### Test-Variante A: API-Anfragen gezielt blockieren

1. App ist offen, Daten kommen vom Server, Konsole zeigt
   **keine** Warnung.
2. Blockiere in den DevTools nur Anfragen an
   `http://<host>:8080/api/v1/*` (Request Blocking).
   Lasse den lokalen Live Server und `data.json` erreichbar.
3. Wechsle zuerst den Sensor nach einem Live-Lauf und lade
   danach die Seite frisch neu, nun auch ohne Sensorliste.
4. Konsolen-Warnung erscheint:
   `API nicht erreichbar, fallback auf data.json: …`.
5. Daten kommen aus `data.json`; ausgewählt ist der Demo-/Dateieintrag.
6. Hebe die Blockierung auf und prüfe den Live-Aufruf erneut.

### Test-Variante B: Temporär falsche API-Basisadresse

1. App ist offen.
2. Notiere die Originaladresse und setze `API_BASE` vorübergehend
   auf `http://<host>:8080/api-test-nicht-vorhanden`.
3. Speichern und frisch neu laden: Auch ohne Sensorliste müssen
   Karten, Verlauf und Status aus `data.json` erscheinen.
4. Konsolen-Warnung erscheint; die Auswahl zeigt den Demo-/Dateieintrag.
5. Stelle die Originaladresse wieder her und prüfe den Live-Aufruf.

Der vollständige Browser-Offline-Modus blockiert unter Umständen
auch App und Datei. Er ist deshalb kein verlässlicher Test dieses
Datei-Fallbacks. Ein erfolgreicher API-Aufruf mit alten Messwerten
ist ebenfalls kein API-Ausfall.

### Was du dokumentierst

Notiere dir kurz:

- Welche Seriennummer du verwendet hast.
- Welche Variante du getestet hast (A oder B).
- Ob der Status nach dem Fallback noch stimmt.

---

## Schritt 6 – Layout finalisieren

**Lernziel**: Du kannst die App so stylen, dass sie für die
Demo **gut aussieht**.

**Was passiert**: Header, Karten, Verlauf sind ordentlich
angeordnet.

### Datei

In `style.css`:

```css
body {
  font-family: system-ui, sans-serif;
  background: #f5f5f5;
  color: #222;
  margin: 0;
}

header {
  background: #00695c;
  color: white;
  padding: 16px;
}

header select {
  font-size: 1rem;
  padding: 6px 12px;
  border-radius: 4px;
  border: none;
}

main {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  padding: 16px;
  max-width: 960px;
  margin: 0 auto;
}

.card {
  flex: 1 1 280px;
  background: white;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card h1 {
  font-size: 1rem;
  color: #555;
  margin: 0 0 8px;
}

.card p {
  font-size: 2rem;
  color: #222;
  margin: 0;
}

#history-card {
  flex-basis: 100%;
}

#history-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

#history-list li {
  padding: 8px 0;
  border-bottom: 1px solid #eee;
  font-size: 1rem;
}

.status {
  display: inline-block;
  margin-top: 8px;
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 1rem;
  font-weight: bold;
}

.status.gut      { background: #e8f5e9; color: #2e7d32; }
.status.kritisch { background: #fff3e0; color: #e65100; }
.status.schlecht { background: #ffebee; color: #c62828; }

@media (max-width: 600px) {
  main {
    flex-direction: column;
  }

  .card p {
    font-size: 1.5rem;
  }
}
```

### Probier es aus

Speichern, Browser neu laden. Die App sieht jetzt **poliert**
aus – Header in Teal, Karten weiss, Status-Pille mit Farbe.

---

## Definition of Done

- [ ] `<select>` mit Dropdown für Sensoren sichtbar.
- [ ] Sensor-Liste wird dynamisch vom Server geladen
      (oder Default, wenn Server down).
- [ ] Bei Sensor-Wechsel laden alle Karten + Verlauf + Status.
- [ ] Fallback ist **aktiv getestet** mit einer der beiden
      Varianten dokumentiert.
- [ ] Layout ist mobile-tauglich (geprüft im DevTools-Modus).
- [ ] **Kein `localStorage`**.
- [ ] Code committed und gepusht.

## Wie weiter?

Im **Projekt Tag 4** (freiwillig): Polish, Bugs fixen,
optionale Features. Die App ist ab Tag 3 **funktional
komplett**.

## Wo gibt's Hilfe?

- Trainer (1:1).
- [Theorie-Happen Tag 3](../tag-3/index.md).
- [Fallback-Strategie-Doku](../projekt/fallback-strategie.md).
- [Trainer-Briefing: Demo-Sensor einrichten](https://github.com/HeiligerG/ae-trainer-briefing/blob/master/docs/demo-sensor.md).
