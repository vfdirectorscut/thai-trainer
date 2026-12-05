# Thai-Trainer

Ein kleiner, spielerischer Vokabeltrainer für Thai: Lernrunden mit wachsenden Abständen (Spaced Repetition), Challenge, Lexikon, Vorlesen, Abzeichen und ein Elefant als Maskottchen.

**Es sind keine Vokabeln enthalten.** Die App startet leer. Vokabeln kommen per Link oder als Datei hinein:

- **Link:** Unter „Vokabeln verwalten → Mit anderen teilen“ entsteht ein Link zu dieser App, in dem die Vokabeln komprimiert hinter dem `#` stecken. Dieser Teil einer Adresse wird nie an einen Server geschickt, die Vokabeln liegen also nicht auf GitHub. Wer den Link öffnet, bekommt die Vokabeln direkt in die App. Wahlweise enthält der Link auch den eigenen Lernstand, etwa zum Umziehen auf ein anderes Gerät. Auf dem iPhone haben Apps vom Home-Bildschirm einen eigenen Speicher; darum führt die App dort durch drei Schritte: Link kopieren, zum Home-Bildschirm hinzufügen, in der App „Vokabeln einfügen“ tippen.
- **Datei:** Menü → Vokabeln verwalten → Datei importieren, zum Beispiel exportiert aus dem Thai-Scanner.

## Daten

- Alles bleibt im Browser des jeweiligen Geräts (localStorage). Es gibt keinen Server und keine Konten.
- Über „Exportieren“ entsteht eine JSON-Datei, wahlweise nur mit Vokabeln oder mit Lernstand.
- Beim Import werden neue Wörter ergänzt und Korrekturen übernommen. Der eigene Lernstand bleibt erhalten, außer man wählt „Lernstand aus der Datei übernehmen“.
- Auf dem iPhone die Seite über Teilen → „Zum Home-Bildschirm“ hinzufügen. Dann läuft sie im Vollbild, und Safari löscht die Daten nicht nach längerer Pause.

## Veröffentlichen mit GitHub Pages

1. Alle Dateien dieses Ordners in ein neues Repository hochladen.
2. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
3. Nach ein bis zwei Minuten ist die App unter `https://<name>.github.io/<repository>/` erreichbar.

## Dateien

- `index.html`: die komplette App
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: App-Symbol und Vollbild auf dem Home-Bildschirm
