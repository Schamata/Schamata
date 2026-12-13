# Sonnenhof – Übergabe zum Weiterbauen

Stand: 13.12.2026, Version **v21**
Spieldatei: `Sonnenhof-v21_2026-12-13_18-08.html` (eine einzige HTML-Datei, etwa 391 KB, 3.575 Zeilen)

---

## Zum Einfügen in die andere KI (erste Nachricht)

> Ich baue ein eigenes Browser-Bauernhofspiel namens „Sonnenhof“. Es ist eine einzige HTML-Datei ohne Frameworks (Vanilla JavaScript, Canvas 2D). Im Anhang sind die Spieldatei und diese Übergabe. Bitte lies beides zuerst.
> Regeln: Frag mich immer, bevor du eigene neue Ideen einbaust. Nichts entfernen, nur ergänzen, außer ich sage ausdrücklich, dass etwas weg soll. Alle Texte im Spiel bleiben auf Deutsch. Gib mir am Ende immer die komplette, lauffähige HTML-Datei zurück und nenne sie `Sonnenhof-vNN_Datum_Uhrzeit.html` (nächste Nummer: **v22**). Bestehende Spielstände müssen weiter funktionieren.

---

## Was das Spiel ist

- Ein eigenes Bauernhofspiel (kein Nachbau eines anderen Spiels): Felder pflügen, säen, gießen, düngen, ernten, verkaufen.
- **Tiere:** Hühner, Schweine, Ziegen, Kühe, dazu Trüffelhund Bruno.
  - Seit v21 lassen sich alle Hühner für 150 M auf einmal umfärben (8 Farben, im Tierhandel).
- **Maschinen:**
  - Traktoren (Grashüpfer 20 bis Titan 320) mit Pflug, Sämaschine, Wasserfass, Düngerstreuer und Erntegerät.
  - Dazu Mähdrescher, Pick-up und Hofhelfer.
  - Seit v21:
    - Traktoren, Mähdrescher und Pick-up haben einen **Tank**.
    - Maschinen, Geräte und Hoftechnik lassen sich im Landmaschinen-Laden **verkaufen**.
    - Es gibt das **Goldene Auto**: 100 Mio. M, nur zum Angeben.
- **Verarbeitung:** Mühle, Ölmühle, Käserei.
- Außerdem Hofladen, Aufträge, Marktpreise, Kalender mit Preisstatistik, Deko und Wetter.
- **Seit v21:**
  - **Level** 1 bis 100, nur als Text oben in der Leiste und rein kosmetisch.
  - **Sportladen** mit Ausdauer-Stufen: Energie bis 220.
  - **Tankstelle**.
  - Viel mehr Kleidung im Modeladen.
- **Spielhalle mit Spielgeld:** Roulette, Hebelmaschine, Risikoleiter, Glücksrad, Omas Hofbuch und Mutige Berta.
- **Bedienung:** Läuft am Computer (Maus, WASD, Tasten) und am Handy (Tippen, Joystick).
- Schrift: Google Fonts (Fredoka, Nunito). Sonst ist nichts von außen eingebunden.

## Aufbau der Datei (Abschnitte im Code)

Die Abschnitte sind im Code mit `/* ================= NAME ================= */` markiert. Die Zeilennummern gelten für v21 und sind ungefähre Werte.

