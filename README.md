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
