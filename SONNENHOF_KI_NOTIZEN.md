# SONNENHOF – KI-Notizen (Stand v26)

Kurzreferenz für KIs, die am Spiel arbeiten. Erst diese Datei lesen, dann nur den betroffenen Code.
Datei: `Sonnenhof-v26_2026-12-15_21-27.html` · 3.843 Zeilen · 2 Skripte (Hauptspiel + Service-Worker am Ende).
Zeilennummern gelten für v26 und verschieben sich bei jeder Änderung. Im Zweifel nach dem Namen suchen.

## 1. Grundaufbau
- Eine HTML-Datei: CSS oben, danach ein großes `<script>` mit `{ 'use strict'; … }`, Zeichnung im Canvas 2D.
- Gesamter Spielstand im Objekt `S` (Zeile 636). Laufzeitdaten liegen außerhalb von `S`. Von `PL` und `VEH` übernimmt `writeRT()` vor dem Speichern nur die Positionen (`S.pl`, `S.vp`). `ARC` und `LD` werden nicht gespeichert; nur Alles Hühnchen hält seine Runde in `S.casino.ah`.
- Takt: `frame()` (3798) ruft `simTick()` (2105, Spielzeit), dann Fahrzeuge, Spieler, Kundschaft, Tiere und Bruno. Ist die Spielhalle offen, läuft `arcTick()`, sonst `render()` (2281). Die Hofzeit läuft auch in Läden und in der Spielhalle weiter.
- Start: `start()` (3812), danach `window.SONNENHOF` mit den Testzugängen.
- Stil: Abschnitte `/* ================= NAME ================= */`, kurze deutsche Kommentare, Änderungen mit `// vNN:` markiert.

## 2. Abschnitte (Zeile → Inhalt)
| Zeile | Abschnitt | Wichtig darin |
|---|---|---|
| 405 | CONSTANTS & HELPERS | `T`, `OY`, `rnd`, `clamp`, `fmt` |
| 429 | GAME DATA | `CROPS` 435, `ITEMS` 445, `SEASON_P` 465, `ANIMALS` 468, `PENS` 474, `MACH` 481, `PROCS` 508, `PARCELS` 521, `STORE_CAP` 531, `LITERPREIS`/`SPRITPREIS`/`KANISTER` 538–544, `NAV` 570, `LAEDEN` 594, `DEKO` 618 |
| 635 | STATE | Energie 645–652, Level 655–661, `price` 665, `newGame` 668, `upgradeSave` 697, `saveOK` 706, `migrate` 707, `save` 735, `WOLKE` 744–805 |
| 806–1358 | Canvas, Icons, Sprites, Hintergrund, Shop-Viertel (1190), Gebäude (1279) | nur Zeichnung |
| 1359 | VEHICLES | `vehOK`, `pickVeh`, `queueWork`, `updVeh`, `processTarget` |
| 1543 | TANK | `tankPreis`, `tankAb`, `tankVoll`, `kanisterKauf` |
| 1569 | FIELD WORK | `canDo`, `pay`, `earn`, `doTask`, `applyAt` |
| 1623 / 1662 | Laufen, Spieler / Joystick (Handy) | `PL`, `JOY` |
| 1732 | MODELADEN | `modeBody`, `HUETE`, `MODE_FARBEN` |
| 2020 / 2033 | Tiere zur Laufzeit / Hund Bruno | `updAnimals`, `brunoSim`, `updBruno` |
| 2102 | SIMULATION | `simTick`, `morning`, `newDay`, `genContract`, `checkGoals` |
| 2156 | ACTIONS | Kaufen/Verkaufen: `buyMach`, `verkaufe`, `buyAnimal`, `sellN`, `sellAll`, `deliver`, `feed`, `collect`, `sleep` |
| 2234 | RENDER | `render` |
| 2374 | CAMERA & INPUT | `clickWorld`, `hitTest`, Tasten ab 2454 |
| 2471–2730 | AUDIO, Motor, Musik | `sfx`, `auInit` |
| 2731 | UI | `updHUD`, `toast`, `banner`, `hint`, `openPanel` |
| 2795 | KALENDER, PREISSTATISTIK, ANBAUKOSTEN | `echt`, `erloes`, `kostInfo`, `PANELS` 2864, `onPanelClick` 2980 |
| 3022 | HOFLADEN | `KUNDEN`, `hofladenTick`, `hlVerkauf`, `hlFachKauf` |
| 3080 | DEKO | `buyDeko`, `placeAt` |
| 3110 | SPIELHALLE | siehe Punkt 4 |
| 3749 | SPIELSTAND ALS DATEI | `saveName`, `exportFile`, `loadFromText`, `loadState` |
| 3796 | LOOP & BOOT | `frame`, `start`, `window.SONNENHOF` |

