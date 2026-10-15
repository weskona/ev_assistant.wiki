[🇬🇧 English](Automatic-evcc-Mode-Control) · 🇩🇪 Deutsch

# Automatische evcc-Modus-Steuerung — Tiefer Einblick

Diese Seite ist die vollständige Erklärung dessen, was `evcc_mode_control_enabled` tut, Schritt für Schritt mit durchgerechneten Beispielen — die [Konfiguration](Configuration-DE)-Seite und die Einträge `evcc_mode_control`/`evcc_charge_plan` auf [Sensoren & Entitäten](Sensors-and-Entities-DE) decken nur die Kurzreferenz ab. Diese Seite erklärt, *warum* an einem bestimmten Tag ein bestimmter Modus gewählt wurde.

## Die Tages-Basis-Entscheidung

`engine.determine_evcc_mode(available_kwh, min_kwh, target_kwh)` ist ein reiner Vergleich:

- `available_kwh >= target_kwh` → **`pv`** — der Akku deckt bereits den Rest von heute plus den typischen Bedarf von morgen, reine Solarladung, keine Eile.
- `available_kwh < min(min_kwh, target_kwh)` → **`now`** — das ist nicht der Fall, erzwingt volles Netzladen.

`available_kwh` ist einfach aktueller SoC × nutzbare Akkukapazität.

