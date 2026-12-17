# Rechnungskontrolle – GitHub Pages

Statische Webanwendung auf Basis der Excel-Datei `Rechnungskontrolle(1).xlsx`.

## Veröffentlichung

1. Neues GitHub-Repository erstellen.
2. `index.html`, `style.css`, `app.js` und `daten.json` in das Hauptverzeichnis hochladen.
3. Unter **Settings → Pages → Build and deployment** die Option **Deploy from a branch** wählen.
4. Branch `main`, Verzeichnis `/ (root)` wählen und speichern.
5. GitHub stellt die öffentliche Pages-URL bereit.

## Funktionen

- Dashboard und Dashboard Positionen mit dynamischen Budget-/Rechnungsberechnungen
- Budgetpositionen erfassen, bearbeiten, löschen
- Rechnungen erfassen, bearbeiten, löschen; Status `Storniert` wird in den Auswertungen ausgeschlossen
- Monatsübersicht nach Eingangsdatum
- Stammdaten-Zuordnungen bearbeiten
- Auswertungsjahr auswählen, Tabellen durchsuchen
- Daten im Browser speichern (localStorage), als JSON exportieren und wieder importieren

## Wichtige Hinweise

- GitHub Pages bietet **keine serverseitige Datenbank und keine Benutzeranmeldung**. Änderungen bleiben pro Browser/Gerät lokal und werden nicht für andere Nutzer sichtbar. JSON-Export regelmässig als Backup verwenden.
- `daten.json` wird öffentlich zugänglich, wenn das Repository via GitHub Pages publiziert wird. Keine vertraulichen Rechnungsdaten oder personenbezogenen Informationen ohne Freigabe veröffentlichen.
- Die Vorlage enthält 94 Budgetzeilen, aber keine ausgefüllten Rechnungsdatensätze. Formeln und Hilfsspalten wurden durch Browser-Berechnungen ersetzt.
- Die Anwendung ist eine funktionale Nachbildung zentraler Excel-Abläufe, keine bitgenaue Excel-Engine. Beispielsweise werden Excel-Datenvalidierungen nicht vollständig repliziert.