| Zeile | Abschnitt |
|---|---|
| 403 | CONSTANTS & HELPERS (`OY=19` in Zeile 405) |
| 427 | GAME DATA |
| 433–471 | CROPS (433), ITEMS (443), ANIMALS (~466) |
| 472–525 | PENS (472), MACH (479), PROCS, STATIC, PARCELS, STORE |
| 527–537 | Tank-Werte: `LITERPREIS`, `KANISTER` |
| 548 | Hühner färben: `huhnFaerben` |
| 581–603 | `LAEDEN`, Tankstellen-Maße (`TANK_KIOSK`, `TANK_SPUR`) |
| 604–630 | DEKO und Laternen |
| 631–650 | Sportladen (`AUSDAUER`, `emax`) und Level (`LV_MAX`, `lvNeed`, `XP`, `xpPlus`) |
| 622 | STATE |
| 654 | `newGame()` |
| 677–692 | `schiebeHof()`, `upgradeSave()`, `saveOK` |
| 693 | `migrate()` |
| 711 | `save()` |
| 712–780 | Spielstand im Claude-Konto (`WOLKE`, nur auf Claude, siehe unten) |
| 782–1043 | Canvas, Icons, Goldenes Auto (`drawGoldCar` ~909), Hühnerfarben (~925), Tier- und Pflanzen-Sprites |
| 1044 | BACKGROUND (`isFree` ~1048) |
| 1136 | SHOP-VIERTEL (`townBG` ~1138, `drawShop` ~1168, `drawTank` ~1182) |
| 1225 | BUILDINGS |
| 1305 | VEHICLES (`updVeh` ~1396) |
| 1450 | TANK |
| 1476 | FIELD WORK (`doTask` ~1488, `applyAt` ~1519) |
| 1530 | WALKING & PLAYER (`buildWalk`, `findPath`) |
| 1569 | JOYSTICK (Handy) |
| 1587–1638 | Figur: Beine, Arme, Schuhe (`schuhF`, `schuhS`), Hüte (`hatS`, `hatF`, `hutNeu`) |
| 1639 | MODELADEN (`STILE`, `HUETE`, `SCHUHE`, `ROLLEN`, `lookObj`, `modeBody`, `koerperF`, `koerperS`) |
| ~1880 | `tankPunkt`, `enterVeh`, `exitVeh`, `cmdInteract`, `goTown` |
| 1927–2062 | Tiere, Hund Bruno, Simulation (`genContract` ~2050) |
| 2063 | ACTIONS |
| 2065 | `RESET_PLATZ` |
| ~2072 | `buyMach` |
| 2078–2095 | Verkaufen (`vkPreis`, `verkaufe`), Ausdauer (`kaufAusdauer`) |
| 2128–2376 | Partikel, Zeichnen (Render), Kamera und Eingabe |
| 2377–2628 | Audio, Traktor-Motor, Musik (Regen ~2627) |
| 2629–2913 | UI-Panels, Kalender und Preisstatistik |
| — | Fahrfenster `updWork` ~2677 |
| — | Panels für Markt, Läden, Tankstelle, Sportladen, Halle |
| 2914–2986 | Hofladen, Deko |
| 2987–3482 | SPIELHALLE |
| — | `CHIPS` ~2996, `arcPay` ~3004, `openArc` ~3010, `arcTick` ~3024, `LD_DW` ~3217 |
| 3483 | SPIELSTAND ALS DATEI (`saveName`, `exportFile`, Datei laden) |
| 3530 | LOOP & BOOT (`start()`, `window.SONNENHOF`) |

## Wichtige Regeln im Code

### Spielstand

- **Ein Objekt hält den ganzen Spielstand:** `S`. Gespeichert wird er im `localStorage` unter `sonnenhof-save-v1`.
- **Neue Werte im Spielstand:** in `newGame()` eintragen. `migrate()` ergänzt dann fehlende Werte in alten Spielständen von selbst.
- **Format:** seit v21 `v:3`.
  - `upgradeSave()` wandelt `v:1` → `v:2` → `v:3` um.
  - `saveOK` nimmt 1, 2 und 3 an.
  - Beim Schritt 2 → 3 rutscht der Hof 7 Reihen nach unten (`schiebeHof`).
  - Deko aus dem alten Shop-Viertel wandert in den Rucksack, wenn ihr Platz jetzt Straße oder Laden ist.
- **Neue Werte seit v21:**
  - `tank` (Liter je Fahrzeug)
  - `kanister {t, m}`
  - `km`, `bh` (Kilometer, Betriebsstunden)
  - `xp`, `lvl`
  - `ausdauer` (0–7)
  - `huhnF` (Hühnerfarbe)
  - `look.sch` (Schuhe; Standard `stiefel`)
- **Alte Stände:** Alle vorhandenen Fahrzeuge starten mit vollem Tank (in `migrate()`).

### Koordinaten

- **`OY = 19`:** So viele Reihen liegt der Hof unter dem Shop-Viertel.
- **Hof:** Alle Hof-Koordinaten werden als „Hof-Zeile + OY“ geschrieben.
- **Shop-Viertel:** Seine Koordinaten sind absolut (Zeilen 0–18).
- **Wenn das Viertel wächst:** Zuerst `OY` ändern, dann eine neue Format-Stufe in `upgradeSave()` anlegen (wie 2 → 3).

### Speichern

- `save()` speichert sofort, `saveSoon()` speichert kurz danach.

