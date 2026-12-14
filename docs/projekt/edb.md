# EDB – Entwickler Digital Business

!!! info "Was ist EDB?"
    **EDB** steht für **Entwickler Digital Business**. Das ist ein
    separates Team im Bootcamp mit drei Aufgaben:

    1. **Nutzung und Regeln klären** – EDB beschreibt die
       Zielgruppe, dokumentiert das abgestimmte Temperaturmodell R1
       und prüft dessen verständliche Darstellung.
    2. **Nutzertests auswerten** – EDB sammelt Beobachtungen und
       priorisiert Rückmeldungen, statt AE-Code zu schreiben.
    3. **Ergebnisse und Demo abstimmen** – EDB liefert seine
       Business-Sicht für den gemeinsamen Abschluss an Tag 5.
       Moderation und Reihenfolge werden vereinbart; EDB ist
       nicht pauschal für technischen Support verantwortlich.

    **EDB ist NICHT das Plattform-Team** (das ist PE). EDB
    dokumentiert den aktiven **Regelstand** und begründete
    Änderungsvorschläge; PE liefert die **Plattform**. Bis zur
    abgestimmten Freigabe eines Nachfolgers bleibt R1 gültig.

## Schwellenwerte (abgestimmtes Bootcampmodell R1)

Für den Pflichtstand gilt das gemeinsam abgestimmte **Bootcampmodell
R1**. Du verwendest es unverändert in `tempStatus()`.

| Status | Temperatur (°C) | Anzeige |
|---|---|---|
| :material-check-circle: **gut** | 20 bis 26 einschliesslich | Grün |
| :material-alert: **kritisch** | 18 bis unter 20 oder über 26 bis 28 | Orange |
| :material-close-circle: **schlecht** | Unter 18 oder über 28 | Rot |

### Erklärung der Schwellen

**Warum 20–26 °C "gut"?** R1 verwendet diesen Bereich als
gemeinsame Lernregel. Beide Grenzen gehören zu "gut";
auch 25,5 °C ist deshalb gut.

**Warum die äusseren Bereiche "kritisch"?** 18 bis unter 20 °C
und über 26 bis 28 °C bilden die zweite Stufe des Lernmodells.
18 und 28 °C sind kritisch, nicht schlecht.

**Warum ausserhalb 18–28 °C "schlecht"?** So ist die dritte
Stufe von R1 definiert. Diese Bezeichnung ist keine medizinische
Bewertung, Gesundheitswarnung oder Aussage über eine Norm.

### Feuchteanzeige

Die App zeigt `hum_pct` in Prozent. Dieser Wert fliesst nicht
in R1 ein. Es gibt keinen zusätzlichen Feuchtestatus im
Pflichtumfang und keine kombinierte Bewertung der Luftqualität.

### Warum die Werte fix sind

- Du **wählst die Werte nicht selbst** – R1 hält die Apps vergleichbar.
- Du **erfindest keine Normbegründung** – R1 ist ein Bootcampmodell.
- EDB hält Regeln und Prüfergebnisse im **bereitgestellten aktiven
  Kursstand** fest. Eine öffentliche EDB-Website ist nicht bestätigt.
- Du **verwendest sie** in deinem Code (`tempStatus()`-Funktion)
  und kannst die Randwerte erklären.

!!! note "Gemeinsame Vergleichsbasis"
    Falls deine Ergebnisse von R1 abweichen, gleiche Funktion
    und Testwerte mit dem Trainer ab. Es geht um Lernen und
    eine nachvollziehbare Darstellung, nicht um Disqualifikation.

## EDB kontaktieren

**Wie?** Ganz einfach: **EDB-Lernende sind im Raum** – du
gehst zu ihnen hin und fragst. Kein Slack, keine E-Mail, kein
Ticketsystem. EDB macht mit, ist vor Ort, und antwortet direkt.

**Wann?**

- **Vor dem Coden:** Du brauchst die Schwellenwerte? Frag die
  EDB-Lernenden – sie geben dir die exakten Werte
- **Während der Entwicklung:** Du bist unsicher, wie ein Sensor-Wert
  zu interpretieren ist? Frag EDB
- **Für die Demo-Show:** Du willst wissen, wie die Schwellen visuell
  dargestellt werden sollen? Frag EDB

!!! info "EDB ist KEIN Notifikations-Service"
    EDB ist **kein** Monitoring- oder Alerting-Tool. Du musst EDB
    **nicht informieren**, wenn dein Sensor-Status "schlecht"
    wird – die App zeigt das einfach rot an, das ist genug. EDB
    ist die **Quelle der Schwellenwerte**, nicht der Empfänger
    von Alarmen.

!!! info "Diese Doku ist read-only"
    Diese Seite ist auf GitHub Pages gehostet (read-only). Es
    gibt kein Formular, kein Ticket-System, kein Issue-Tracker
    hier. Für alles Interaktive: direkt mit den EDB-Lernenden
    sprechen.

## EDB beim gemeinsamen Abschluss (Tag 5)

- EDB präsentiert Zielgruppe, Regeln, Nutzertests und Erkenntnisse
- PE zeigt die Plattform-Sicht, AE die jeweilige App
- AE-Lernende präsentieren ihre Apps einzeln
- Reihenfolge und Moderation werden im bestehenden Tagesrahmen
  abgesprochen. Technische Probleme gehen an die zuständigen
  AE-/PE-Trainer, nicht pauschal an EDB.

## Verwandte Seiten

- [Temperaturstatus im Projekt Tag 2](../tag-2/projekt-statuslogik-verlauf.md#schritt-3-tempstatus-funktion)
- [tag-2/projekt-statuslogik-verlauf.md – Statuslogik mit EDB-Werten](../tag-2/projekt-statuslogik-verlauf.md)
- [tag-3/retro.md – Cross-funktionale Retro mit EDB](../tag-3/retro.md)
- [Definition of Done](definition-of-done.md) – dein technischer Selbstcheck
