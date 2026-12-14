# Demo-Checkliste

## Ziel der Demo

Du zeigst am Ende der Woche deine App vor allen anderen Lernenden und Trainern.

- Dauer: ca. 5 Minuten pro Person
- Format: Live-Demo der App + kurze Erklärung
- Du zeigst deinen eigenen Ablauf

## Demo-Ablauf auf einen Blick

```mermaid
flowchart TD
    V[Freiwillige Probe<br/>alleine] --> Q{Backup<br/>gewaehlt?}
    Q -->|Ja| V2[Backup-Video<br/>aufnehmen<br/>30-60 s]
    V2 --> D
    Q -->|Nein| D[Tag 5<br/>Live-Demo]
    D --> T1[Demo:<br/>App starten,<br/>Daten erklaeren]
    T1 --> T2[Demo:<br/>Verlauf zeigen,<br/>Datei-Fallback]
    T2 --> T3[Demo:<br/>Admin-Panel,<br/>Sensor-Wechsel]
    T3 --> Q2[Q&A]

    style V fill:#e1f5ff
    style V2 fill:#fff4e1
    style D fill:#ffe1e1
    style T1 fill:#fff4e1
    style T2 fill:#fff4e1
    style T3 fill:#fff4e1
    style T4 fill:#fff4e1
    style Q2 fill:#e1ffe1
```

**Was passiert in welcher Phase:**

| Zeit | Phase | Wer | Inhalt |
|---|---|---|---|
| Bei Bedarf vorher | Freiwillige Probe | Du | Optionales Backup aufnehmen |
| 0:00–0:30 | Begrüssung | Du | "Ich zeige meine App ..." |
| 0:30–2:30 | App + Daten | Du | Dashboard und tatsächliche Datenquelle zeigen |
| 2:30–3:30 | Verlauf + Datei-Fallback | Du | Datenweg erklären; nur API gezielt stören, lokale Datei erreichbar lassen |
| 3:30–4:00 | Admin-Panel | Du | Sensor-Auswahl erklären |
| 4:00–5:00 | Learnings | Du | Erkenntnis und ggf. kurze Frage |

**Total: ~5 Min pro Person.** Nicht überziehen, das Publikum wird unruhig.

## Checkliste für die Demo

### Vorbereitung

- [ ] App läuft lokal; Quelle ist bekannt (PE-Lernplattform, Referenz, Simulation oder Datei)
- [ ] Datei-Fallback gezielt getestet: nur API blockieren, Live Server und Datei erreichbar lassen; auch frisch ohne Sensorliste prüfen, danach Originaladresse wiederherstellen
- [ ] Alle Pflicht-Features sind umgesetzt
- [ ] Es gibt keine offensichtlichen Bugs
- [ ] Die App wurde mit verschiedenen Werten getestet (gut, kritisch, schlecht)
- [ ] Der Browser ist im Vollbild-Modus
- [ ] Die Schrift ist gross genug für den Beamer
- [ ] Ich weiss, was ich in welcher Reihenfolge zeige
- [ ] **Gewählte Plattform und Betriebsansprechperson sind bekannt**; bis Ende gemeinsamer Nutzung nicht ungefragt abschalten

### Ablauf der Demo

1. **Einleitung (~30 s)**
    - Wer bin ich?
    - Was zeigt meine App?
    - Welche Sensoren sind im Schulungsraum verteilt? (Seriennummern)

2. **App-Demo (~3 Min.)**
    - Dashboard zeigen
    - Sensor-Auswahl erklären (welche Seriennummer zeigt was)
    - Temperaturstatus R1 erklären (Farben), Feuchte nur anzeigen
    - Verlauf zeigen (Push-Bundle-Datenstruktur)
    - Datei-Fallback erklären (nur API stören, lokaler Server und Datei bleiben erreichbar)
    - Admin-Seite zeigen (falls vorhanden)
    - Optionales Feature zeigen (falls vorhanden, z. B. Lux aus VEML7700)

3. **Herausforderungen & Learnings (~1–1,5 Min.)**
    - Was war schwierig? (z. B. push-bundle-Struktur vs. einfaches Array)
    - Was haben wir gelernt? (z. B. async/await, try/catch)
    - Was würden wir nächstes Mal anders machen?

### Demo-Skript (Vorlage)

```markdown
## Demo-Skript

### Einstieg
- Seite öffnen
- Sensor-Auswahl oder Raum kurz erklären
- Temperatur und Luftfeuchtigkeit zeigen
- Auf Status-Farbe hinweisen (gut / kritisch / schlecht)

### Verlauf & Logik
- Verlauf einblenden
- Erklären, wie sich der Temperaturstatus R1 nur aus temp_c berechnet
- Zeigen, was bei kritischen Werten passiert

### Live-Integration & Datei-Fallback
- Datenquelle nennen, API gezielt blockieren → Demo-Dateidaten, Auswahl passt
- Blockierung entfernen / Originaladresse wiederherstellen → Live erneut laden
- Optional: Bonus-Feature zeigen
```

## Tipps für die Präsentation

!!! tip "Do's"
    - Vorher mindestens einmal durchlaufen
    - Langsam und deutlich sprechen
    - Blickkontakt zum Publikum
    - Bei Fehlern: ruhig bleiben, weitermachen
    - Ruhig und in deinem eigenen Tempo erklären

!!! warning "Don'ts"
    - Nicht den Code vorlesen
    - Nicht nur auf den Bildschirm schauen
    - Nicht zu schnell klicken
    - Keine Entschuldigungen («ist noch nicht fertig…»)
    - Nicht hektisch durch die Demo springen

## Bewertung (falls zutreffend)

- Funktioniert die App? (Pflichtumfang inkl. Live-Integration oder Fallback)
- Ist die App verständlich?
- Wurden eigene Ideen umgesetzt?
- Ist die Lösung nachvollziehbar erklärt?
- Präsentation klar und strukturiert?
