# Entwicklung und Deployment

## Lokal testen

Ein Service Worker funktioniert nur über `http://localhost` oder HTTPS, nicht beim direkten Öffnen der Datei. Deshalb einen kleinen Webserver im Projektordner starten:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Dann http://localhost:8765 öffnen. Dieselbe Konfiguration steht in `.claude/launch.json` (Name `sudoku`).

**Tipp:** Wegen des Caches erscheint eine Änderung oft erst nach dem **zweiten Neuladen**. In den Entwicklertools (Application → Service Workers) hilft „Update on reload“.

## Veröffentlichung (GitHub Pages)

Die App wird über **GitHub Pages** aus dem Branch `main` (Ordner `/`) ausgeliefert:

**https://perryfett123.github.io/sudoku-pwa/**

Jeder Push auf `main` löst automatisch eine neue Veröffentlichung aus (dauert ca. 1–2 Minuten). Installierte Apps erhalten die neue Version danach beim übernächsten Öffnen.

> **Achtung:** Was auf `main` landet, ist sofort live auf allen installierten Geräten. Änderungen deshalb vorher lokal testen oder auf einem eigenen Branch entwickeln und erst danach mergen.

### Ablauf für eine Änderung

```powershell
git switch -c mein-feature
# … Änderungen machen und lokal testen …
git commit -am "Beschreibung der Änderung"
git switch main
git merge mein-feature
git push origin main
```

Status der Veröffentlichung prüfen:

```powershell
gh api repos/PerryFett123/sudoku-pwa/pages/builds/latest --jq '.status'
```

## Checkliste vor einem Release

- [ ] Neues Spiel in allen Schwierigkeiten starten
- [ ] Zahlen, Notizen, Rückgängig, Löschen, Hinweis ausprobieren
- [ ] Sieg und Niederlage (3 Fehler) prüfen
- [ ] Weiterspielen nach Neuladen prüfen
- [ ] Hell- und Dunkelmodus, Handy- und Desktop-Breite ansehen
- [ ] Keine Fehler in der Browser-Konsole
- [ ] **`CACHE_NAME` in `sw.js` hochzählen** (z. B. `sudoku-pwa-v3`), wenn sich App-Dateien geändert haben, damit alte Caches sicher entfernt werden
- [ ] Neue Dateien in die `ASSETS`-Liste in `sw.js` aufnehmen

## Änderungen am Speicherformat

Ändert sich der Aufbau des gespeicherten Spielstands, die Versionsnummer erhöhen (Feld `v` und Schlüssel `sudoku_save_v2` → `v3`) und in `app.js` eine Übernahme alter Spielstände ergänzen (Vorbild: `migrateLegacySave()`), damit laufende Spiele nicht verloren gehen.

## Anmeldung bei GitHub

Git meldet sich bei GitHub über die GitHub CLI an (`gh auth login`, danach `gh auth setup-git`). In der Remote-Adresse sollte **kein Token** stehen:

```powershell
git remote set-url origin https://github.com/PerryFett123/sudoku-pwa.git
```