### Spielstand als Datei

- „Als Datei sichern“ und „Datei laden“ liegen unter **Ziele**.
- Der Dateiname enthält seit v21 Datum und Uhrzeit, z. B. `Sonnenhof-Spielstand_2026-12-13_18-30.json` (`saveName()`).
- Auf iPhone und iPad wird als `application/octet-stream` heruntergeladen, damit Safari die Datei speichert statt sie anzuzeigen.
- Text-Speichern wurde absichtlich entfernt (gegen Schummeln) und soll nicht zurückkommen.

### Tank (seit v21)

- **Verbrauch:** Traktoren und Mähdrescher verbrauchen je bearbeitetem Feld `MACH.fuel / LITERPREIS` Liter (`LITERPREIS = 1,5`).
  - So kostet ein Feld so viel wie früher der Diesel.
  - Die Anbaukosten im Kalender rechnen den Sprit zum Literpreis mit.
- **Pick-up:** Er verbraucht je gefahrener Kachel (`PU_L_KACHEL`).
- **Tankgröße:** Ein voller Tank reicht für etwa 7 Durchgänge über alle Felder.
- **Tank leer:** Das Fahrzeug hält an, Paul oder Mia halten auch an. Es gibt eine Meldung, und neue Arbeit wird nicht angenommen.
- **Benzinkanister:** Man kauft ihn nur an der Tankstelle, er liegt im Lager (zählt nicht zum Lagerplatz).
  - Einfüllen geht nur bei einem leeren Fahrzeug (höchstens 2 %), und zwar überall.
  - Kleiner Kanister: 50 M (Traktoren, Pick-up). Großer Kanister: 80 M (Mähdrescher). So hat es der Besitzer gewollt.
- **Neue Fahrzeuge:** Sie kommen vollgetankt. Das Goldene Auto hat keinen Tank.

### Kilometer und Stunden

- Traktoren und Mähdrescher zählen Kilometer und Betriebsstunden, auch wenn ein Helfer fährt.
- Geräte zählen nur Stunden beim Arbeiten.
- Pick-up und Goldenes Auto zählen nichts.
- Sichtbar ist das nur im Verkaufen-Teil und in der Maschinenhalle.

### Verkaufen

- **Preis:** höchstens die Hälfte des aktuellen Kaufpreises.
  - Kilometer und Stunden drücken ihn leicht, nie unter 30 %.
  - Pick-up, Goldenes Auto und Hoftechnik bringen immer die Hälfte.
- **Ablauf:** Immer kommt die Rückfrage „Wirklich für X M verkaufen?“.
- Ein Fahrzeug, in dem man sitzt, lässt sich nicht verkaufen.

### Preise (seit v21 etwa ×4)

- Teurer: Maschinen, Geräte, Hoftechnik, Felder, Ställe und ihr Ausbau, Gebäude, Scheune, Tiere und Deko.
- Gleich geblieben:
  - Saatgut, Dünger, Kraftfutter
  - Huhn 150, Feld 2 = 2.500
  - Start-Maschinen: Grashüpfer 900, Hofmaus 2.200, Pflug 500, Sämaschine 900, Wasserfass 700, Düngerstreuer 800
  - Verkaufspreise der Waren, Auftrags- und Ziel-Belohnungen

### Level

- **XP gibt es für:** Säen 1, Ernten 2, Verkaufen 1 je 50 M, Aufträge 30 plus 1 je 50 M, Kaufen 1 je 200 M (höchstens 2.000 je Kauf).
- **XP-Bedarf:** `lvNeed(l) = 20 + 7·l^1,5`. Bis Level 100 sind es etwa 278.000 XP.
- Beim Aufstieg kommt die kurze Meldung „Level X erreicht!“.

### Energie

- Maximum: `emax()` = 150 + 10 je Ausdauer-Stufe (höchstens 220).

### Aufträge

- Sie laufen 6 bis 12 Tage.
- Bei Tier- und verarbeiteten Waren rechnet die Menge mit der alten Laufzeit (`qd`), damit sie nicht steigt.

### Testen in der Browser-Konsole: `window.SONNENHOF`

- `state` zeigt den Spielstand.
- `sim(stunden)` lässt Zeit vergehen.
- `arc('leiter')` öffnet die Spielhalle bei einem bestimmten Spiel.
- `panel('laden','tank')` öffnet ein Panel direkt (neu in v21).
  - Andere Läden: `maschinen`, `geraete`, `tiere`, `technik`, `deko`, `mode`, `sport`.
  - Andere Panels: `market`, `store`, `halle`, `farm`.

