# Arbeitsweise

## Das Bootcamp-Modell

Tag 1–3 folgen dem bestehenden V2-Rhythmus; die Tagesseiten
geben die jeweiligen Inhalte und Zeitrahmen vor:

```mermaid
graph TD
    T[Theorie-Happen mit Live-Coding] --> U[Eigenständige Übung]
    U --> P[Hauptprojekt]
    P --> C[Trainer-Abschluss-Live-Coding]
```

## :material-account: Du arbeitest allein

!!! info "Wichtigste Änderung zu früheren Bootcamps"
    Du arbeitest **alleine** an deinem Dashboard. Jeder hat sein
    eigenes Fork des Codebase-Repos. Es gibt keine Teams, keine
    Pair-Programming-Sessions im Lernmaterial.

    **Schnittstellen mit PE/EDB:** Die Trainer stimmen die nötigen
    Übergaben im bestehenden Kursrahmen ab. Technische Referenzen
    begründen keine zusätzlichen gemeinsamen Pflichttermine.

## Tagesablauf

### :material-weather-sunny: Kurzer Selbstcheck (bei Bedarf)

Fragen zur Orientierung, kein zusätzlicher Pflichtblock:

- Was habe ich gestern geschafft?
- Was nehme ich mir heute vor?
- Wo brauche ich Hilfe?

### :material-book-open-outline: Theorie-Happen mit Live-Coding

Der Trainer gibt einen Input zum heutigen Thema. Du lernst
**Konzepte** und siehst dazwischen kurze Live-Coding-Snippets.
Danach vertiefst du das Wissen in der eigenständigen Übung.

### :material-pencil-outline: Übung

Eine geführte Schritt-für-Schritt-Aufgabe. Du probierst das
neue Wissen direkt aus, indem du Beispiel-Code **abtippst** und
verstehst, was passiert. **Du arbeitest allein**, fragst bei
Bedarf den Trainer.

### :material-hammer-wrench: Projekt

Arbeit an deiner eigenen Web-App. Du setzt um, was im
[Backlog](../projekt/backlog.md) zum jeweiligen Tagesziel steht.

### :material-clipboard-check-outline: Trainer-Live-Coding und Selbstcheck

Der Trainer zeigt den Tagesstand. Mit dem Checkpoint prüfst du:

- Was habe ich heute gelernt?
- Was habe ich gebaut?
- Was ist noch offen?
- Funktioniert mein Dashboard?

Tag 4 bleibt freies Arbeiten mit freiwilligen Angeboten. Tag 5
ist für Demo und Abschluss reserviert, ohne neuen Stoff.

## :material-help-circle: Hilfe-Hierarchie

In dieser Reihenfolge:

1. **W3Schools** – Tutorial + Referenz auf einer Seite
2. **MDN** – präzise Details, wenn W3Schools zu oberflächlich ist
3. **DevTools (F12)** – Konsole zeigt oft die Antwort
4. **Trainer fragen** – 1:1, kurze präzise Frage

Siehe [Quellen und KI-Verbot](../projekt/quellen.md) für Details.

**Was NICHT:**
- KI für Fragen oder Code (verboten)
- Andere Lernende um Code abschreiben (Einzelarbeit!)

## :material-source-branch: Git-Workflow

Auch in der Einzelarbeit nutzt du einen einfachen Standard-Workflow:

1. eigenen Branch anlegen
2. dort arbeiten
3. committen
4. in deinen Fork pushen

Du arbeitest also **alleine**, aber **nicht direkt auf `main`**.

## :material-book-multiple: Definition of Done (für dich)

Eine Aufgabe gilt als erledigt, wenn:

- [ ] Der Code ist geschrieben
- [ ] Der Code ist in deinem Fork committed
- [ ] Die Funktion ist manuell getestet (Browser)
- [ ] Es gibt keine roten Fehler in der Konsole
- [ ] Du verstehst, **warum** der Code funktioniert (nicht nur,
      **dass** er funktioniert)

Mehr dazu: [Definition of Done](../projekt/definition-of-done.md)

!!! success "Das Wichtigste"
    Es geht nicht um Perfektion. Es geht darum, dass du am Ende
    der Woche eine **funktionierende App** hast und **weist, wie du
    sie gebaut hast**.

    Du bist der einzige, der deine App braucht. Kein Team,
    kein Code-Review – nur du und dein Trainer.
