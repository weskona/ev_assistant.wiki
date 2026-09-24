[🇬🇧 English](Usage-Profile-Deep-Dive) · 🇩🇪 Deutsch

# Nutzungsprofil & Recency-Weighting — Tiefer Einblick

Wie ev_assistant den typischen Tagesbedarf des Fahrzeugs (und optional des Hauses) lernt, und warum er sich jetzt innerhalb von Wochen statt Jahren anpasst. Die Sensor-Referenz steht im [Nutzungsprofil](https://github.com/weskona/ev_assistant/blob/main/README.de.md#nutzungsprofil)-Abschnitt der README; diese Seite erklärt das Modell dahinter.

## Zwei Quellen, ein Zweck

- **`usage_profile()`** — aus dem Fahrtenbuch abgeleitet (`verbrauch_kwh` je Fahrt, oder `km × vehicle_avg_consumption` als Schätzung). Das zeigen die Panel-Karte „Nutzungsprofil" und die Sensoren `usage_profile`/`usage_profile_tomorrow` — eine einfache, rein fahrtbasierte Sicht.
- **`vehicle_discharge_usage_profile()`** — aus einem **Live-SoC-Ratchet**, der den *gesamten* Netto-Verbrauch des Fahrzeugs (Fahren **und** Standby-Verbrauch, z.B. Klimatisierung im Stand) fortlaufend aus jedem SoC-Messwert verfolgt. Das ist das Profil, das tatsächlich die [automatische evcc-Modus-Steuerung](Automatic-evcc-Mode-Control-DE) speist — reine Fahrtwerte würden Standby-Verbrauch und kurze Fahrten übersehen, deren SoC-Abfall erst später, im Stand zwischen den Fahrten, gemeldet wird.

Bis zum 24.09.2026 fiel das Steuerungs-Profil für jeden Wochentag, den der Live-Tracker noch nicht beobachtet hatte (hauptsächlich die ersten 1-2 Wochen nach Einrichtung), auf den Fahrtenbuch-Wert zurück. Dieser Fallback wurde komplett entfernt (0.98.2) statt repariert, weil er Urlaubstage nicht ausschloss wie der Live-Tracker es tut, und dafür eine eigene Urlaubs-Korrekturlogik gebraucht hätte — eine frische Installation behandelt einen noch nicht beobachteten Wochentag jetzt einfach als 0 kWh Bedarf, bis der Tracker aufgeholt hat, was etwa zwei Wochen dauert.

## Das gleitende Fenster (0.98.3)

Sowohl das Fahrzeug- als auch das optionale Hausprofil waren früher ein Lebenszeit-Durchschnitt: `Gesamt-kWh ÷ Anzahl beobachteter Tage` seit Einrichtung. Das passt sich extrem langsam an — ein tatsächlich geändertes Nutzungsverhalten (neuer Arbeitsweg, ein Jahreszeitwechsel) bewegt einen Mehrjahres-Schnitt kaum.

Das Datenmodell ist jetzt ein **gleitendes Fenster der letzten `USAGE_PROFILE_WINDOW_DAYS` (8) beobachteten Kalendertage je Wochentag**:

```
{"0": [{"date": "2026-09-01", "kwh": 5.2}, {"date": "2026-09-08", "kwh": 6.1}, ...],
 "1": [...], ..., "6": [...]}
```

Der überall angezeigte Durchschnitt (`usage_profile`, die Puffer-Berechnung von `evcc_mode_control` usw.) ist einfach der Mittelwert dessen, was gerade in der Liste dieses Wochentags steht — die Liste selbst ist Summe UND Nenner zugleich, was auch die Urlaubskorrektur unten trivial macht. Ein noch nicht beobachteter Tag fehlt einfach in seiner Liste (statt als 0 kWh angenommen zu werden), und sobald das Fenster 8 Einträge für einen Wochentag hat, verdrängt ein neunter den ältesten — genau diese Verdrängung IST die Recency-Gewichtung, nichts Exotischeres als „die letzten N behalten".

**Konkret**: ändert sich euer Arbeitsweg und kommen ab sofort jeden Dienstag 5 kWh dazu, spiegelt das gleitende Fenster den neuen Normalzustand nach 8 Dienstagen (etwa zwei Monate) vollständig wider. Ein Lebenszeit-Schnitt über zwei Jahre Historie hätte sich bis dahin kaum bewegt.

### Nächtlicher Rollover füllt die Nullen auf

Ein Tag, an dem das Fahrzeug wirklich nicht genutzt wurde, muss trotzdem als „0 kWh beobachtet" für diesen Wochentag zählen, sonst würde der Schnitt nach oben verzerrt, weil nur Tage mit echtem Verbrauch je erfasst würden. Ein nächtlicher Rollover-Hook (`_update_vehicle_discharge_profile()`) geht jeden Kalendertag seit dem letzten Rollover durch und legt einen Null-kWh-Fenster-Eintrag für jeden Tag an, der noch keine echte Buchung hat — `append_recent_weekday_day(..., kwh=0.0, ...)` addiert nur, ist also ein No-op, falls für dieses Datum schon eine echte Buchung existiert, keine Doppelzählung.

### Urlaubs-Ausschluss

Ein korrekt als Urlaub ausgeschlossener Tag (`urlaub_entity` aktiv) bekommt gar keinen Fenster-Eintrag — er zählt nicht als „0-kWh-Tag", was den Schnitt sonst nach unten ziehen würde. Wurde der Urlaubsschalter erst NACH Abfahrt umgelegt (ein dokumentierter Produktionsvorfall), entfernt der Service `urlaub_seit` diesen Tages-Eintrag rückwirkend aus dem Fenster. Weil das gleitende Fenster einen aufsummierten Eintrag pro Kalendertag speichert statt eines Logs einzelner Ereignisse, wirkt diese Korrektur kalendertag-genau — sie entfernt den ganzen Tag, nicht nur den Anteil nach dem exakten Umschalt-Zeitpunkt. In der Praxis ist das ohnehin der relevante Fall („ich habe vergessen, den Urlaubsmodus vor der Abfahrt heute Morgen umzulegen").

### Ausreißer-Dämpfung (unverändert, unabhängig)

`clamp_weekday_contribution()` deckelt, wie stark der Beitrag eines einzelnen Tages den aktuellen Fenster-Schnitt verschieben darf, bevor er addiert wird — das ist unabhängig vom Fenster-Mechanismus selbst und wirkt genau wie zuvor, nur gegen den aktuellen Fenster-Schnitt statt einen Lebenszeit-Schnitt.

## Migration

Bestehende Installationen wurden bei der Einführung nicht auf leer zurückgesetzt. Eine einmalige, idempotente Migration wandelt die alte Lebenszeit-Summe/-Zähler je Wochentag in einen einzelnen synthetischen Fenster-Eintrag um (datiert auf „gestern", damit er als Erstes verdrängt wird, sobald echte Daten hereinkommen) — der bisherige Schnitt bleibt als Tag 1 des neuen Fensters erhalten, statt zu verschwinden.
