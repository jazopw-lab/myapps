# myapps

## recomp-log

Trainings-Log für den 3-Tage-Ganzkörperplan (A/B/C) mit Recomp-Ziel. Eine einzelne HTML-Datei ohne Build-Schritt: [`recomp-log/index.html`](recomp-log/index.html).

**Funktionen**
- Training: Sätze mit kg/Wdh, Vorbelegung aus dem letzten Training, Hinweis auf Gewichtssteigerung, Pausen-Timer zwischen den Sätzen
- Mobility & Aufwärmen pro Trainingstag zum Abhaken
- Verlauf mit geschätztem 1RM (Epley) pro Übung, Trainings nachträglich korrigierbar
- Plan-Editor: Übungen, Sätze, Wdh, Start-kg, Pausen, Mobility
- Backup/Export als JSON, Export als CSV, Import aus JSON

**Speicherung**
- Als Claude-Artifact: synchronisiert über den privaten Speicher der App.
- Lokal oder auf GitHub Pages geöffnet: speichert nur im Browser (`localStorage`). Regelmäßig über „⤓ Backup“ sichern; das Backup wird dann in die Zwischenablage kopiert.

## ladebuch-pwa

Wiederlade-Journal (Ladebuch), Schießbuch, Geschoss-Stammliste und Waffenverwaltung als installierbare, offlinefähige PWA ohne Build-Schritt: [`ladebuch-pwa/index.html`](ladebuch-pwa/index.html).

**Funktionen**
- Ladungen je Kaliber, sortiert nach Pulvergewicht, gruppiert und filterbar nach Geschoss
- Geschoss-Stammliste mit Anlagelänge und Setztiefe (CBTO) je Waffe
- Produzierte Patronen, „Jagdlich geeignet“, Standard-Ladung je Geschoss, Warnung bei fehlendem Box-Aufkleber
- Schießbuch mit Gruppierung (ctc/MOA), Einzelschüssen, V0-Statistik und Streubild
- PDF-Protokolle und A4-Aufkleber-Bogen (8 Etiketten, 90 × 50 mm), Export/Import als JSON

**Speicherung**
- Die Daten liegen nur im Browser des Geräts (`localStorage`), nicht im Repository. Regelmäßig über „Sicherung · Export & Import“ sichern.
- Nach Änderungen an den Dateien die Cache-Version in `sw.js` erhöhen, sonst bleibt die alte Version im Service-Worker-Cache.
