# Technik

Reines HTML, CSS und JavaScript, **ohne Frameworks, Abhängigkeiten oder Build-Schritt**.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Aufbau von Start- und Spielbildschirm, Dialog, Toast; setzt das Farbschema vor dem ersten Zeichnen |
| `style.css` | Design-Tokens (hell/dunkel), Layout, Animationen |
| `app.js` | Generator, Solver, Spiellogik, Rendering, Speichern, Statistik, Eingaben |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `manifest.json` | App-Name, Farben und Icons für die Installation |
| `icons/` | App-Icons 192×192 und 512×512 |
| `.claude/launch.json` | Startkonfiguration für den lokalen Testserver |

## Datenmodell

Das Feld wird als **flaches Array mit 81 Einträgen** gespeichert (Index = Zeile × 9 + Spalte). Zeile, Spalte, Block und die 20 „Nachbarn“ jedes Feldes werden beim Start einmal vorberechnet (`ROW`, `COL`, `BOX`, `UNITS`, `PEERS`).

| Feld in `game` | Bedeutung |
|---|---|
| `puzzle` | Vorgaben (0 = leer) |
| `solution` | Vollständige Lösung |
| `board` | Aktueller Stand |
| `notes` | Notizen als **Bitmaske** pro Feld (Bit *d* = Ziffer *d*) |
| `hinted` | Per Hinweis gesetzte, gesperrte Felder |
| `history` | Undo-Stack (max. 300 Einträge) |
| `difficulty`, `mistakes`, `hintsLeft`, `elapsed`, `finished`, `won` | Spielstatus |

Reiner Anzeigezustand (Auswahl, Notizmodus, Pause, Timer) liegt getrennt in `ui`.

## Solver und Generator

**Solver (`search`)**: Backtracking mit Bitmasken für Zeilen, Spalten und Blöcke. Es wird immer zuerst das Feld mit den **wenigsten Kandidaten** gefüllt; das macht die Suche sehr schnell. Der Solver zählt Lösungen bis zu einem Limit und kann die Reihenfolge der Ziffern zufällig wählen.

**Generator (`generatePuzzle`)**:

1. Eine vollständige, zufällige Lösung erzeugen (Solver auf leerem Feld mit Zufall).
2. Felder **punktsymmetrisch paarweise** entfernen. Nach jedem Schritt wird geprüft, ob das Rätsel noch **genau eine Lösung** hat (`search(…, 2)` muss 1 liefern); sonst wird der Schritt zurückgenommen.
3. Ist die Zielanzahl an Vorgaben noch nicht erreicht, einzelne Felder auf dieselbe Weise entfernen.

Ein Rätsel entsteht in der Regel in **unter 10 ms**. Die Schwierigkeit wird über die Anzahl der Vorgaben gesteuert (40 / 32 / 27 / 23), nicht über die benötigten Lösungstechniken.

## Rückgängig

Jeder Zug wird über `commit()` ausgeführt. Dabei wird der alte Wert des Feldes und ein **Diff der Notizen** gespeichert, damit auch automatisch entfernte Notizen in Nachbarfeldern wiederhergestellt werden. Hinweise landen nicht auf dem Undo-Stack. Gezählte Fehler bleiben bestehen.

## Rendering

Das Spielfeld (9 Blöcke × 9 Zellen) und die Zahlentasten werden **einmal** aufgebaut. `renderBoard()` berechnet für jede Zelle einen Schlüssel aus Klassen, Wert und Notizen und fasst das DOM nur an, wenn sich dieser geändert hat. Animationen (Wackeln, Aufleuchten) laufen über die Web Animations API und respektieren `prefers-reduced-motion`.

## Speicherung (localStorage)

| Schlüssel | Inhalt |
|---|---|
| `sudoku_save_v2` | Laufendes bzw. letztes Spiel (inkl. Undo-Stack) |
| `sudoku_stats_v1` | Statistik pro Schwierigkeit |
| `sudoku_last_difficulty` | Zuletzt gewählte Schwierigkeit |
| `sudoku_theme` | `light` oder `dark`; fehlt er, gilt die Systemeinstellung |

Gespeichert wird nach jedem Zug, beim Pausieren, beim Verlassen und wenn die App in den Hintergrund geht. Ein Spielstand der ersten Version (`sudoku_save`, 2D-Arrays) wird beim Start automatisch übernommen und danach entfernt.

## Service Worker

- Cache-Name: `sudoku-pwa-v2`
- Beim Installieren werden alle App-Dateien vorgeladen; alte Caches werden beim Aktivieren gelöscht.
- Strategie **Stale-while-revalidate**: Anfragen werden sofort aus dem Cache beantwortet und im Hintergrund aus dem Netz aktualisiert. Dadurch startet die App schnell und offline, und neue Versionen kommen beim nächsten Öffnen an.
- Seitenaufrufe werden immer mit der gecachten `index.html` beantwortet.
- Nur Anfragen an die eigene Domain werden behandelt.
