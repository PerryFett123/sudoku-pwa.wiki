# Spielanleitung

## Regeln

Das 9×9-Feld besteht aus neun 3×3-Blöcken. Ziel ist, alle leeren Felder so mit den Ziffern **1–9** zu füllen, dass jede Ziffer in jeder **Zeile**, jeder **Spalte** und jedem **3×3-Block** genau einmal vorkommt. Jedes Rätsel hat genau eine Lösung; man kommt also immer durch Logik ans Ziel, ohne raten zu müssen.

## Schwierigkeitsgrade

| Stufe | Vorgegebene Zahlen | Hinweise |
|---|---|---|
| Leicht | 40 | 5 |
| Mittel | 32 | 3 |
| Schwer | 27 | 2 |
| Experte | ca. 23–26 | 1 |

Bei „Experte“ lassen sich manchmal nicht ganz so viele Zahlen entfernen, ohne dass das Rätsel mehrdeutig würde; dann bleiben ein paar mehr stehen.

## Startbildschirm

- **Weiterspielen:** erscheint, wenn ein laufendes Spiel gespeichert ist; zeigt Schwierigkeit, Zeit und Fortschritt.
- **Schwierigkeit** wählen, dann **Neues Spiel**. Läuft noch ein Spiel, wird vorher nachgefragt, ob es verworfen werden soll.
- **Statistik** für die gewählte Schwierigkeit.
- Oben rechts: Umschalter für **hellen / dunklen Modus**.

## Spielbildschirm

| Element | Funktion |
|---|---|
| **‹** oben links | Zurück zum Menü (Spiel wird gespeichert) |
| Schwierigkeit + **rote Punkte** | Verbleibende Leben (3 Fehler = Spiel vorbei) |
| **Zeit** oben rechts | Antippen pausiert das Spiel |
| **Zurück** | Letzten Zug rückgängig machen |
| **Löschen** | Zahl bzw. Notizen im gewählten Feld entfernen |
| **Notizen** (AN/AUS) | Notizmodus umschalten |
| **Hinweis** (mit Zähler) | Deckt ein richtiges Feld auf |
| **Zahlentasten 1–9** | Zahl setzen; die kleine Zahl darunter zeigt, wie oft sie noch fehlt |

### Zahlen setzen

Feld antippen, dann Zahl antippen. Ist die Zahl **falsch**, wird sie rot markiert, das Feld wackelt kurz und ein Leben geht verloren. Eine falsche Zahl kann gelöscht oder überschrieben werden; der Fehler bleibt aber gezählt, auch nach „Rückgängig“.

Ist eine Ziffer neunmal richtig gesetzt, wird ihre Taste ausgegraut. Ist eine Zeile, Spalte oder ein Block vollständig gelöst, leuchtet er kurz auf.

### Notizen

Im **Notizmodus** setzt eine Zahlentaste eine kleine Notiz (Kandidat) ins Feld bzw. entfernt sie wieder. Wird später eine richtige Zahl gesetzt, verschwinden die passenden Notizen in derselben Zeile, Spalte und demselben Block automatisch.

### Hervorhebungen

- Zeile, Spalte und Block des gewählten Feldes sind leicht eingefärbt.
- Alle Felder mit **derselben Zahl** werden kräftiger markiert.
- Notizen mit dieser Zahl werden ebenfalls hervorgehoben.
- Vorgegebene Zahlen sind dunkel/fett, eigene Zahlen blau, per Hinweis aufgedeckte grün.

### Hinweise

Ist ein offenes Feld ausgewählt, wird dieses aufgedeckt. Sonst wählt die App das Feld mit den **wenigsten Möglichkeiten**, also das, bei dem ein Hinweis am meisten hilft. Aufgedeckte Felder sind gesperrt und können nicht rückgängig gemacht werden.

### Pause

Antippen der Zeit oder Wechsel in eine andere App pausiert das Spiel automatisch. Während der Pause sind die Zahlen ausgeblendet und die Zeit steht.

## Tastatur (Computer)

| Taste | Aktion |
|---|---|
| `1`–`9` (auch Ziffernblock) | Zahl setzen |
| `Shift` + Zahl | Notiz setzen/entfernen |
| Pfeiltasten oder `W` `A` `S` `D` | Feld wechseln (am Rand geht es auf der anderen Seite weiter) |
| `Backspace`, `Entf`, `0` | Feld löschen |
| `N` | Notizmodus an/aus |
| `H` | Hinweis |
| `U` oder `Strg`/`Cmd` + `Z` | Rückgängig |
| `Leertaste` oder `P` | Pause / Weiter |
| `Esc` | Auswahl aufheben bzw. Pause-Dialog schließen |

## Statistik

Pro Schwierigkeit werden gezählt:

- **Gespielt:** jedes gestartete Spiel
- **Gewonnen:** Anteil gelöster Spiele
- **Serie:** gewonnene Spiele in Folge (eine Niederlage setzt sie auf 0)
- **Bestzeit** und **Ø Zeit** der gewonnenen Spiele

Statistik und Spielstand werden nur lokal auf dem Gerät gespeichert.