### Zufall in der Spielhalle

- `zuf()` nutzt `crypto`. Mehrere Spiele brauchen die Funktion, sie muss also bleiben.

## Das Shop-Viertel (seit v21 zwei Ladenreihen)

Das Viertel liegt über dem Hof in den Zeilen 0 bis 18. Die Hauptstraße (x 14–15, gepflastert, zwei breit) führt vom Hof nach oben.

| Zeilen | Was |
|---|---|
| 2–4 | **Obere Ladenreihe** |
| 5 | Gehweg mit Laternen |
| 6–7 | Obere Einkaufsstraße (zwei Spuren breit) |
| 8 | Grünstreifen |
| 9–11 | **Untere Ladenreihe** und rechts daneben der Park (x 28–42) mit Brunnen, Bänken, Wegen |
| 12 | Gehweg mit Laternen |
| 13–14 | Untere Einkaufsstraße (zwei Spuren breit) |
| 15–17 | Ausstellung des Landmaschinen-Händlers (x 2–12) mit Traktoren, Mähdrescher und Goldenem Auto |
| 18 | Wiese mit Bäumen, darunter beginnt der Hof (`OY`) |

**Obere Reihe** (links nach rechts):

| Laden | x | Breite |
|---|---|---|
| Tankstelle | 2 | 11 |
| Modeladen | 17 | 3 |
| Sportladen | 21 | 4 |
| Deko & Garten | 26 | 4 |
| Spielhalle | 32 | 7 |

- Die Tankstelle hat links den Kiosk (4 breit), daneben das Dach mit zwei Zapfsäulen-Inseln.

**Untere Reihe** (links nach rechts):

| Laden | x | Breite |
|---|---|---|
| Landmaschinen | 2 | 6 |
| Gerätehandel | 9 | 4 |
| Tierhandel | 17 | 4 |
| Hoftechnik | 22 | 5 |

**Tankstelle bedienen**

- Mit einem Fahrzeug fährt man unter das Dach (Spuren `TANK_SPUR`, freie Spur wird gewählt) und bleibt sitzen.
- Getankt wird im Panel: „Volltanken · X M“. Der Preis ergibt sich aus den fehlenden Litern × 1,5.
- Zu Fuß geht man zur Kasse im Kiosk.

**Laufen und Fahren**

- Alle Läden und Zapfsäulen sind zu Fuß und mit allen Fahrzeugen erreichbar, auch mit dem Mähdrescher Gigant.
- `findPath` bevorzugt die Straßen (Kosten ×0,55).
- Der Knopf „Shops“ führt zur Kreuzung (x 15, y 8,5).

**Plätze im Code**

- Alte Spielstände setzen Fahrzeuge aus dem alten Viertel auf `RESET_PLATZ` (untere Einkaufsstraße).
- Wer etwas im Viertel ändert, prüft `isFree`, `buildWalk`, die Straßenkosten in `findPath`, `townBG`, `LAMPS` und `RESET_PLATZ`.

## Spielhalle (Spielgeld, kein echtes Geld)

- **Grundregel:** Etwa 55 % der Runden gewinnen. Im Schnitt kommen 105 bis 115 von 100 Moneten zurück.
- **Ergebnis:** Es steht beim Start jeder Runde fest. Die Animation läuft nur darauf zu.
- **Ausnahme Risikoleiter:**
  - Sie geht nach Reaktion. Ein Licht springt zwischen der nächsten Stufe und dem Absturz hin und her, man drückt im richtigen Moment, und jede Stufe verdoppelt den Einsatz. **So soll sie bleiben.**
  - Seit v21 sind alle Zeiten in `LD_DW` 10 % kürzer.
- **Chips:** 100, 500, 1.000 und 2.000. Der 5.000er ist seit v21 weg; ein gespeicherter 5.000er fällt auf den nächstkleineren zurück (`chipOK()`).
- **Energie (seit v21):**
  - Jede Runde kostet 1 Energie (`EN_ARC`).
  - Mit 0 Energie kommt man nicht hinein: „Geh schlafen, du Süchtiger!“.
  - Fällt die Energie drinnen auf 0, darf die laufende Runde fertig laufen. Danach schließt die Halle von selbst mit derselben Meldung.
