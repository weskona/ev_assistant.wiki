[🇬🇧 English](FAQ-Troubleshooting) · 🇩🇪 Deutsch

# FAQ / Fehlersuche

Praktische Fragen, die aufkommen, sobald die [automatische evcc-Modus-Steuerung](Automatic-evcc-Mode-Control-DE) läuft. Für Einrichtungsprobleme zuerst den [Troubleshooting/FAQ-Abschnitt](https://github.com/weskona/ev_assistant/blob/main/README.de.md#fehlersuche--faq) der README prüfen — diese Seite behandelt *Verhalten*, nicht die Einrichtung.

### „Warum lädt mein Auto gerade?"

Zustand und Attribute des `evcc_mode_control`-Sensors prüfen:

- **Zustand `minpv`**: dieser Modus pausiert nie — er lädt durchgehend mit mindestens `wallbox_min_power_w`, PV hin oder her, weil `verfuegbare_kwh` unter dem komfortablen `target_kwh`-Puffer liegt. `verfuegbare_kwh` gegen `min_kwh`/`target_kwh` vergleichen, um den Grund zu sehen. Ist die PV gerade niedrig, kommt der Großteil der Leistung aus dem Netz — das ist für diese Stufe erwartet, kein Bug.
- **Zustand `now`**: `verfuegbare_kwh` liegt sogar unter `min_kwh` (morgiger Bedarf) — ein dringendes volles Netzladen.
- **Zustand `pv`, zieht aber trotzdem etwas Netzstrom**: das ist die [Echtzeit-Übersteuerung](Automatic-evcc-Mode-Control-DE#die-echtzeit-ebene-kleinen-überschuss-einfangen), die einen kleinen, echten Überschuss unterhalb der Mindestladeleistung auffängt — `pv_ueberschuss_w` und `pv_override_mischpreis_kwh` prüfen.

### „Es hat nachts aus dem Netz geladen, obwohl für heute reichlich PV vorhergesagt war"

Das war ein echter Produktionsvorfall, behoben in 0.98.6 — siehe den Abschnitt [PV-Überschuss-Anrechnung](Automatic-evcc-Mode-Control-DE#die-pv-überschuss-anrechnung). Sicherstellen, dass `pv_forecast_today_remaining_entity` tatsächlich konfiguriert ist; ohne sie kann die heutige PV nichts ausgleichen, und der Puffer stammt nur aus historischen Schnitten. Ist sie konfiguriert, `pv_ueberschuss_puffer_kwh` am `evcc_mode_control`-Sensor prüfen — es zeigt genau, wie viel Überschuss an diesem Morgen angerechnet wurde.

### „Der Mischpreis wirkt hoch, obwohl das Auto aus PV lädt"

Die `pv_override_mischpreis_kwh`/die Live-Skala „Wirtschaftlichkeit Netz-Zuschuss" wird aus dem **gesamten** Netzbezug des Hauses (`gridPower`) berechnet, nicht aus der Ladesession des Autos allein. Das Auto kann gerade bevorzugt Sonne bekommen, während der Rest des Hauses (Grundlast, ein ebenfalls ladender Heimspeicher) das gesamte Haus trotzdem in den Netto-Netzbezug drückt. Es ist eine Echtzeit-Momentaufnahme und schwankt mit Wolken und Hausverbrauch — ein kurzzeitig hoher Wert heißt nicht, dass das Auto aufgehört hat, Sonne zu nutzen.

### „Sollte ich die wirtschaftliche Kappung (Mindest-Solaranteil) setzen, und welchen Wert?"

Standardmäßig aus (jeder positive Überschuss unter `wallbox_min_power_w` wird bedingungslos durch Netzstrom ergänzt). Ein sinnvoller Startwert ist **50 %** — genau die Mitte zwischen Einspeisevergütung und Netzpreis. Darunter wäre mehr als die Hälfte des Zuschusses netzbasiert, zu eurem (meist deutlich höheren) Netzpreis. Es gibt keinen universell „richtigen" Wert — es ist ein Kompromiss zwischen „nie einen Tropfen Sonne verschenken" (0 %, aktuelles Standardverhalten) und „nur reines PV-Laden minimal anschieben" (hoher Anteil, nahe am Einspeisepreis). `pv_override_mischpreis_kwh` eine Weile ohne gesetzte Kappung beobachten, um ein Gefühl für die eigenen typischen Werte zu bekommen, bevor einer gewählt wird.

### „evccs eigene Oberfläche zeigt `smart` statt `pv`/`minpv` an — ist das ein Bug?"

Nein — evcc 0.316.0 hat `pv` in `smart` umbenannt und `minpv` durch ein separates Feld `alwaysCharge` (`on`/`once`/`off`) ersetzt. ev_assistant übersetzt transparent in beide Richtungen: es **schreibt** weiterhin `pv`/`minpv` (evcc bildet das automatisch ab) und **liest** `smart` + `alwaysCharge` zurück und übersetzt es für eigene Vergleiche und die Panel-Anzeige zurück zu `pv`/`minpv`. In ev_assistants eigenen Sensoren und im Panel seht ihr unabhängig von eurer evcc-Version immer nur `pv`/`minpv`/`now`.

### „Der Fahrzeug-eigene SoC-Sensor und evcc widersprechen sich"

Das ist fast immer eine Frage der Aktualität der Quelle, kein Bug in einem der beiden Systeme — prüft, ob die eigene Fahrzeug-Telemetrie-Verbindung (Cloud-API, OBD-Dongle, MQTT-Brücke) tatsächlich online ist und sich kürzlich gemeldet hat. Ein eingefrorener Wert auf einer Seite (z.B. eine WiCAN/MQTT-Brücke, die nach einem Netzwerk-Aussetzer offline gegangen ist) zeigt einen stehenden Wert, während die andere Seite live weiterläuft.

### „Speicher-Priorität ist aktiviert, aber `prioritySoc` scheint sich nicht zu ändern"

Prüfen, ob das Fahrzeug von evccs Ladepunkt tatsächlich als `connected` gemeldet wird — die Übersteuerung greift nur, solange angesteckt ist, und nur wenn `evcc_battery_priority_enabled` an ist. Sie stellt beim Abstecken die zuvor beobachtete eigene `prioritySoc` wieder her statt eines festen Werts — hattet ihr vor dem Aktivieren nie eine eigene gesetzt, prüft, ob `evcc_battery_priority_baseline_soc` in den gespeicherten Daten der Integration nicht auf einem unerwarteten Wert aus einer früheren Session hängen geblieben ist.

### „Mein Nutzungsprofil hat sich nach dem Update zurückgesetzt / sieht anders aus"

Zwei Änderungen sind hier relevant:

- **0.98.2**: das Fahrzeug-Nutzungsprofil fällt für einen Wochentag ohne Live-SoC-Daten nicht mehr auf das (ungenauere) Fahrtenbuch zurück — eine frische Installation braucht jetzt tatsächlich ~1-2 Wochen, um ein vollständiges Profil aufzubauen, ohne ungenaueren Fallback in der Zwischenzeit.
- **0.98.3**: sowohl Fahrzeug- als auch Hausprofil wechselten von einem Lebenszeit-Durchschnitt zu einem gleitenden Fenster der letzten 8 Beobachtungen je Wochentag. Bestehende Installationen wurden automatisch migriert (der alte Lebenszeit-Schnitt wurde ein einzelner Startwert, niemandes Profil ist also auf leer zurückgefallen) — aber das Profil passt sich jetzt innerhalb von Wochen an ein geändertes Verhalten an statt erst nach Jahren, was wie eine „andere" Zahl aussehen kann, obwohl nichts falsch ist.