Das war früher eine dreistufige Entscheidung mit einer eigenen `minpv`-Zwischenstufe, gesteuert über einen rollierenden 1-2-Tage-Puffer (Vergleich gegen morgen UND übermorgen). Ein Produktionsvorfall zeigte, warum das problematisch war: es erzwang vorsorgliches nächtliches Netzladen für einen Fehlbetrag, der ausschließlich gegen die Übermorgen-Prognose bestand, obwohl der Bedarf von morgen selbst schon gedeckt war — und diese zweite Prognose wird ohnehin mit frischeren, genaueren Daten neu bewertet, sobald der Tag wirklich ansteht, wodurch die frühe Reaktion meist verschwendeter Netzstrom war. Das Puffer-Fenster (`EVCC_MODE_TARGET_DAYS`) wurde von 2 auf 1 reduziert, wodurch `min_kwh` und `target_kwh` genau dasselbe Ein-Tages-Fenster abdecken und zusammenfallen — die Entscheidung reduziert sich auf die zweiwertige Wahl oben. `minpv` als Modus, der an evcc geschrieben wird, gibt es weiterhin — nur eben aus anderer Quelle: der Echtzeit-PV-Überschuss-Übersteuerung unten, der wöchentlichen Vollladung, oder einem aktiven [Ladeplan](#ladeplan).

## Den Bedarf aufbauen: `min_kwh` / `target_kwh`

Beide werden aus demselben Wochentags-Nutzungsprofil gebildet (ein recency-gewichtetes gleitendes Fenster über die letzten 8 beobachteten Tage je Wochentag, aus dem Live-SoC-Ratchet — siehe [Sensoren & Entitäten](Sensors-and-Entities-DE)):

```
roh        = rest_heute + profil[morgen]
min_kwh    = roh * (1 + puffer_pct / 100)
target_kwh = roh * (1 + puffer_pct / 100)   # identisch zu min_kwh, siehe oben
```

`rest_heute` ist der heutige Rest-Eigenbedarf — der Wochentags-Schnitt, proportional zum bereits vergangenen Tagesanteil heruntergerechnet (`remaining_today_kwh()`), minus dem heute schon Verbrauchten, minus dem heute noch prognostizierten PV-Überschuss (`pv_forecast_today_remaining_entity`, netto nach dem Rest-Eigenbedarf des Hauses, falls `home_consumption_entity` konfiguriert ist).

### Die PV-Überschuss-Anrechnung

Das ist der Teil, der uns in der Produktion überrascht hat, damals als das Puffer-Fenster noch 2 Tage war: die heutige PV-Prognose gleicht nicht nur den *heutigen* Bedarf aus — jeder Überschuss darüber hinaus reduziert zusätzlich den Bedarf von morgen, weil dieser Überschuss (sobald er durch eine normale `pv`-Ladung tatsächlich eingefangen wird) auch den Akkustand für morgen anhebt. Der Mechanismus selbst ist durch die Puffer-Fenster-Reduzierung unverändert — er rechnet jetzt nur noch enger gefasst, ausschließlich gegen morgen an:

```
pv_ueberschuss_nach_heute = max(0, pv_fuer_auto - rest_heute_roh)
roh = max(0, (rest_heute + profil[morgen]) - pv_ueberschuss_nach_heute)
```

**Der Vorfall, der das motivierte (24.09.2026, Puffer-Fenster damals noch 2 Tage):** Donnerstag, 06:00 Uhr, `available_kwh = 21,5`, Puffer 30 %. Wochentags-Profil: Freitag (morgen) 9,75 kWh, Samstag (übermorgen) 16,5 kWh — ein großer Wochenendausflugs-Tag. Der heutige Eigenbedarf war durch die heutige Prognose schon komplett gedeckt, und es blieben noch `32,5 kWh` PV für heute übrig.

Ohne die Anrechnung: `target_raw = 9,75 + 16,5 = 26,25` → `target_kwh = 34,1`. `available_kwh (21,5) < target_kwh (34,1)` → **`minpv`**, lädt um 6 Uhr aus dem Netz, obwohl es ein sonniger Tag ist.

Mit der Anrechnung: der übrige Überschuss `28,8 kWh` (32,5 minus dem kleinen heutigen Restbedarf) deckt das komplette `26,25 kWh`-Fenster locker ab → `target_raw = 0` → **`pv`**. Das Auto wartet wie intuitiv erwartet auf Sonne.

**Der zweite Vorfall, später am selben Tag, der zur Reduzierung des Puffers auf 1 Tag führte:** selbst mit behobener Anrechnung lud das Auto an einem anderen Abend trotzdem wieder aus dem Netz durch — diesmal weil die Prognose knapp nicht reichte (32,5 kWh prognostiziert gegen ein 34,12-kWh-Zwei-Tage-Ziel), obwohl der Bedarf von morgen selbst (12,68 kWh) für sich genommen bereits komfortabel gedeckt war. Der Fehlbetrag bestand rein gegen die Übermorgen-Schätzung. Da dieser Tag eine frischere, genauere Prognose bekommt, sobald er wirklich ansteht, tauschte das vorsorgliche Laden einen ganzen Tag zu früh eine kleine, noch unsichere Lücke gegen echten, sofortigen Netzverbrauch — kein guter Tausch. Daher die oben beschriebene Reduzierung des Puffer-Fensters.

**Ein aktuelles, einfaches Beispiel:** Nutzungsprofil sagt 8 kWh/Tag, Puffer 20 %, 45 kWh nutzbar, 40 % SoC (18 kWh) verfügbar. Benötigt = 8 × 1,2 = 9,6 kWh → 18 kWh decken das bereits, evcc bekommt also `pv`.

Das Attribut `pv_ueberschuss_puffer_kwh` am `evcc_mode_control`-Sensor zeigt genau, wie viel Überschuss so angerechnet wurde — damit lässt sich dieser Mechanismus an jedem Morgen live nachvollziehen.

## Die Echtzeit-Ebene: kleinen Überschuss einfangen

Die Tages-Basis-Entscheidung oben wird etwa minütlich neu berechnet — bewusst träge, Tages-Ebene. Darüber liegt eine schnellere Ebene, die auf den AKTUELLEN PV-Überschuss reagiert (Site-PV minus Netzeinspeisung) und `pv` in Echtzeit auf `minpv` hochstufen kann (niemals umgekehrt):

- Überschuss unter `wallbox_min_power_w` (Standard 1380 W = 6 A × 230 V), aber noch positiv → im reinen `pv`-Modus würde die Wallbox gar nichts ziehen (ein Ladegerät kann nicht unterhalb seines Mindeststroms modulieren), der Überschuss ginge also einfach in die Einspeisung. Die Übersteuerung hebt auf `minpv` an, damit er genutzt wird, ergänzt um einen kleinen Netz-Zuschuss bis zur Mindestleistung.
- Eine 100-W-Hysterese verhindert Flattern, sobald `minpv` aktiv ist: Rücksprung auf `pv` erst, wenn der Überschuss die Schwelle um diese Marge übersteigt.

### Die wirtschaftliche Kappung

Mit überwiegendem Netz-Zuschuss einen kleinen Sonnen-Tropfen einzufangen, ist nicht automatisch ein gutes Geschäft: auch PV-Strom fürs Laden ist nicht kostenlos — jede nicht eingespeiste kWh kostet die entgangene Einspeisevergütung. `evcc_realtime_override_min_solar_share` (ein Prozentsatz, standardmäßig aus) gattert die Hochstufung: sie passiert nur, wenn der resultierende Mischpreis mindestens diesen Solaranteil bedeutet.

```
mischpreis = (überschuss_w × einspeiseverg. + netzanteil_w × netzpreis) / wallbox_min_power_w
```

Die passende Preis-Obergrenze für den konfigurierten Anteil wird **bei jedem Zyklus frisch** aus evccs eigenen Live-Tarifen (`tariffFeedIn`/`tariffGrid`) berechnet, nicht als fester Wert gespeichert — bleibt also automatisch korrekt, wenn sich der Tarif ändert. Ein sinnvoller Startwert ist 50 % (genau die Mitte zwischen Einspeisevergütung und Netzpreis): `obergrenze = (einspeiseverg. + netzpreis) / 2`. Der Analyse-Tab im Panel zeigt das live als Karte „Wirtschaftlichkeit Netz-Zuschuss" (siehe [Panel-Rundgang](Panel-Tour-DE)).

## Max. Ziel-SoC

Das tägliche, profilbasierte Ziel-SoC, das an evcc geschrieben wird, ist auf einen einstellbaren Prozentwert begrenzt (`evcc_mode_control_target_soc_max`, Standard **80 %**), damit das Auto nicht jeden Tag auf 100 % geladen wird — was nach Aussage vieler Hersteller die Batteriealterung beschleunigt. Die Grenze gilt auch, wenn das Ziel angehoben wird, um echten PV-Überschuss aufzunehmen, der sonst ungenutzt bliebe: es wird bis zur Grenze angehoben statt immer auf 100 %. Die separate, opt-in wöchentliche Vollladung (siehe „Alles, was den profilbasierten Modus übersteuern kann") für den Zellausgleich begrenzt sie bewusst **nicht**, sie erreicht bei Fälligkeit weiterhin echte 100 %. Die aktive Grenze zeigt das Attribut `target_soc_max` des Sensors „evcc Modus-Steuerung"; einstellbar ist sie in der Panel-Karte „Automatische Ladesteuerung" und in den Optionen.

## Reichweite (km) zuerst

Seit 0.99.50 zeigt das Panel die Ladesteuerung **zuerst als Reichweite in km**, SoC und kWh klein als zweite Zeile. Umgerechnet wird nur auf dem Server: `usable_kwh` (die konfigurierte nutzbare Kapazität, dieselbe wie bei `available_kwh`) und ein Verbrauch in kWh/100 km — der Schnitt des Temperaturbands, wenn für das aktuelle Band genug Fahrten vorliegen, sonst der rollierende 30-Tage-Schnitt, sonst der Lebenszeit-Schnitt. Derselbe Verbrauch steckt im Reichweiten-Sensor, in der km-Umrechnung des Ladeplans und im Rückmeldetext („Erreichbar: +90 km (12,5 kWh), fertig ca. 07:20"). Die Attribute stehen bei `evcc_mode_control` in [Sensoren und Entitäten](Sensors-and-Entities-DE) (Vertrag für die Glow-Karte). An evcc geschriebene Werte haben sich nicht geändert; die Slider bleiben SoC.

Ehrliche Grenzen: km ist eine **Schätzung** nach deinem realen Verbrauch im *aktuellen* Temperaturband und kann von der Bordanzeige abweichen; zur Zielzeit kann anderes Wetter (und damit ein anderes Band) herrschen; die Einheit ist immer km (`odo_unit` „mi" betrifft nur die Kilometerstand-Anzeige). Ohne bekannten Verbrauch bleibt es bei % / kWh.

## Speicher-Priorität (separater Mechanismus)

`evcc_battery_priority_enabled` hat nichts mit der Modus-Entscheidung oben zu tun — es geht um evccs eigene `prioritySoc`-Einstellung (wie viel PV-Überschuss der Heimspeicher bekommt, bevor das Fahrzeug etwas abbekommt). Eine fest auf 100 % stehende `prioritySoc` bedeutet, dass der Speicher an jedem PV-Überschuss-Tag immer zuerst komplett volllädt; fährt das Fahrzeug genau dann los, bekommt es praktisch keine Solarladung ab. Aktiviert, senkt ev_assistant `prioritySoc`, während das Fahrzeug angesteckt ist (gibt ihm Vorrang vor dem Speicher), und stellt die eigene Einstellung wieder her, sobald es abgesteckt wird. Das betrifft nur, wie *Lade*-Überschuss verteilt wird — kein Einfluss auf das *Entlade*-Verhalten des Speichers.

## Ladeplan

Eine separate, nach Bedarf nutzbare Ergänzung zu allem oben: setzt evccs eigenen Ladeplan (Zielzeit-Laden) über den Service `set_evcc_charge_plan` (`config_entry_id`, `target_soc`, `target_time` als Unix-Zeitstempel) oder den Abschnitt „Ladeplan" der Panel-Karte „Automatische Ladesteuerung" — „das Auto soll morgen früh um 7 Uhr bei 80 % sein." evcc entscheidet danach selbst, WANN (tarif-/PV-optimiert) geladen wird, um diese Deadline zu erreichen — derselbe Mechanismus wie evccs eigener Ladeplan in der Oberfläche. Braucht nur einen konfigurierten `evcc_host`, keine aktivierte `evcc_mode_control_enabled`.

Das löst einen Fall, den die Tages-Basis-Entscheidung oben nicht abdeckt: eine harte Deadline. Die `pv`/`now`-Entscheidung schaut nur auf den typischen Bedarf von morgen, nie auf eine konkrete Uhrzeit.

**Solange ein Plan aktiv ist** (der Sensor `evcc_charge_plan` hat einen Zustand), tritt die automatische Modus-/SoC-Steuerung oben komplett zurück und schreibt nichts — unabhängig davon, ob der Plan über ev_assistant oder direkt in evccs eigener Oberfläche gesetzt wurde, damit sich die beiden Mechanismen nie um den Ladepunkt streiten. Sie greift automatisch wieder, sobald der Plan gelöscht wird (Service `clear_evcc_charge_plan`, oder der Panel-Button „Plan löschen"), oder sobald evccs eigener Plan von selbst abläuft.

## Alles, was den profilbasierten Modus übersteuern kann

In ungefährer Prioritätsreihenfolge:

1. **Urlaub** (`urlaub_entity` aktiv) — die komplette Steuerung pausiert, es wird nichts geschrieben.
2. **Wöchentliche Vollladung** (`weekly_full_charge_enabled`) — sobald sie fällig ist (Intervall seit der letzten Vollladung ≥ 98 % abgelaufen), wird das Ziel-SoC auf **100 %** angehoben; das tägliche maximale Ziel-SoC gilt dafür nicht. Zwei Stufen:
   - **Stufe 1 — fällig:** Ziel 100 %, Modus unverändert (`pv`). Überschuss (Sonne, voller Hausspeicher) geht sofort ins Auto, ohne Netzstrom zu erzwingen. Die Echtzeit-PV-Übersteuerung kann bei wirtschaftlich passendem Netzzuschuss weiterhin `minpv` ergänzen.
   - **Stufe 2 — erzwungen:** `minpv` + 100 %, also Netzstrom erlaubt. Das passiert, wenn die noch kommende PV die Ladung nicht mehr schafft: die PV, die dem Auto bleibt (Heute-Restprognose minus Resthausverbrauch), ist kleiner als der Bedarf bis 100 % × 1,2, oder der Solartag ist vorbei (Prognose ≤ 0,3 kWh) **und** die Prognose für morgen (`pv_forecast_entity`) deckt den Bedarf ebenfalls nicht. So wird im Winter mit kaum PV eine Vollladung trotzdem erreicht. Reicht die PV, wird *nicht* erzwungen, auch nachts nicht: die Ladung darf nachts pausieren und morgens per Überschuss fertig werden (um 0 Uhr springt die Heute-Restprognose auf die Prognose des neuen Tages).
   - Ohne konfigurierte Heute-Restprognose-Entität gilt als Fallback die Nacht, 23 bis 6 Uhr lokal.
   Attribute des `evcc_mode_control`-Sensors: `balancing_faellig` und `balancing_aktiv` (Override wirksam, Ziel 100 % — die Glow-Karte pulsiert ihren Knopf, solange das Auto lädt) sind ab Stufe 1 wahr, `balancing_erzwungen` nur in Stufe 2.
3. **Manueller Modus oder Schreib-Pause** (`set_evcc_manual_mode`, `set_evcc_mode_control_pause`) — das Panel zeigt weiterhin die berechnete Empfehlung, es wird aber nichts an evcc geschrieben, bis das aufgehoben wird.
4. **Aktiver Ladeplan** (`set_evcc_charge_plan`) — die automatische Steuerung tritt komplett zurück; evccs eigene Tarif-/PV-optimierte Planung übernimmt.
5. Die `pv`/`now`-Tages-Basis-Entscheidung + PV-Überschuss-Anrechnung (oben).
6. Die Echtzeit-Übersteuerung + wirtschaftliche Kappung (oben), immer nur `pv` → `minpv`.
7. Die Überschuss-Zielanhebung (`target_soc` → maximales Ziel-SoC, solange echter Überschuss anliegt und der Modus schon `pv` ist). Ihr Zustand wird bis zu 15 Minuten lang gespeichert, damit ein Reload der Integration (z. B. nach Änderung des maximalen Ziel-SoC) oder ein Home-Assistant-Neustart eine laufende PV-Ladung nicht unterbricht; nach längerem Ausfall startet sie wieder "inaktiv".

## Beispiel: Benachrichtigung bei erzwungenem Netzladen

Wenn du auf Solar setzt und diese Funktion aktiviert hast, feuert diese Automatisierung, sobald der berechnete Modus ganz auf `now` fällt — das Nutzungsprofil hat entschieden, dass der aktuelle Akkustand plus erwartete Sonne morgen nicht reicht, also wird Netzladen erzwungen. Die genaue `entity_id` unten hängt vom Gerätenamen deines Fahrzeugs ab.

```yaml
automation:
  - alias: "EV Assistant: erzwungenes Netzladen"
    trigger:
      - platform: state
        entity_id: sensor.dein_fahrzeug_evcc_mode_control
        to: "now"
    action:
      - service: notify.notify
        data:
          title: "E-Auto-Ladung aus dem Netz erzwungen"
          message: >
            evcc-Modus auf "now" gewechselt — {{ state_attr('sensor.dein_fahrzeug_evcc_mode_control', 'rest_heute_kwh') }} kWh heute noch benötigt, nicht genug Solar/Speicher, um das zu decken.
```
