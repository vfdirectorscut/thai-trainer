# Thai-Trainer

Ein kleiner, spielerischer Vokabeltrainer für Thai: Lernrunden mit wachsenden Abständen (Spaced Repetition), Challenge, Lexikon, Vorlesen, Abzeichen und ein Elefant als Maskottchen.

**Es sind keine Vokabeln enthalten.** Die App startet leer. Vokabeln kommen als Datei hinein (Menü → Vokabeln verwalten → Datei importieren), zum Beispiel exportiert aus dem Thai-Scanner oder von jemandem, der dasselbe Lehrbuch nutzt.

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
