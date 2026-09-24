[🇬🇧 English](Automatic-evcc-Mode-Control) · 🇩🇪 Deutsch

# Automatische evcc-Modus-Steuerung — Tiefer Einblick

Diese Seite geht Schritt für Schritt durch alles, was `evcc_mode_control_enabled` tatsächlich tut, mit einem echten durchgerechneten Beispiel. Die kondensierte Referenz steht im Abschnitt [Automatische evcc-Modus-/SoC-Steuerung](https://github.com/weskona/ev_assistant/blob/main/README.de.md#automatische-evcc-modus-soc-steuerung) der README; diese Seite erklärt, *warum* an einem bestimmten Tag ein bestimmter Modus gewählt wurde.

## Die drei Stufen

`engine.determine_evcc_mode(available_kwh, min_kwh, target_kwh)` ist ein reiner Vergleich:

- `available_kwh >= target_kwh` → **`pv`** — komfortabler Puffer, reine Solarladung, keine Eile.
- `min_kwh <= available_kwh < target_kwh` → **`minpv`** — unter dem komfortablen Puffer, lädt jetzt stetig (Mindestleistung + verfügbare Sonne), egal ob Tag oder Nacht.
- `available_kwh < min_kwh` → **`now`** — deckt nicht einmal den morgigen Bedarf, erzwingt volles Netzladen.

`available_kwh` ist einfach aktueller SoC × nutzbare Akkukapazität. Der interessante Teil ist, wie sich `min_kwh`/`target_kwh` zusammensetzen.

## Den Puffer aufbauen: `min_kwh` / `target_kwh`

Beide starten aus demselben Wochentags-Nutzungsprofil (ein recency-gewichtetes gleitendes Fenster über die letzten 8 beobachteten Tage je Wochentag, aus dem Live-SoC-Ratchet — siehe den Nutzungsprofil-Abschnitt der README):

```
min_raw    = rest_heute + profil[morgen]
target_raw = rest_heute + profil[morgen] + profil[übermorgen]   # EVCC_MODE_TARGET_DAYS = 2
min_kwh    = min_raw    * (1 + puffer_pct / 100)
target_kwh = target_raw * (1 + puffer_pct / 100)
```

`rest_heute` ist der heutige Rest-Eigenbedarf — der Wochentags-Schnitt, proportional zum bereits vergangenen Tagesanteil heruntergerechnet (`remaining_today_kwh()`), minus dem heute schon Verbrauchten, minus dem heute noch prognostizierten PV-Überschuss (`pv_forecast_today_remaining_entity`, netto nach dem Rest-Eigenbedarf des Hauses, falls `home_consumption_entity` konfiguriert ist).

Der 2-Tage-Vorlauf in `target_kwh` existiert genau dafür, dass ein bekannter, verbrauchsstarker Tag *nach* morgen einen ganzen Tag sanftes `minpv`-Laden als Vorwarnung bekommt, statt erst als akutes `now` entdeckt zu werden, sobald er „morgen" ist und ein sanftes Laden schon zu spät wäre.

### Die PV-Überschuss-Anrechnung

Das ist der Teil, der uns in der Produktion überrascht hat: die heutige PV-Prognose gleicht nicht nur den *heutigen* Bedarf aus — jeder Überschuss darüber hinaus reduziert zusätzlich `min_kwh`/`target_kwh`, weil dieser Überschuss (sobald er durch eine normale `pv`-Ladung tatsächlich eingefangen wird) auch den Akkustand für morgen anhebt.

```
pv_ueberschuss_nach_heute = max(0, pv_fuer_auto - rest_heute_roh)
min_raw    = max(0, (rest_heute + profil[morgen])                            - pv_ueberschuss_nach_heute)
target_raw = max(0, (rest_heute + profil[morgen] + profil[übermorgen])       - pv_ueberschuss_nach_heute)
```

Ohne das könnte ein einzelner ungewöhnlich verbrauchsstarker Tag im Puffer-Fenster schon Stunden im Voraus nächtliches Netzladen erzwingen — selbst an einem Tag mit reichlich noch kommender Sonne, die das allein gedeckt hätte.

**Durchgerechnetes Beispiel (der Vorfall, der zu diesem Fix führte):** Donnerstag, 06:00 Uhr, `available_kwh = 21,5`, Puffer 30 %. Wochentags-Profil: Freitag (morgen) 9,75 kWh, Samstag (übermorgen) 16,5 kWh — ein großer Wochenendausflugs-Tag. Der heutige Eigenbedarf ist durch die heutige Prognose schon komplett gedeckt, und es bleiben noch `32,5 kWh` PV für heute übrig.

Ohne die Anrechnung: `target_raw = 9,75 + 16,5 = 26,25` → `target_kwh = 34,1`. `available_kwh (21,5) < target_kwh (34,1)` → **`minpv`**, lädt um 6 Uhr aus dem Netz, obwohl es ein sonniger Tag ist.

Mit der Anrechnung: der übrige Überschuss `28,8 kWh` (32,5 minus dem kleinen heutigen Restbedarf) deckt das komplette `26,25 kWh`-Fenster locker ab → `target_raw = 0` → **`pv`**. Das Auto wartet wie intuitiv erwartet auf Sonne.

Das Attribut `pv_ueberschuss_puffer_kwh` am `evcc_mode_control`-Sensor zeigt genau, wie viel Überschuss so angerechnet wurde — damit lässt sich dieser Mechanismus an jedem Morgen live nachvollziehen.

## Die Echtzeit-Ebene: kleinen Überschuss einfangen

Die Stufen oben werden etwa minütlich neu berechnet — bewusst träge, Tages-Ebene. Darüber liegt eine schnellere Ebene, die auf den AKTUELLEN PV-Überschuss reagiert (Site-PV minus Netzeinspeisung) und `pv` in Echtzeit auf `minpv` hochstufen kann (niemals umgekehrt):

- Überschuss unter `wallbox_min_power_w` (Standard 1380 W = 6 A × 230 V), aber noch positiv → im reinen `pv`-Modus würde die Wallbox gar nichts ziehen (ein Ladegerät kann nicht unterhalb seines Mindeststroms modulieren), der Überschuss ginge also einfach in die Einspeisung. Die Übersteuerung hebt auf `minpv` an, damit er genutzt wird, ergänzt um einen kleinen Netz-Zuschuss bis zur Mindestleistung.
- Eine 100-W-Hysterese verhindert Flattern, sobald `minpv` aktiv ist: Rücksprung auf `pv` erst, wenn der Überschuss die Schwelle um diese Marge übersteigt.

### Die wirtschaftliche Kappung

Mit überwiegendem Netz-Zuschuss einen kleinen Sonnen-Tropfen einzufangen, ist nicht automatisch ein gutes Geschäft: auch PV-Strom fürs Laden ist nicht kostenlos — jede nicht eingespeiste kWh kostet die entgangene Einspeisevergütung. `evcc_realtime_override_min_solar_share` (ein Prozentsatz, standardmäßig aus) gattert die Hochstufung: sie passiert nur, wenn der resultierende Mischpreis mindestens diesen Solaranteil bedeutet.

```
mischpreis = (überschuss_w × einspeiseverg. + netzanteil_w × netzpreis) / wallbox_min_power_w
```

Die passende Preis-Obergrenze für den konfigurierten Anteil wird **bei jedem Zyklus frisch** aus evccs eigenen Live-Tarifen (`tariffFeedIn`/`tariffGrid`) berechnet, nicht als fester Wert gespeichert — bleibt also automatisch korrekt, wenn sich der Tarif ändert. Ein sinnvoller Startwert ist 50 % (genau die Mitte zwischen Einspeisevergütung und Netzpreis): `obergrenze = (einspeiseverg. + netzpreis) / 2`. Der Analyse-Tab im Panel zeigt das live als Karte „Wirtschaftlichkeit Netz-Zuschuss".

## Speicher-Priorität (separater Mechanismus)

`evcc_battery_priority_enabled` hat nichts mit der Modus-Entscheidung oben zu tun — es geht um evccs eigene `prioritySoc`-Einstellung (wie viel PV-Überschuss der Heimspeicher bekommt, bevor das Fahrzeug etwas abbekommt). Eine fest auf 100 % stehende `prioritySoc` bedeutet, dass der Speicher an jedem PV-Überschuss-Tag immer zuerst komplett volllädt; fährt das Fahrzeug genau dann los, bekommt es praktisch keine Solarladung ab. Aktiviert, senkt ev_assistant `prioritySoc`, während das Fahrzeug angesteckt ist (gibt ihm Vorrang vor dem Speicher), und stellt die eigene Einstellung wieder her, sobald es abgesteckt wird. Das betrifft nur, wie *Lade*-Überschuss verteilt wird — kein Einfluss auf das *Entlade*-Verhalten des Speichers.

## Alles, was den profilbasierten Modus übersteuern kann

In ungefährer Prioritätsreihenfolge:

1. **Urlaub** (`urlaub_entity` aktiv) — die komplette Steuerung pausiert, es wird nichts geschrieben.
2. **Wöchentliches Balancing** (`weekly_full_charge_enabled`, fällig) — erzwingt `minpv` / Ziel 100 %.
3. **Manueller Modus oder Schreib-Pause** (`set_evcc_manual_mode`, `set_evcc_mode_control_pause`) — das Panel zeigt weiterhin die berechnete Empfehlung, es wird aber nichts an evcc geschrieben, bis das aufgehoben wird.
4. **Aktiver Ladeplan** (`set_evcc_charge_plan`) — die automatische Steuerung tritt komplett zurück; evccs eigene Tarif-/PV-optimierte Planung übernimmt.
5. Die dreistufige Entscheidung + PV-Überschuss-Anrechnung (oben).
6. Die Echtzeit-Übersteuerung + wirtschaftliche Kappung (oben), immer nur `pv` → `minpv`.
7. Die Überschuss-Zielanhebung (`target_soc` → 100 %, solange echter Überschuss anliegt und der Modus schon `pv` ist).
