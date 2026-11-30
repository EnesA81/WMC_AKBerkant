# KM3-05 – Flexbox: Jetzt du!

Die drei Aufgaben vom 24.11.2026: Kopfleiste untersuchen, Kartenbreiten berechnen und den Merch-Stand bauen.

- `index.html` und `style.css`: Merch-Stand mit dem unveränderten HTML aus Beispiel 1, ergänzt um das HTML-Grundgerüst.
- `pruefung.html` und `pruefung.css`: Vergleichsbeispiele zu Aufgabe 1 und 2 sowie eine 400px-Vorschau des Merch-Stands.
- In VS Code `index.html` mit Live Server öffnen. Für die Vergleiche `pruefung.html` öffnen.
- Die Links mit `href="#"` stammen aus der HTML-Vorgabe; dies ist eine Layoutübung, kein echter Shop.

## 1. Vorhersage zur Kopfleiste

Diese Vorhersage wurde vor dem Browsertest notiert. Die Leiste verwendet `display: flex`, `align-items: center`, `justify-content: space-between` und `gap: 1rem`.

**Mit `margin-left: auto` am Button:** Bei genügend Platz stehen Logo und Navigation links mit 1rem Abstand. Der Button steht rechts. Sein automatischer linker Außenabstand nimmt den gesamten übrigen freien Platz auf. Für `justify-content: space-between` bleibt deshalb kein freier Platz mehr übrig. Alle drei Elemente sind senkrecht zentriert.

**Ohne `margin-left: auto`:** Logo bleibt links und Button bleibt rechts. Jetzt verteilt `space-between` den freien Platz gleichmäßig auf die zwei Zwischenräume, zusätzlich zum Mindestabstand durch `gap`. Die Navigation wandert nach rechts zwischen Logo und Button. Sie steht nur dann exakt in der Mitte der Leiste, wenn Logo und Button gleich breit sind.

## 2. Vorhersage und Rechnung zu den Kartenbreiten

Diese Rechnung wurde vor dem Browsertest notiert. Voraussetzung: 600px Inhaltsbreite, zwei Lücken zu je 15px und keine zusätzlichen horizontalen Ränder oder Innenabstände an den Testkarten.

1. Platz für Karten: `600 - 2 × 15 = 570px`.
2. Zusammen brauchen die drei Basisbreiten: `3 × 90 = 270px`.
3. Freier Platz zum Wachsen: `570 - 270 = 300px`.

**Alle Karten mit `flex: 1 1 90px`:** Die Wachstumsanteile sind 1 + 1 + 1 = 3. Jede Karte bekommt 300 / 3 = 100px dazu. Ergebnis: **190px / 190px / 190px**.

**Nur die mittlere Karte mit `flex: 2 1 90px`:** Die Wachstumsanteile sind 1 + 2 + 1 = 4. Ein Anteil ist 300 / 4 = 75px. Außen: 90 + 75 = 165px. Mitte: 90 + 150 = 240px. Ergebnis: **165px / 240px / 165px**.

Die Mitte bekommt doppelt so viel vom freien Platz, ist aber insgesamt nicht doppelt so breit. Die Basis von 90px bleibt bei allen gleich. `flex-shrink: 1` kommt hier nicht zum Einsatz, weil genügend Platz vorhanden ist.

## 3. Merch-Stand und Eigenschaftentabelle

| Anforderung | Verwendete Eigenschaft |
|---|---|
| Kinder bilden eine Leiste | `display: flex` am Elternelement |
| Gleiche Abstände, nichts außen | `gap: 1.5rem` |
| Gleiche Höhe der Karten einer Zeile | `align-items: stretch` am `.streifen` |
| Karten wachsen gleichmäßig | `flex: 1 1 14rem` an `.karte` |
| Preis klebt unten in der Karte | `flex-direction: column` an `.karte` und `margin-top: auto` an `.preis` |
| Badge steht rechts in der Karte | `.karte-kopf` als Flexbox und `margin-left: auto` an `.badge` |
| Navigation rutscht nach rechts | `margin-left: auto` an `.links` |
| Unter 700px untereinander | Media Query mit `flex-direction: column` an `.hero`; `.leiste` darf mit `flex-wrap: wrap` umbrechen |

