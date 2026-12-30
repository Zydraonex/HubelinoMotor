# Kugelaufzug – Förderschnecke für Hubelino / Duplo

Ein motorisierter Aufzug für die Kugelbahn: Eine 3D-gedruckte Förderschnecke hebt die Kugeln in einem Turm nach oben und schiebt sie dort wieder auf die Bahn. Basis, Turm und Deckel passen auf Klemmbausteine im Duplo-Raster, die Höhe lässt sich mit aufsteckbaren Modulen verändern. Der Antrieb ist ein NEMA 17 mit A4988, den Takt erzeugt ein NE555, ganz ohne Mikrocontroller.

| Gesamtansicht | Schnitt |
|---|---|
| ![Gesamtansicht](img/gesamt.png) | ![Schnitt](img/schnitt.png) |

| Eckdaten | |
|---|---|
| Kugel | 24,5 mm |
| Raster | 16 mm, Steinhöhe 19,2 mm |
| Basis | 8 × 8 Noppen, 128 × 128 mm, 3 Steine hoch |
| Turm | 4 × 4 Noppen |
| Einlauf / Auslauf | 4 Steine / 7 + 3 × n Steine über der Bauplatte |
| Tempo | ca. 18–55 U/min, höchstens ebenso viele Kugeln pro Minute |
| Antrieb | NEMA 17 (42,2 × 42,2 × 47,3 mm, Welle 5 mm), A4988, ca. 0,4 A |
| Versorgung | 12 V, ≥ 1 A |

> [!NOTE]
> **Stand: konstruiert und am Rechner geprüft, aber noch nicht gedruckt oder aufgebaut.** Kugeldurchmesser und Klemmung vor dem Drucken der großen Teile prüfen: Kugel messen und zuerst die Testplättchen drucken. Auch der Übergang vom Auslauf auf die Bahn ist noch nicht an echten Teilen getestet.

> [!WARNING]
> Kleine Teile und Kugeln können verschluckt werden, nicht für Kinder unter 3 Jahren. Nur unter Aufsicht eines Erwachsenen betreiben. Zum Öffnen und bei Arbeiten an der Schnecke den Netzstecker ziehen.

## Inhalt

