# Changelog

Alle relevanten Änderungen am Lernleitfaden werden hier nach
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/) festgehalten.

## [Unreleased]

### Fixed

- Auswahl während des gesamten Messwertabrufs inklusive Datei-Fallback
  gesperrt und in `finally` auch nach Fehlern freigegeben; Start und
  optionale Timer verwenden dieselbe Ladefunktion. Alle anzupassenden
  Demo-Serial-Stellen sind ausdrücklich genannt.
- Übungen legen ihre Ordner und flachen JSON-Dateien eigenständig an;
  Aufgaben, aufklappbare Lösungen, relative Links und Navigation passen zusammen.
- Ältere Übersichten, Checklisten und Demo-Vorlagen auf Temperaturmodell
  R1, Datei-Fallback, Sensor-Dropdown und Abschluss an Tag 5 abgestimmt,
  ohne neue Tag-4-Pflicht oder zusätzliche AE-Sitzungen.
- Plattformrollen und Ingest-Grenzen klargestellt; Aufbau/Betrieb bleiben
  im PE-Kursstand. Optionale Charts werden nach dem Laden aktualisiert.
- Setup und Codebase-README-Hinweise nennen selbst anzulegende Dateien,
  getrennte Übungsordner und einen bestehenden Arbeitsbranch; nachgewiesene
  Link-/Ankerziele und veraltete V2-Statushinweise korrigiert.
- Tag 1 erhält beim Ergänzen der zweiten Karte das HTML-Grundgerüst;
  DOM-Beispiele ändern nur das Wertelement statt der ganzen Karte.
- Hauptprojekt und direkt zugehörige Theoriebeispiele an Tag 2/3
  verwenden einheitlich `items`, `recorded_at` und `readings.bme680`.
- API-Beispiele verwenden Port 8080 und `/api/v1`; die Sensorliste
  liest `items` und zeigt `serial_number` statt nicht gelieferter Räume.
- Der Messwertabruf startet unabhängig von der Sensorliste. Dateidaten
  werden dem Demo-/Dateieintrag zugeordnet, nicht einem anderen Sensor.
- Fallbacktests stören gezielt nur die API und prüfen auch den frischen
  Start ohne Sensorliste, statt vollständigen Offlinebetrieb vorauszusetzen.