Die Navigation wird durch ihren automatischen linken Außenabstand nach rechts geschoben: Er nimmt den freien Platz zwischen Logo und Navigation ein. `justify-content: space-between` ist für die Merch-Kopfleiste nicht nötig.

Das Bild hat auf breiten Bildschirmen `flex: 0 0 14rem` und `aspect-ratio: 1`. Dadurch bleibt es 14rem breit und quadratisch. Der Text wächst mit `flex: 1 1 18rem` in den restlichen Platz. Unter 700px werden beide mit `flex: none` zurückgesetzt, damit die alte Basisbreite in der Spalte nicht zur unerwünschten Ausgangshöhe wird. Das Bild erhält `aspect-ratio: 16 / 9`.

Die Karten umbrechen mit `flex-wrap: wrap` und ihrer Wunschbreite von 14rem automatisch. Dafür gibt es keine eigene Media Query. `.karte:last-child` gibt nur der letzten Karte einen gestrichelten violetten Rahmen. Es wird keine zusätzliche HTML-Klasse benötigt.

## Browserprüfung

Am 30.11.2026 über einen lokalen HTTP-Server geprüft. Die Messwerte stammen aus den tatsächlichen Elementgrößen im Browser, nicht aus den Beschriftungen.

| Prüfung | Beobachtetes Ergebnis |
|---|---|
| 600px-Container, Wachstum 1:1:1 | Genau 190px / 190px / 190px, jeweils 15px Abstand |
| 600px-Container, Wachstum 1:2:1 | Genau 165px / 240px / 165px, jeweils 15px Abstand |
| Kopfleiste mit automatischem Rand | Abstand zwischen Logo und Navigation 16px; restlicher freier Platz vor dem Button |
| Kopfleiste ohne automatischen Rand | Beide Zwischenräume gleich groß, abgesehen von weniger als 0,02px Rundung |
| Merch bei 1200px | Bild 224 × 224px (= 14rem); drei gleich breite und gleich hohe Karten in einer Zeile; Preise auf gleicher Unterkante |
| Merch im 400px-Viewport | Bild über dem Text, Seitenverhältnis 16:9; drei Karten untereinander; keine Elemente ragen seitlich aus dem sichtbaren Bereich |
| Letzte Karte | Gestrichelter violetter Rahmen durch `.karte:last-child` |
| HTML und CSS | Original-HTML stimmt überein; kein `height`, kein `position`, kein Framework |

Die 400px-Prüfung erfolgte im echten 400px-Viewport des Vorschau-Rahmens auf `pruefung.html`, da die Größenumschaltung des integrierten Browsers nicht zuverlässig übernommen wurde. Die direkt geöffnete DevTools-Geräteansicht wurde nicht benutzt. Bei einer eigenen Kontrolle: `index.html` öffnen, F12 drücken, die Geräteansicht einschalten und 400px Breite eingeben. Eine senkrechte Scrollleiste ist normal; seitliches Scrollen darf beim Merch-Stand nicht nötig sein.

## Quellen

- [Flexbox-Lektion mit „Jetzt du!“](https://github.com/georgernstgraf/GRG-WMC/blob/main/unterricht/KM3-05-flexbox/lesson.html)
- [Original-HTML und Tabelle aus Beispiel 1](https://github.com/georgernstgraf/GRG-WMC/blob/main/unterricht/KM3-05-flexbox/aufgabe.md)

Maßgeblich für den Umfang ist die Aufgabe im Screenshot. Die weiteren Selbsttest- und Transferbeispiele des allgemeinen Aufgabenblatts gehören nicht zu diesen drei Arbeitsaufträgen.