- [Dateien](#dateien)
- [Teile drucken](#teile-drucken)
- [Zukaufteile Mechanik](#zukaufteile-mechanik)
- [Elektronik](#elektronik)
- [Zusammenbau](#zusammenbau)
- [Prüfungen](#prüfungen)
- [Lizenz](#lizenz)

## Dateien

| Pfad | Inhalt |
|---|---|
| `stl/`, `step/` | Druckteile (STL zum Slicen, STEP zum Weiterkonstruieren) |
| `elektronik/` | Schaltplan und Lötskizze als SVG und PNG |
| `img/` | Bilder |

## Teile drucken

| Datei (`stl/`) | Anzahl | Hinweis |
|---|---:|---|
| `test_klemmung_1/2/3` | je 1 | **zuerst drucken!** 1/2/3 Kerben = Klemmkreis 9,4 / 9,5 / 9,6 mm |
| `basis_wanne` | 1 | 8×8 Noppen, 3 Steine hoch (zusammen mit dem Deck) |
| `basis_deck` | 1 | Noppen nach oben |
| `einlaufschale` | 1 | 4×4, fängt die Kugeln vor dem Turm |
| `turm_fuss`, `schnecke_fuss` | je 1 | |
| `turm_modul_3` + `schnecke_modul_3` | je n | **Höhe: +3 Steine (57,6 mm) pro Paar** |
| `turm_modul_2` + `schnecke_modul_2` | nach Bedarf | +2 Steine (38,4 mm) pro Paar, frei mischbar |
| `turm_kopf`, `schnecke_kopf` | je 1 | Auslauf, schiebt die Kugel hinaus |
| `deckel` | 1 | 4×4 Noppen, oberes Lager der Schnecke |

Alle Teile stehen druckfertig und sind ohne Stützen konstruiert. Schichthöhe 0,2 mm, Schnecken besser 0,16 mm mit Brim. 3 Wände, 10–15 % Füllung.

**Unterseiten:** wie bei Duplo hohl mit Röhren, Klemmrippen und dünner Außenwand, passend auf jede Noppenreihe. Bei der Wanne klemmen nur die Ecken, damit sie sich noch abziehen lässt. `turm_fuss` ist unter der Einlaufrinne geschlossen und passt nur auf das Basisdeck.

**Klemmung:** Das Testplättchen, das am besten auf einem echten Stein sitzt, zeigt, welcher Klemmkreis zu deinem Drucker passt. Alle Teile sind mit 9,5 mm (2 Kerben) exportiert. Klemmt das zu fest oder zu locker, lässt sich das über die Maßkompensation im Slicer oder in den STEP-Dateien anpassen.

**Höhen ab Bauplatte:** Einlauf über den vorderen Rand der Schale = 4 Steine. Auslauf = **7 + 3 × n Steine** (n = Anzahl 3er-Module; ein 2er-Modul zählt +2). Die Bahn hinter dem Auslauf darf höchstens so hoch wie die Auslaufkante sein.

| Schnecke Fuß | Schnecke Modul | Schnecke Kopf | Turmkopf | Unterseite Turmmodul |
|---|---|---|---|---|
| ![](img/schnecke_fuss.png) | ![](img/schnecke_modul_3.png) | ![](img/schnecke_kopf.png) | ![](img/turm_kopf.png) | ![](img/unten_turm_modul_3.png) |

## Zukaufteile Mechanik

| Anzahl | Teil | Verwendung |
|---:|---|---|
| 1 | Schrittmotor NEMA 17, 42,2 × 42,2 × 47,3 mm | Antrieb |
| 4 | Senkkopfschraube M3×8 | Motor am Deck |
| 4 | Senkkopfschraube M3×16 + Mutter M3 | Deck auf Wanne |
| 1 | Madenschraube M3×4 | Schnecke auf der Motorwelle |
| 2 | Linsenkopfschraube M3×8 + Scheibe | Platine |

## Elektronik

![Schaltplan](elektronik/1_schaltplan.png)

| Bestückungsseite | Lötseite (gespiegelt) |
|---|---|
| ![Bestückungsseite](elektronik/2_bestueckungsseite.png) | ![Lötseite](elektronik/3_loetseite.png) |

| Ref | Wert | | Ref | Wert |
|---|---|---|---|---|
| U1 | NE555 (DIP-8, mit Sockel) | | C1, C2 | 10 nF |
| U2 | 78L05 (TO-92) | | C3, C5 | 100 nF |
| A4988 | Modul auf 2× Buchsenleiste 1×8 | | C4 | 100 µF / 35 V |
| R1 | 4,7 kΩ | | D1 | 1N5819 |
| R2 | 22 kΩ | | RV1 | Trimmer 50 kΩ, 3 Pins in Reihe (z. B. 3296W-503) |
| R3 | 2,2 kΩ (nicht weglassen) | | | Buchse für 6-mm-Loch, Netzteil 12 V / ≥ 1 A, Lochraster 50 × 70 mm |

Ein- und ausgeschaltet wird über den Netzstecker. RV1 vor dem Zuschrauben des Decks einstellen. Für festes Tempo statt RV1 einen Widerstand von Loch (12,10) nach (12,12) löten: 27 kΩ ≈ 26 U/min, 10 kΩ ≈ 39 U/min.

**R3:** Der NE555 gibt an 5 V nur ca. 3,3 V aus, der A4988 braucht mindestens 3,5 V als HIGH.

**Versorgung:** NE555 und A4988-Logik laufen an 5 V aus dem 78L05. In dieser Schaltung nicht an 12 V legen, der STEP-Eingang des A4988 verträgt das nicht.

### Löten
1. Lötseite nach Bild 3 ziehen (blanker Draht). Dann BR1 und BR2 isoliert auf der Oberseite.
2. Widerstände, D1, Sockel, Kondensatoren, 78L05 (flache Seite zu Reihe 4), Buchsenleisten, zuletzt C4.
3. **Vor dem Einsetzen von NE555 und A4988** einschalten: 5 V zwischen NE555 Pin 8 und Pin 1, 12 V zwischen VMOT und GND.
4. Module einsetzen, aber **Motor noch nicht anschließen**. Vref am Poti des A4988 auf ca. 0,4 A stellen: `Vref = 0,4 × 8 × Rs` (Rs = 0,1 Ω → 0,32 V). Rs steht auf den kleinen Widerständen des Moduls (R100 = 0,1 Ω, R050 = 0,05 Ω).
5. Ausschalten, Motor anlöten. Spulenpaare mit dem Multimeter suchen: wenige Ohm = gleiche Spule.
6. Von oben gesehen muss sich die Schnecke **im Uhrzeigersinn** drehen. Sonst 1A und 1B tauschen.

Tempo mit RV1: 18–55 U/min, das sind höchstens ebenso viele Kugeln pro Minute. Langsam beginnen.

## Zusammenbau

| Explosionsansicht | Basis offen |
|---|---|
| ![Explosionsansicht](img/explosion.png) | ![Basis offen](img/basis_offen.png) |

1. Motor von unten ans Deck schrauben, Stecker zur Mitte der Basis. Platine und Buchse (6-mm-Loch) in die Wanne einbauen.
2. Muttern M3 seitlich in die Eckpfosten schieben, Deck aufschrauben.
3. `schnecke_fuss` auf die Welle, ca. 1 mm Karton unterlegen, Madenschraube gefühlvoll anziehen (sie schneidet ihr Gewinde selbst in den Kunststoff), Karton entfernen. Nach Schritt 4 ist sie nicht mehr erreichbar.
4. `turm_fuss` aufstecken, die Öffnung zeigt zur großen Noppenfläche. Schale davor, der niedrige Rand nach außen.
5. Abwechselnd Schneckenmodul (D-Zapfen passt nur in einer Stellung) und Turmmodul (Sichtschlitz nach vorne) aufstecken, dann Kopf und Deckel.

## Prüfungen

Am Rechner geprüft, noch nicht an gedruckten Teilen:

- **Kugelweg:** Kanal, Wendel mit Stoßstellen, Einzug und Auswurf ohne Klemmen (24,5-mm-Kugel)
- **Einbau:** keine Überschneidungen zwischen Motor, Platine und Druckteilen
- **Unterseiten:** Platz für jede Noppe im Raster, auch um ganze Reihen versetzt (Ausnahme `turm_fuss`)
- **Lötskizze:** keine Kurzschlüsse, keine offenen Verbindungen

## Lizenz

© 2026 Timo Klein

| Teil | Lizenz |
|---|---|
| Konstruktion (STL, STEP), Schaltplan und Lötskizze, Bilder, Dokumentation | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.de) – siehe [`LICENSE`](LICENSE) |

Du darfst das Projekt nachbauen, verändern und weitergeben, **aber nicht kommerziell nutzen**. Dazu gehört auch, dass du keine gedruckten Teile, Bausätze, Platinen oder fertigen Aufzüge verkaufen darfst. Bei jeder Weitergabe musst du den Urheber nennen, zum Beispiel so:

> Kugelaufzug von Timo Klein, CC BY-NC 4.0, mit Link auf dieses Projekt

Bei geänderten Versionen musst du angeben, dass sie verändert wurden. Für eine kommerzielle Nutzung frag bitte beim Autor nach.

**Kontakt:** [info@etechnik-klein.de](mailto:info@etechnik-klein.de)

LEGO und DUPLO sind Marken der LEGO Gruppe, Hubelino ist eine Marke des jeweiligen Inhabers. Dieses Projekt steht in keiner Verbindung zu diesen Firmen.