## 3. Systeme
- **Speichern:** `save()` schreibt `S` als JSON nach `localStorage` (`SAVE_KEY` = `sonnenhof-save-v1`) und meldet es an `wolkeMerk`. `saveSoon()` speichert verzögert. Beim Ausblenden und Schließen der Seite wird sofort gespeichert.
- **Laden:** `saveOK` nimmt `v` 1, 2 und 3 an → `upgradeSave` hebt auf `v:3` → `migrate` füllt fehlende Felder → `loadState`. Als Datei: `exportFile`/`saveName` speichern, `loadFromText` lädt.
- **Konto-Speicher `WOLKE`:** wirkt nur als Claude-Artifact mit Datenbank. Nur nach Rückfrage ändern oder entfernen.
- **Fahrzeuge:** Daten in `MACH`, Laufzeit in `VEH`. `pickVeh`/`vehOK` wählen und prüfen, `queueWork` plant Arbeit, `updVeh` fährt. Helfer Paul und Mia übernehmen offene Arbeit. Tank und Kanister liegen im Abschnitt TANK. `SPRITPREIS` ist der Preis, `LITERPREIS` nur die Rechengröße für Tankgrößen.
- **Tiere:** `ANIMALS` und `PENS` (Daten), `S.pens` (Stand), `feed`/`collect` (Aktionen), `updAnimals` (Bewegung). Trüffel kommen über Bruno.
- **Felder:** `S.tiles`. `canDo` prüft, `doTask` führt aus, `applyAt` wendet auf ein Feld an. Wachstum läuft in `simTick`.
- **Markt:** `price(id)` = Grundpreis × Jahreszeit × Schwankung × Sättigung. `newDay` würfelt die Schwankung neu. Verkauf über `sellN`/`sellAll`, `echt` rechnet den echten Erlös. Aufträge kommen aus `genContract`.
- **Panels:** `openPanel(name)` → `PANELS[name]()` liefert Titel und HTML → Klicks laufen über `onPanelClick` (`data-a`).
- **Spielhalle:** siehe Punkt 4.

## 4. Spielhalle
- `ARC` (3120): offen, aktuelles Spiel, Chip, Zeit `ARC.t`. `CHIPS` = 100, 500, 1.000, 2.000 und 5.000.
- Jede Runde läuft über `arcPay()`: Geld, 1 Energie (`EN_ARC`), Statistik `S.casino`, abgelehnt bei `muede()`. Gewinne über `arcWin()` und `gewinn()` (Animation).
- `arcFinish()` beim Verlassen: laufende Runden werden beendet. Leiter ab Stufe 1 nimmt an, auf Stufe 0 gibt es den Einsatz zurück. Alles Hühnchen sammelt ein.
- Spiele: Roulette (`RO`, 3217), Hebel (`SL`, 3283), **Risikoleiter (`LD`, 3340)**, Glücksrad (`RAD`, 3377), Hofbuch (`HB`, 3403), Berta (`BT`, 3521), Alles Hühnchen (`AH`, 3581). Seiten in `ARCB` (3696), Klicks über `data-act` (Handler ab 3735).
- `zuf()` (3339): echter Zufall über `crypto.getRandomValues`. Muss bleiben.
- **Risikoleiter seit v26:**
  - `LD_DW` hat je Stufe ein Objekt `{an:[min,max], aus:[ab,bis,Zugabe,höchstens]}`.
  - `ldDwell(up)` würfelt jede Leuchtzeit und jede Pause einzeln mit `zuf()`. Die Pause ist eine gleichmäßige Grundzeit plus eine zufällige Zugabe, nach oben begrenzt.
  - Ziel: Kein fester Takt soll mehr funktionieren. Wer auf das Licht reagiert, hat bessere Chancen.
  - Auszahlung unverändert: `LD_M` = 1, 2, 4, 8, 16, 32 und `ldGeld`.
  - Zum Nachjustieren nur die Zahlen in `LD_DW` ändern.