- **Gewinne:** Sie laufen über `arcWin(betrag, einsatz)`. Die Gewinnanimation und der Ton kommen aus `gewinn()`.

## Modeladen (seit v21 erweitert)

- Drei Gruppen, alle mit kostenloser Anprobe und Vorschau. Gekauftes bleibt in `S.schrank`.
- **Oberteile und Hosen** (`STILE`, Farbrollen in `ROLLEN`):
  - Bisherige: Latzhose, Karohemd, Overall, Regenjacke, Pulli, Kleid.
  - Neu: T-Shirt & Shorts 250, Kapuzenpulli 900, Lederjacke 6.000, Sonntagsanzug 25.000, Trachtenanzug 120.000, Goldbestickter Mantel 480.000.
- **Hüte und Mützen** (`HUETE`):
  - Bisherige bleiben.
  - Neu: Cowboyhut 2.500, Zylinder 12.000, Trachtenhut mit Feder 40.000, Krone 500.000.
- **Schuhe und Stiefel** (`SCHUHE`, neu):
  - Arbeitsstiefel (Standard; bei der Regenjacke weiter grün), Gummistiefel 200, Turnschuhe 700, Wanderstiefel 3.000, Cowboystiefel 15.000, Goldstiefel 250.000.
- **Teure Teile** (Mantel, Krone, Goldstiefel, Tracht) haben mehr Einzelheiten. Mantel und Krone funkeln (`funkeln()`).
- Die IDs aller Kleidungsstücke teilen sich `S.schrank`, deshalb dürfen sie nicht doppelt vorkommen.

## Teile, die nur auf Claude etwas tun

Wenn die Datei woanders läuft, schaden diese Teile nicht. Man kann sie stehen lassen.

- **`window.claude`:** Nur in der Claude-Version vorhanden. Ohne Claude ist der Wert `undefined`, und das Spiel speichert ganz normal im Browser.
- **`claude.use('downloads')`:** Damit klappt „Als Datei sichern“ innerhalb von Claude. Woanders gibt es einen normalen Download.
- **Konto-Speicher** (`WOLKE`, `wolkeStart`, `wolkePush` …):
  - Er speichert den Hof im Claude-Konto des Besitzers, damit er auf Mac und iPhone gleich ist.
  - Er arbeitet nur in Claude und sonst gar nicht.
  - Wenn du das Spiel ganz von Claude löst, kannst du diesen Block entfernen. Frag mich aber vorher.
- **Service Worker** (`sw.js`): Wird nur über http(s) registriert, also beim WLAN-Start, nicht in Claude.

## Dateien im Ordner `Sonnenhof-online`

- **`Sonnenhof-v21_….html`:** die aktuelle Spieldatei.
- **`Sonnenhof im WLAN starten.command`:** startet einen kleinen Server auf dem Mac (Port 8480), damit Freunde im selben WLAN mitspielen können. Er zeigt einen QR-Code.
- **`Weitere Dateien/WLAN-Technik (nicht anfassen)/`:**
  - `index.html`: muss eine Kopie der neuesten Spieldatei sein.
  - Außerdem `wlan-server.js`, `sw.js`, `manifest.webmanifest` und die Icons.
- **Wichtig bei jeder neuen Version:** Die neue Spieldatei zusätzlich als `index.html` in den WLAN-Ordner kopieren (die alte `index.html` ersetzen). Sonst spielen die Freunde im WLAN noch die alte Version.
- **`Weitere Dateien/Spielstände/`:** gesicherte Spielstände (Name jetzt mit Datum und Uhrzeit).
- **`Weitere Dateien/Alte Versionen und Prompts/`:** frühere Versionen und Prompts.

## Mögliche nächste Schritte (nur nach Rückfrage)

- **Schutz gegen Bearbeiten der Spielstand-Datei:** zum Beispiel eine Prüfsumme, damit niemand das Geld in der Datei ändert.
- **Kanisterpreis überdenken:** Ein Kanister für 50 M füllt einen ganzen Tank. Volltanken kostet dagegen bis zu 2.295 M. Wer schlau ist, fährt leer und kippt einen Kanister rein. Das ist vom Besitzer so gewollt, ändert sich nur auf Wunsch.
- **Neue Inhalte:** zum Beispiel weitere Pflanzen, Tiere oder Spielhallen-Spiele, aber nur nach Absprache.
