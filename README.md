# Breakout

Ein Breakout-Arcadespiel als Progressive Web App: installierbar auf Handy und Desktop, offline spielbar, ohne Build-Schritt und ohne Abhängigkeiten.

**Spielen:** https://krix.github.io/breakout/ (sobald GitHub Pages aktiviert ist, siehe unten)

![Icon](icons/icon-192.png)

## Features

- Ballphysik: Abprallwinkel je nach Trefferpunkt, Effet durch Schlägerbewegung, steigendes Tempo, kollisionssicher auch bei hoher Geschwindigkeit
- 10 Power-ups: Multiball, Breit, Laser, Feuerball, Zeitlupe, Kleber, Barriere, Extraleben – und die Fallen Mini und Turbo
- Steintypen: normal, verstärkt (2–3 Treffer), Metall (unzerstörbar), Sprengsteine mit Kettenreaktion
- Effekte: Partikel, Screen-Shake, Leuchtspuren, Zeitlupe beim letzten Stein, Combo-Multiplikator bis 8×
- Sound per Web Audio (synthetisiert, keine Audiodateien)
- 6 Level, danach schwierigere Durchläufe; Highscore wird lokal gespeichert

## Steuerung

| Gerät | Bewegen | Abschießen |
|---|---|---|
| Touch | irgendwo ziehen | kurz tippen |
| Maus | Maus bewegen | Klick |
| Tastatur | ← → oder A D | Leertaste |

`P` pausiert, `M` schaltet den Ton um.

## Installieren

- **Android / Chrome / Edge:** Seite öffnen, dann „Installieren“ oben im Spiel oder im Browsermenü „App installieren“.
- **iPhone / iPad (Safari):** Teilen → „Zum Home-Bildschirm“.

## GitHub Pages aktivieren

1. Im Repository **Settings → Pages** öffnen.
2. Unter *Build and deployment* als Source **Deploy from a branch** wählen.
3. Branch **main**, Ordner **/ (root)** → **Save**.

Nach ein bis zwei Minuten ist das Spiel unter `https://krix.github.io/breakout/` erreichbar.

## Dateien

```
index.html             Spiel (HTML, CSS und JavaScript in einer Datei)
manifest.webmanifest   App-Manifest
sw.js                  Service Worker für den Offline-Betrieb
icons/                 App-Icons
fonts/                 Schriften Bungee und Outfit (SIL Open Font License)
```

Nach Änderungen an Dateien in `sw.js` die Konstante `VERSION` erhöhen, damit installierte Apps das Update laden.

## Lokal starten

Service Worker brauchen einen Webserver (nicht `file://`):

```sh
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen.