## 5. Abhängigkeiten (was hängt woran)
- Neues Feld in `S` → Standardwert in `newGame` **und** in `migrate`, sonst gehen alte Stände kaputt.
- Geld immer über `pay`/`earn` bewegen. Sie führen `S.dayLog`, und davon leben Tagesmeldung und Statistik.
- Spielhallen-Einsatz nur über `arcPay`, Gewinn nur über `arcWin`. `arcPay` zieht Energie ab und zählt den Einsatz in `S.casino`, `arcWin` zählt die Auszahlung.
- Neues Spielhallen-Spiel braucht: Eintrag in `AGAMES`, Seite in `ARCB`, Zeichnung im Zeichen-Zweig von `arcTick`, Sperren in `arcUI`/`arcBusy`, Aufräumen in `arcFinish`, `data-act`-Fälle und eine Kachel in der Halle.
- Preise und Erlöse: `price` → `echt`/`erloes` → Markt-Panel, Kalender und Anbaukosten. Wer `price` ändert, ändert alles davon.
- `SONNENHOF.v23.LD_DW` zeigt seit v26 das neue Objektformat (nur für Tests).

## 6. Wo man was ändert
| Wunsch | Stelle |
|---|---|
| Preise, Erträge, Wachstum | `CROPS`, `ITEMS`, `SEASON_P` |
| Maschinen, Preise, Tank | `MACH`, TANK-Abschnitt, `SPRITPREIS`, `KANISTER` |
| Shops und ihre Inhalte | `LAEDEN`, `PANELS.laden` |
| Neues Panel | `PANELS` + `onPanelClick` (+ `NAV`, falls in der Leiste) |
| Energie, Level | 645–661 |
| Tagesablauf, Wetter, Aufträge | `newDay`, `morning`, `rollWx`, `genContract` |
| Spielhallen-Chancen | jeweiliger Spielabschnitt (Leiter: `LD_DW`) |
| Texte im Willkommensfenster | `showWelcome` |

## 7. Nicht anfassen (nur nach ausdrücklicher Anweisung)
- Händler-Besuche und Jahreszeiten-Hinweise im Markt. Die Jahreszeiten-Meldung ist das `banner` in `newDay`, dazu der Hinweistext im Markt-Panel. Einen eigenen Ablauf „Händler-Besuch“ gibt es in v26 nicht; die Hofladen-Kundschaft (`KUNDEN`) ist etwas anderes.
- `WOLKE` (Konto-Speicher) nur nach Rückfrage.
- `zuf()` muss bleiben.
- Das Sichern als Text (Text kopieren) wurde absichtlich entfernt und kommt nicht zurück.
- Speicherformat `v:3`, `SAVE_KEY` und die Feldnamen in `S` nicht umbenennen.
- Code nicht umformatieren, kürzen, zusammenlegen oder umbenennen, nur damit er kürzer aussieht.
- Bekannt, aber absichtlich nicht geändert: Der Kopfkommentar der Spielhalle (3111) spricht noch von sechs Spielen.

## 8. Testzugänge (`window.SONNENHOF`)
- `state`, `cam`, `veh`, `pl`, `bruno`
- `sim(stunden)`, `arc(spiel)`, `panel(name)`, `lab`
- `v23` (u. a. `MACH`, `KANISTER`, `HB`, `LD_DW`, `CHIPS`, `tankPreis`) und `v25` (Alles Hühnchen)
- Im Browser mit Playwright: Seite laden, `#modal` schließen, `state.tut=true` setzen, dann testen.

## 9. Checkliste für jede Änderung
1. Diese Notizen lesen, dann nur den betroffenen Code und seine Abhängigkeiten (Punkt 5).
2. Original unverändert sichern, auf einer Kopie arbeiten.
3. Minimal ändern, mit `// vNN:` markieren, Stil beibehalten, nichts nebenbei entfernen.
4. Neue Felder in `S` → `newGame` und `migrate`.
5. Beide Skripte mit `node --check` prüfen. Die Datei endet mit `</html>`.
6. `diff` gegen das Original: Es dürfen nur die gewollten Stellen anders sein.
7. Im Browser testen: Desktop und Handy-Ansicht, keine Seitenfehler, alter Spielstand lädt.
8. Neue Datei `Sonnenhof-vNN_JJJJ-MM-TT_HH-MM.html`, diese Notizen nachziehen.
9. Nur behaupten, was wirklich getestet wurde.
