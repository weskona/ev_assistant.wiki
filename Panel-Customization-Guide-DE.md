[🇬🇧 English](Panel-Customization-Guide) · 🇩🇪 Deutsch

# Anleitung: Panel anpassen

Eine praktische Anleitung zur Karten-Anpassung im Beta-Übersicht-Tab — die Ein-Absatz-Zusammenfassung steht im README-Abschnitt [Tab „Übersicht (Beta)"](https://github.com/weskona/ev_assistant/blob/main/README.de.md#panel--dashboard).

## Öffnen

Im Tab **Übersicht (Beta)** auf den Zahnrad-Button **„Anpassen"** neben der Pillenreihe oben klicken. Das öffnet ein Popup mit jeder verfügbaren Karte für den aktuellen [Lademodus](https://github.com/weskona/ev_assistant/blob/main/README.de.md#lademodus) (Nur zuhause / Gemischt / Nur auswärts) — welche Karten verfügbar sind, passt sich genauso an wie der Tab selbst (z.B. keine Wallbox-Karte im Modus „Nur auswärts").

## Was sich ändern lässt

- **Sichtbarkeit** — eine Checkbox je Karte. Eine Karte abzuhaken blendet sie aus dem Tab aus, sie **bleibt aber in dieser Auswahlliste** — sie wird nicht gelöscht, nur gerade nicht angezeigt.
- **Reihenfolge** — eine Kartenzeile per Drag & Drop nach oben/unten ziehen (funktioniert per Touch UND Maus — die Umsetzung nutzt Pointer-Events statt natives HTML5-Drag-and-Drop, genau damit es auf dem Handy identisch funktioniert). Ein Geister-Element folgt dem Finger/Cursor, während ein gestricheltes Platzhalter-Feld zeigt, wo die Karte landen würde.
- **Größe** — jede Karte hat eine Breiten-Auswahl: **1/3, 1/2, 2/3 oder volle Breite**. Damit lassen sich Karten nebeneinander statt immer volle Breite und übereinander anordnen. Auf schmalen Bildschirmen (Handy) fällt jede Größe auf volle Breite zurück, unabhängig von der Auswahl — die Größenwahl wirkt sich nur auf ausreichend breiten Ansichten aus.

## Wo das gespeichert wird

Das Layout wird **serverseitig** gespeichert (intern der Service `set_panel_layout`, in der eigenen Speicherung der Integration abgelegt, als Attribut `panel_layout` am `count`-Sensor sichtbar) — nicht im Browser-Speicher. Öffnet das Panel vom Handy, Tablet oder einem anderen Browser, und ihr seht exakt dasselbe Layout. Es gibt keinen „Auf Standard zurücksetzen"-Button; wollt ihr die ursprüngliche Anordnung zurück, müsst ihr alles manuell wieder passend einstellen (oder einfach einzelne Karten, bei denen ihr es euch anders überlegt habt, wieder ein-/ausblenden).

## Praktische Layout-Ideen

- **Kompakte einspaltige Ansicht** (gut für eine Handy-Dashboard-Kachel): alle Karten auf volle Breite lassen, nur so umsortieren, dass die am häufigsten gecheckten (z.B. Wallbox-Status, Kennzahlen-Reihe) oben stehen.
- **Breites Desktop-Paar**: die Kosten-Hero-Karte oben auf volle Breite, dann Kennzahlen-Reihe und Wallbox-Statuskarte je auf 1/2 setzen, damit sie darunter nebeneinander stehen, danach Vergleichs- und Ladeort-Aufschlüsselungs-Karte (ebenfalls je 1/2) darunter.
- **Minimale „nur Ladestatus"-Ansicht**: alles bis auf die Wallbox-Statuskarte und die Karte zur automatischen Ladesteuerung ausblenden (falls `evcc_mode_control_enabled` an ist) — nützlich für ein kleines, dauerhaft sichtbares Tablet an der Haustür.

## Der Bug, durch den eine einzelne ausgeblendete Karte alles kaputt machte (vor Release behoben)

Nützlich zu wissen, falls ihr in der Historie oder einem alten gecachten Panel-Build stöbert: eine frühe Version dieses Features hatte eine Verteiler-Funktion, die Karteninhalte in fester Reihenfolge aktualisierte, abgesichert nur über die Existenz der *ersten* Karte in dieser Reihenfolge. Genau diese eine Karte auszublenden (oder, bevor das Layout in vollständig unabhängige Karten aufgeteilt wurde, eine Hälfte eines kombinierten „Hero"/„Unten"-Paares) brach die gesamte Update-Funktion mittendrin stillschweigend ab — jede Karte, die in der internen Update-Reihenfolge NACH der ausgeblendeten stand, hörte komplett auf, sich zu aktualisieren, was exakt aussah wie „die von mir ausgewählte Karte zeigt sich einfach nicht an". Behoben, indem jeder Wert-Setzungs-Block einzeln statt über eine gemeinsame frühe Rückkehr abgesichert wurde. Zeigt sich eine Karte nach einer ungewöhnlichen Kombination auf einem alten gecachten JS-Build stillschweigend nicht aktualisierend, ist ein harter Reload (den gecachten Panel-Bundle leeren) das Erste, was man probieren sollte.
