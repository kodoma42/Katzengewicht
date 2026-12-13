# Katzengewicht

Kleine Web-App, um das Gewicht deiner Katzen einzutragen und den Trend zu sehen. Mehrere Katzen, Trendlinie, Wohlfühlbereich, Notizen, Erinnerung zum Wiegen, Ausreißer-Warnung, Wiegehilfe für Personenwaagen sowie CSV-Import und -Export.

Die App ist rein statisch: kein Server, keine Datenbank, keine externen Dienste. Läuft offline und lässt sich wie eine App auf den Home-Bildschirm legen.

## Auf GitHub Pages veröffentlichen

1. Auf GitHub ein neues Repository anlegen, z. B. `katzengewicht`.
2. Alle Dateien aus diesem Ordner hochladen – im Browser per *Add file → Upload files* oder per Git:
   ```bash
   git init
   git add .
   git commit -m "Katzengewicht"
   git branch -M main
   git remote add origin https://github.com/DEIN-NAME/katzengewicht.git
   git push -u origin main
   ```
3. Im Repository: *Settings → Pages → Build and deployment*
   *Source:* **Deploy from a branch**, *Branch:* **main**, Ordner **/ (root)** → *Save*.
4. Nach ein bis zwei Minuten läuft die App unter
   `https://DEIN-NAME.github.io/katzengewicht/`

GitHub Pages ist für **öffentliche** Repositories kostenlos; für private Repositories braucht es ein bezahltes GitHub-Konto. Öffentlich ist dabei nur der Code – deine Gewichtsdaten liegen nie im Repository.

## Auf dem Handy installieren

- **iPhone:** Seite in Safari öffnen → *Teilen* → *Zum Home-Bildschirm*.
- **Android:** Seite im Browser öffnen → Menü → *App installieren* bzw. *Zum Startbildschirm hinzufügen*.

## Wo die Daten liegen – bitte lesen

- Die Daten werden im **Browser des jeweiligen Geräts** gespeichert (localStorage). Handy und PC haben **getrennte** Daten, es gibt keine Synchronisation.
- Browserdaten löschen, privater Modus oder ein neues Handy = Daten weg. Deshalb regelmäßig **„CSV herunterladen“** (unter *Katze verwalten*). Die App zeigt an, wann du zuletzt gesichert hast.
- **Safari auf dem iPhone** kann Daten von Websites löschen, die 7 Tage nicht benutzt wurden. Auf den Home-Bildschirm gelegte Web-Apps sind davon nicht betroffen – also am iPhone unbedingt installieren.
- Daten von einem Gerät aufs andere bringen: auf Gerät A *CSV herunterladen* bzw. *CSV kopieren*, auf Gerät B *CSV importieren*.

## Umzug von der claude.ai-Version

In der alten Version *Katze verwalten → Alle Daten als CSV kopieren*, in dieser Version *CSV importieren*, einfügen, *Prüfen*, *Importieren*. Danach die Beispieldaten (Mia und Leo) löschen, falls noch vorhanden.

## Updates

Nach einer Änderung an `index.html` in `sw.js` die Zeile `const CACHE = 'katzengewicht-v1'` hochzählen (`v2`, `v3`, …). Sonst zeigen installierte Apps eventuell noch eine Weile die alte Version.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App |
| `sw.js` | Offline-Cache |
| `manifest.webmanifest` | Name und Icon für „Zum Home-Bildschirm“ |
| `icons/` | App-Icons |
| `fonts/` | Schrift Nunito, lokal eingebunden (kein Google-Fonts-Abruf, SIL Open Font License, siehe `fonts/OFL.txt`) |
| `.nojekyll` | Sagt GitHub Pages, die Dateien unverändert auszuliefern |
