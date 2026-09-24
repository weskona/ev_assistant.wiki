[🇬🇧 English](Home) · 🇩🇪 Deutsch

# EV Assistant Wiki

Dieses Wiki ergänzt die [README](https://github.com/weskona/ev_assistant#readme) um tiefere Erklärungen und praktische Fehlersuche. Die README bleibt die maßgebliche Referenz für Installation, die komplette Konfigurations-Schritt-Tabelle, alle Sensoren/Services und die Panel-Tour — dort startet ihr am besten bei der Ersteinrichtung.

## Seiten

- **[Automatische evcc-Modus-Steuerung — Tiefer Einblick](Automatic-evcc-Mode-Control-DE)** — wie die dreistufige `pv`/`minpv`/`now`-Entscheidung, der Tages-Puffer, die PV-Überschuss-Anrechnung, die Echtzeit-Übersteuerung samt wirtschaftlicher Kappung und die Speicher-Priorität zusammenspielen, mit einem vollständig durchgerechneten Beispiel.
- **[Fremdladungserkennung — Tiefer Einblick](External-Charge-Detection-Deep-Dive-DE)** — die exakte Zustandsmaschine hinter `ChargeDetector`: Sitzung starten/beenden, der Rekuperations-Schutz, das Zusammenführen fälschlich aufgeteilter Sitzungen und die Plausibilitätsprüfungen.
- **[Nutzungsprofil & Recency-Weighting — Tiefer Einblick](Usage-Profile-Deep-Dive-DE)** — Live-SoC-Ratchet vs. Fahrtenbuch, das gleitende 8-Tage-Fenster-Modell, Urlaubs-Ausschluss und die Migration bestehender Installationen.
- **[Anleitung: Panel anpassen](Panel-Customization-Guide-DE)** — eine praktische Anleitung zur Karten-Auswahl, Drag & Drop und Größenänderung im Beta-Panel.
- **[Architektur & Mitwirken](Architecture-and-Contributing-DE)** — die Modul-Struktur, warum die Trennung engine/coordinator wichtig ist, und eine Schritt-für-Schritt-Anleitung zum Hinzufügen eines neuen Sensors.
- **[FAQ / Fehlersuche](FAQ-Troubleshooting-DE)** — Antworten auf die Fragen, die am häufigsten aufkommen, sobald die automatische evcc-Steuerung läuft, z.B. „warum lädt das Auto gerade", „warum wurde nachts aus dem Netz geladen statt auf PV zu warten", „evcc zeigt `smart` statt `pv` an, ist das ein Bug".

## Weitere Ressourcen

- [CHANGELOG](https://github.com/weskona/ev_assistant/blob/main/CHANGELOG.md) — was sich in welcher Version geändert hat.
- [Issues](https://github.com/weskona/ev_assistant/issues) — Bug-Reports und Feature-Wünsche.
- [README (Deutsch)](https://github.com/weskona/ev_assistant/blob/main/README.de.md) — die deutsche Spiegelung der Haupt-README.
