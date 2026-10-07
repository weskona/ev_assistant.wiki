🇬🇧 English · [🇩🇪 Deutsch](Sensors-and-Entities-DE)

# Sensors & Entities

The HA device is named `{Manufacturer} {Model}` (e.g. "VW ID.4"), so entity names appear as `{Device} {Sensor}`.

## External Charging

| Key | Name | Description |
|-----|------|-------------|
| `pending` | External Charge Detection Open | Binary sensor — **on** while ≥ 1 charge awaits confirmation. Attributes: `anzahl_offen` (count), `offene_ladungen` (list). |
| `pending_estimate` | External Charge Pending | Estimated kWh of the oldest pending charge. `unknown` when nothing is pending. |
| `last_kwh` | External Charge kWh (last) | kWh from the receipt for the most recently confirmed charge. |
| `last_cost` | External Charge Cost (last) | Cost of the most recently *confirmed* charge (kWh × price, plus any `start_fee`/`block_fee`/`time_fee`) — not necessarily the chronologically latest one, see `historie` below. Attribute `historie` contains the external-charge history list from the last `HISTORY_MAX_MONATE` months (see [Data Retention](#data-retention)), sorted by actual charge time (`start_ts`, newest first) — independent of confirmation/logging order, so a manually logged or later-confirmed charge still shows up in the right chronological position. |
| `last_price` | External Charge Price (last) | Price per kWh entered for the most recent charge. |
| `last_duration` | External Charge Duration (last) | Duration of the detected session in minutes. |
| `last_charge_power` | External Charge Avg Power (last) | Average charge power (kW) of the most recently confirmed charge, from kWh ÷ duration. Sessions < 5 min or with implausible power (< 1 kW or > 350 kW) return `unknown`. |
| `total_kwh` | External Charge kWh (total) | Running total of all confirmed external-charge kWh (`state_class: total_increasing`). |
| `total_cost` | External Charge Cost (total) | Running total of all confirmed external-charge costs. |
| `count` | External Charge Count | Total number of confirmed external charges. |

## Home Charging

| Key | Name | Description |
|-----|------|-------------|
| `home_kwh` | Home Charging kWh (total) | Total kWh charged at home — full evcc cumulative history. Prefers evcc's own session log aggregated per vehicle (fetched directly from evcc's `/api/sessions`, no separate integration needed), then evcc's site-wide "total charged energy" statistic (only if a wallbox meter is also configured for this vehicle — that statistic isn't per-vehicle), then falls back to the wallbox energy meter delta since ev_assistant setup. `unknown` without a configured meter or evcc host. Attributes: `solaranteil_pct` (kWh-weighted solar share across your home charging sessions), `kosten_gesamt` (summed session cost), `preis_je_kwh` (derived from the two) — sourced either from evcc's own per-session log (if evcc reports an active charge point, step 3) or, without evcc, from the tick-based solar/cost estimate (see [Configuration](Configuration), step 3 "Home Charging") if all four required sensors are configured for it. Also carries the live `evcc_live` attribute (charge power, mode, SoC, tariffs, PV/grid/battery power, session stats — the source for the panel's Overview (Beta) tab), only with evcc. External charges and sessions with no data from either source simply don't contribute — no zeros, no guessing. |
| `home_cost` | Home Charging Cost (total) | Home-charging cost — full evcc cumulative history. Prefers the per-vehicle cost aggregated from evcc's own session log (same source as `home_kwh` above, most accurate — evcc applies the actual per-session tariff), then evcc's site-wide average-price statistic × kWh (same per-vehicle guard as above), then falls back to kWh × home electricity price (kWh-weighted if the price comes from a live entity — a price spike with zero charging during it doesn't skew the average). `unknown` without meter, evcc host, or price. |
| `measured_efficiency` | Charge Efficiency (measured) | Live-calibrated AC→battery efficiency from home sessions. Attributes: `anzahl_sessions` (sample count), `benoetigte_sessions` (threshold: 3), `einzelwerte_prozent` (individual readings), `wird_verwendet` (active), `manueller_wert_prozent` (configured fallback). Diagnostic. |

## Odometer & Driven Kilometres

All odometer sensors are `entity_category: diagnostic`. The period and LTS sensors require the odometer entity to be configured in step 1 and to have Long-Term Statistics recorded in HA.

| Key | Name | Description |
|-----|------|-------------|
| `odo` | Odometer | Mirrors the configured odometer entity onto the EV Assistant device. |
| `odo_day_km` | km driven (today) | Km driven since start of the current calendar day. |
| `odo_week_km` | km driven (week) | Km driven since start of the current ISO week. |
| `odo_month_km` | km driven (month) | Km driven since start of the current calendar month. |
| `odo_year_km` | km driven (year) | Km driven since start of the current calendar year. |
| `odo_avg_day` | Avg km/day | 30-day rolling average of daily km (from LTS sum deltas). |
| `odo_avg_week` | Avg km/week | 30-day rolling average, scaled to per-week. |
| `odo_avg_month` | Avg km/month | 90-day rolling average, scaled to per-month. |
| `odo_avg_year` | Avg km/year | 365-day rolling average, scaled to per-year. |
| `odo_year_projected` | Projected km (calendar year) | Extrapolates km from Jan 1 to the full calendar year. Returns `unknown` until ≥ 7 days into the year. |
| `odo_annual_from_reg` | Projected km/year (since registration) | Annual rate since the first-registration date configured in step 1. |

## Trip Log

| Key | Name | Description |
|-----|------|-------------|
| `trip_pending` | Trip Capture Open | Binary sensor — **on** while ≥ 1 detected trip awaits a start/end location. |
| `trip_pending_estimate` | Trip Pending | Distance (km) of the oldest pending trip. |
| `last_trip_km` | Trip km (last) | Distance of the most recently *confirmed* trip — not necessarily the chronologically latest one, see `fahrtenbuch` below. Attribute `fahrtenbuch` contains the trip history list from the last `FAHRTEN_MAX_MONATE` months (see [Data Retention](#data-retention) — older trips move to an archive, use `export_fahrtenbuch` for the full record), sorted by actual trip time (`start_ts`, newest first) — independent of confirmation order, so a trip whose start time was corrected via `edit_trip` still shows up in the right position. Entries without a directly-reported consumption get their `verbrauch_kwh` estimated from the SoC drop during the trip; if that estimate falls outside a plausible ~8–40 kWh/100 km band (trips under 5 km are exempt), the entry is marked `verbrauch_unsicher: true` — shown with a ⚠️ in the panel — since a vehicle connectivity gap during the trip can freeze the SoC reading and badly skew the estimate. Cleared once a real value is entered via `edit_trip`. |
| `trip_count` | Trip Log Count | Total number of confirmed trips (`state_class: total_increasing`). |
| `total_trip_km` | Trip Log km (total) | Running total of all confirmed trip distances (`state_class: total_increasing`). |
| `trip_avg_consumption` | Trip Log Avg Consumption | Average kWh consumed per trip, across all trips with known consumption (imported directly, or derived from SoC delta for detected trips). `unknown` without any usable data. |

## Cost Comparison

| Key | Name | Description |
|-----|------|-------------|
| `savings` | Savings vs. ICE Vehicle | Estimated savings vs. the combustion reference over km driven since setup. `unknown` until odometer, combustion consumption, and fuel price are all configured. Attributes: `gefahrene_km` (km driven), `heimladen_kosten` (home-charging cost since ev_assistant setup — a separate baseline from the display sensor's full evcc total), `kosten_ev_gesamt` (total EV cost), `kosten_verbrenner_geschaetzt` (estimated combustion cost), `kraftstoffpreis_live` (live/auto fuel price active), `heimstrompreis_live` (live electricity price active). |
| `verbrenner_price_selected` | Fuel Price (Selected) | The raw fuel price currently in effect (Tankerkönig / live entity / fixed value), with a `quelle` attribute naming the active source. Historized via HA Long-Term Statistics. |
| `vehicle_avg_consumption` | Vehicle Avg Consumption | Overall average consumption in kWh/100 km since setup, from the energy balance: total charged kWh (home + external) ÷ km driven. `unknown` without odometer tracking. |
| `range_estimate` | Estimated Range | Current SoC × usable battery capacity ÷ actual consumption (kWh/100 km) — using the current temperature band's average where enough trips exist (see `outside_temp_entity`, step 6), else the rolling 30-day/50 km trip-log average, else the lifetime `vehicle_avg_consumption`. Attributes: `verbrauch_kwh_100km` (consumption figure used), `aussentemperatur`/`temperaturband_aktuell` (current temperature and its band, if `outside_temp_entity` is configured), `verbrauch_nach_temperatur` (full per-band breakdown). `unknown` without SoC or any consumption data. |
| `battery_capacity` | Battery Capacity (Measured) | Rolling average of implied battery capacity from your own charging history: external charges with a SoC swing ≥20 percentage points (kWh from the receipt ÷ SoC delta), plus home charging sessions once a measured charge efficiency is available (wallbox kWh × efficiency ÷ SoC delta). The absolute value typically runs *above* the real usable capacity — charging losses aren't modeled, there's no independent second measurement to calibrate them out (unlike home-charging AC efficiency). Track the value over months/years for battery aging — a decline is the actual signal, not the single current number. `unknown` with fewer than 2 qualifying sessions. |
| `equivalent_full_cycles` | Equivalent Full Cycles | Total SoC throughput (discharge from the trip log + charge from external and home charging sessions) expressed as full 0%→100%→0% cycles — the complement to `battery_capacity`, since real battery warranties are usually specified in both cycles and years. `state_class: total` (can decrease if a trip/charge is later deleted). |
| `charging_location_breakdown` | Charging Location Breakdown | "Where does your charging come from" — state is home's share of total kWh. Attributes: `heim`/`fremd`, each with `kwh`, `kosten`, `kwh_anteil_pct`, `kosten_anteil_pct`, `preis_je_kwh` (only present once that location has a known, non-zero value); `heim` additionally gets `solar_pct` if evcc provides it (see `home_kwh` above). Top-level `eur_je_100km` is the vehicle-wide total cost ÷ km driven — deliberately **not** split per location, since you drive on a mix of both and kilometers can't be attributed to one charging source. Also top-level `gesamt_autarkie_pct` (only with at least some known charging, home or external): the solar share of *all* energy charged into the vehicle, home + external combined — external charging always counts as 0% solar (unknown power mix at a public charger, same reasoning as `solar_pct` above only applying to `heim`). Also `ac_dc` (only present with at least one classifiable external charge): `ac`/`dc` sub-breakdown of *external* charging only (home charging is practically always AC by construction), each with the same `kwh`/`kosten`/`anzahl`/`kwh_anteil_pct`/`kosten_anteil_pct`/`preis_je_kwh` shape — see `ac_charging_kwh`/`dc_charging_kwh` below for the classification method. Also `anbieter` (only present with at least one external charge): breakdown by charging network/operator name (e.g. "EnBW", "Ionity" — *where* you charged, as opposed to `ladekarten`/`karte_id` below, which is *what you paid with*), same `kwh`/`kosten`/`anzahl`/shares/`preis_je_kwh` shape, matched case-insensitively (e.g. "EnBW"/"enbw" merge into one bucket, using the most recently used spelling) and grouped under "Unbekannt" for charges without a provider noted rather than dropping them. Ladekarten base fees are **not** split across providers here, for the same reason they're excluded from `fremd` above. `bekannte_anbieter`: the distinct provider names used so far, most-recently-used first — feeds the suggestion list in the panel's provider input. Pure consolidation of numbers computed elsewhere — no new pricing/PV logic. `unknown` without any known charging at all. |
| `ac_charging_kwh` / `dc_charging_kwh` | External Charging AC/DC | kWh of external charging classified as AC/DC, derived from average power per charge (kWh ÷ duration) against a 22 kW threshold — there's no direct AC/DC signal anywhere in the data, 3-phase AC charging realistically can't exceed that. Charges missing kWh or duration (e.g. a fully manual entry without an end time) are excluded rather than guessed. `state_class: total` (can decrease if a charge is later edited/deleted). Attributes: `kosten`, `anzahl`, `kwh_anteil_pct`, `kosten_anteil_pct`, `preis_je_kwh` — same detail as the `ac`/`dc` sub-breakdown on `charging_location_breakdown` above, kept here too for direct dashboard/automation use without an attribute template. `unknown` without any classifiable charge in that category. |
| `co2_savings` | CO2 Savings vs. ICE Vehicle | Estimated CO2 saved vs. the combustion reference over km driven since setup: (combustion fuel use × its CO2 factor) − (EV kWh used × `co2_per_kwh_g`). Same energy balance as `vehicle_avg_consumption`. `unknown` until odometer and combustion consumption are configured. Attributes: `co2_ev_kg`, `co2_verbrenner_kg`, `co2_ersparnis_kg`. |
| `home_vs_external_price` | External vs. Home Charging Price Difference | Weighted average price paid for external charging minus the home electricity price (both €/kWh, since setup). Positive means external charging cost more per kWh — the usual case. `unknown` without a home electricity price or before any external charge is confirmed. Attributes: `heimladen_preis_kwh`, `fremdladen_preis_kwh`, `differenz_kwh`. |
| `cost_day` / `cost_week` / `cost_month` / `cost_year` | Cost (Today/Week/Month/Year) | Combined home + external charging cost within the current calendar period, same rollover pattern as the driven-km period sensors below. `unknown` before the period's baseline is established (right after setup); clamped to 0 rather than going negative if the total dips below the period baseline (e.g. the home-cost estimate's weighted-average price ticking down as a cheaper session is folded in). Attribute `differenz_vorperiode`: the just-completed period's total cost, once a rollover has actually happened (e.g. last month's full cost, visible starting this month) — missing on the first period after setup/upgrade, never guessed. The external part is filtered live from the charge history by **charge time** (not by entry time), so a charge entered retroactively for an earlier month counts in *that* month's period, not today's (since 0.99.30). |
| `kwh_day` / `kwh_week` / `kwh_month` / `kwh_year` | kWh (Today/Week/Month/Year) | Same period pattern as `cost_day`/etc., for combined home + external kWh instead of cost. Same `differenz_vorperiode` attribute (kWh instead of EUR). The external part is filtered live from the charge history by **charge time** (not by entry time), so a charge entered retroactively for an earlier month counts in *that* month's period, not today's (since 0.99.30). |
| `erstzulassung` | First Registration | First-registration date from step 1, exposed as a `date`-typed sensor. Diagnostic. |

## Leasing Mileage Budget

Purely additive — configure step 7 (`leasing_inkl_km` and `leasing_end_datum` both set) to activate; otherwise this sensor stays `unknown` and the Leasing panel tab shows a setup hint instead of any content.

| Key | Name | Description |
|-----|------|-------------|
| `leasing_km_vor_ruecklauf` | Kilometerbudget vor Rücklauf | How far ahead of (positive) or behind (negative) the straight-line contract plan you are, in km, against the contract's own starting odometer reading (`leasing_start_km`) — deliberately **not** the same "km driven" figure used by the sensors above, which only counts since this integration was set up. Attributes: the raw contract inputs echoed back for display (`vertrag_start_km`, `vertrag_start_datum`, `vertrag_end_datum`, `vertrag_inkl_km`, and `preis_mehr_km`/`preis_minder_km` if configured), `gefahrene_vertrags_km`, `resterlaubte_km` (kilometers still allowed until contract end, regardless of days remaining), `vertrag_tage`/`vergangene_tage`/`verbleibende_tage`, `soll_km_bis_heute` (target-to-date), `status` (`im_budget` / `knapp` / `ueber`, based on the linear projection with a small tolerance), `verbleibendes_tagesbudget_km` (only while contract days remain). Two independent end-of-contract projections, each present only when computable: `linear` (straight-line from the contract start — the stable reference) and `rollierend` (from your last 30 driving days — reacts faster to a recent change in habits), both with `tempo_km_pro_tag`, `erwartete_end_km`, `erwartete_mehr_bzw_minder_km`, and — only if the matching price is configured — `mehrkosten_eur` (overage) or `gutschrift_eur` (underage credit, only ever shown if `leasing_preis_minder_km` is set; most contracts don't refund unused km). |

## Charging Cards

Purely additive and entirely panel-managed (no config-flow step) — see the "Ladekarten tab" section in [Panel Tour](Panel-Tour). Track subscription cards from external-charging providers with a monthly base fee (e.g. an ADAC e-Charge card), independent of individual charges.

| Key | Name | Description |
|-----|------|-------------|
| `ladekarten_kosten` | Ladekarten-Kosten | Sum of all cards' accrued base fees (active days since each card's `start_datum`, capped at `end_datum` if set, ÷ an average 30.44-day month × the fee tier(s) in effect — a deliberate approximation, since real billing happens in monthly jumps, not continuously). `unknown` without any card configured. Attribute `karten`: the full list, each with `id`, `name`, `start_datum`, `end_datum`, `gebuehren` (the list of fee tiers, each `{ab_datum, gebuehr}` — supports a reduced introductory price that later rises to the regular one, see the Services page's `add_ladekarte_preisstufe`), `aktuelle_gebuehr` (the fee in effect right now), and its own accrued `kosten` (correctly split across tiers if the fee changed partway through). This sum automatically flows into `savings`, `vehicle_avg_consumption`-adjacent cost totals (EUR/100km via `charging_location_breakdown`), and the `cost_day`/`cost_week`/`cost_month`/`cost_year` sensors — but deliberately **not** into `charging_location_breakdown`'s `fremd.kosten`/`fremd.preis_je_kwh` or any external charge's own price, since a subscription fee isn't tied to a specific kWh or location. |

## Vehicle Maintenance

Purely additive and entirely panel-managed (no config-flow step) — see the "Wartung tab" section in [Panel Tour](Panel-Tour). Track recurring maintenance items (HU/TÜV, inspection, or freely named) with up to three independent due-date criteria per item — a km interval, a time interval in *months*, and/or a fixed date — whichever comes due first decides the status. Time intervals use real calendar-month arithmetic (e.g. Jan 31 + 1 month → Feb 28/29, 24 months from a given month → the same month 2 years later), not a 30-day approximation.

| Key | Name | Description |
|-----|------|-------------|
| `wartung_faellig` | Wartung fällig | Count of due-soon-or-overdue *active* items (paused items don't count). `unknown` without any item configured. Attribute `punkte`: the full list, each with the item's own fields plus the computed `status` (`ok`/`bald_faellig`/`ueberfaellig`/`unbekannt`), `naechste_quelle` (which criterion is winning), `rest_tage`/`faellig_datum` (from whichever criterion is earliest — the km criterion only contributes a date once your recent driving pace, a rolling 30-day average, is known), and `rest_km` (the km criterion's own remaining distance, kept independent of whether it's the winning criterion — so a time-based item with a km interval too still shows both). `presets`: the built-in starting templates (`tuev`, `inspektion`) offered in the panel's add form — pre-fill only, freely overridable, not manufacturer-specific figures; the add form also shows/hides fields to match the chosen preset (HU/TÜV: fixed date + interval, no km/last-service fields; Inspektion: km interval + interval + last service, no fixed date; no preset: everything). Each item can optionally override the global "due soon" warning window via a per-item reminder (`reminder_tage` internally, entered in months for the time-based side, or directly in km for the km-based side) — falls back to the global default when unset. Marking a HU/TÜV-style item (fixed date *and* a month interval) done automatically advances that fixed date by the interval, counted from the actual completion date — so completing it early pulls the next due date forward too, rather than preserving the original rhythm. |

## Usage Profile

See the "Usage Profile tab" section in [Panel Tour](Panel-Tour) for the underlying idea.

| Key | Name | Description |
|-----|------|-------------|
| `usage_profile` | Usage Profile | Average kWh consumed on today's weekday, from the trip log (`verbrauch_kwh` if known per trip, otherwise its `km` × `vehicle_avg_consumption` as an estimate). Attributes: `montag`…`sonntag` (all 7 weekday averages). `unknown` with less than 7 days of trip-log history (guarantees every weekday has been observed at least once). |
| `usage_profile_tomorrow` | Usage Profile (Needed Tomorrow) | Tomorrow's weekday average plus `usage_profile_buffer_pct` margin — directly comparable to `available_kwh`. Attributes: `wochentag`, `roh_kwh` (unbuffered), `puffer_prozent`, `benoetigt_kwh` (same as the state). |
| `available_kwh` | Available kWh | Current SoC × usable battery capacity. |
| `house_usage_profile` | House Usage Profile | Average house kWh consumption on today's weekday (including optional battery charging, see below), from a cumulative home-consumption meter instead of the trip log. Attributes: `montag`…`sonntag` (only actually-observed weekdays — a never-observed day is missing from the result rather than assumed 0 kWh), `konfiguriert` (whether `home_consumption_entity` is set), `speicher_enthalten` (whether `battery_charge_entity` is set). `unknown` without `home_consumption_entity` or without a single observed day yet. |
| `plug_window` | Plug Time Window | Observation-only diagnostic: average hours per weekday the vehicle is plugged in at the wallbox, sourced from evcc's own loadpoint connection state (not the separate, optional `plug_entity`). Attributes: `montag`…`sonntag` (only actually-observed weekdays), `heute` (today's still-running tally), `tage` (the raw recent-days window per weekday, each entry with `date`, `stunden`, `erster_connect`, `letzter_disconnect`). Doesn't influence charge mode/SoC control. |
| `evcc_mode_control` | evcc Mode Control | Diagnostic sensor for [automatic evcc mode/SoC control](Automatic-evcc-Mode-Control) — the mode (`pv`/`minpv`/`now`) it's currently steering toward (already including the real-time PV surplus override), or `unknown` if that feature is off (default) or the usage profile isn't available yet. Attributes: `min_soc`, `target_soc`, `verfuegbare_kwh`, `min_kwh`, `target_kwh`, `rest_heute_kwh`, `rest_heute_roh_kwh`, `pv_rest_heute_roh_kwh`, `haus_rest_heute_kwh`, `pv_fuer_auto_kwh`, `pv_ueberschuss_puffer_kwh` (today's leftover PV surplus credited against tomorrow's requirement, see [Automatic evcc Mode / SoC Control](Automatic-evcc-Mode-Control)), `zuletzt_geschrieben`, `aktiv`, `min_soc_scope`, `limit_soc_scope`, `balancing_enabled`, `balancing_faellig` (weekly full charge due — interval elapsed, see [Automatic evcc Mode / SoC Control](Automatic-evcc-Mode-Control)), `balancing_aktiv` (actually being forced right now — can be `false` while `balancing_faellig` is `true`, waiting for today's solar day to end first), `naechste_vollladung_faellig_ts`, `pv_override_aktiv`, `pv_ueberschuss_w` (real-time PV surplus override, see [Automatic evcc Mode / SoC Control](Automatic-evcc-Mode-Control)), `wallbox_min_power_w` (the configured floor the override reacts to, always present, unlike the two below), `pv_override_mischpreis_kwh` (the blended EUR/kWh cost of that override's grid top-up, only set while a `minpv` candidate is present, see the economic-cap paragraph on [Automatic evcc Mode / SoC Control](Automatic-evcc-Mode-Control)), `pv_override_max_mischpreis_kwh` (the price ceiling computed from `evcc_realtime_override_min_solar_share`, `null` if that option isn't configured or tariffs aren't available), `pausiert` (whether the manual write-back pause, `set_evcc_mode_control_pause` service/panel toggle, is currently on). |
| `evcc_charge_plan` | evcc Charge Plan | Diagnostic sensor mirroring evcc's own charging plan (target-time charging, see [Charge Plan](Automatic-evcc-Mode-Control)) — the target time as its state (`unknown` with no plan set), attributes `target_soc`, `projected_start`, `projected_end`, `aktiv` (evcc is currently charging to fulfil this plan, vs. just having one scheduled for later). Works independently of `evcc_mode_control_enabled` — only needs `evcc_host` configured. |
| `binary_sensor ... Charge Before Solar Recommended` | **On** when `available_kwh` is less than `usage_profile_tomorrow`'s buffered figure — i.e. charging now (e.g. from the grid) is advisable rather than waiting for tomorrow's solar surplus. If `pv_forecast_entity` is configured, tomorrow's forecasted PV yield is added to `available_kwh` before this comparison, so a shortfall the battery alone can't cover may still be fine if enough solar is expected. Attributes: `verfuegbare_kwh`, `benoetigt_morgen_kwh`, `pv_prognose_morgen_kwh` (only present if `pv_forecast_entity` is configured and resolvable). `unknown` under the same conditions as `usage_profile`. |

## Automatic Efficiency Calibration

Configure a **wallbox energy meter** (step 3 — a cumulative kWh counter). For each home-charging session EV Assistant records the wallbox energy drawn and the SoC gained, and computes:

```
efficiency = (soc_gain% × usable_kWh) ÷ wallbox_kWh_delta
```

After 3 valid sessions (≥ 5 pp SoC gain, result in 50–100 % range) it starts averaging the last 10 samples and automatically applies the result — no restart required. The `Charge Efficiency (Measured)` sensor shows the live value and its status.

## Data Retention

Trip log and external-charge entries accumulate for as long as the integration is set up — potentially years for a leasing contract. To keep Home Assistant's storage file and every scan of that data bounded, entries older than `FAHRTEN_MAX_MONATE`/`HISTORY_MAX_MONATE` (both 24 months by default, `const.py`) are moved daily into a separate archive file — **never deleted**. `export_fahrtenbuch` reads the archive together with the current list, so the CSV export always covers everything; re-running `import_fahrtenbuch` also checks the archive, so it won't create duplicates for already-archived trips.

All totals and averages — savings, €/100 km, total kWh/cost, `equivalent_full_cycles`, the AC/DC and provider breakdowns, and the consumption-by-temperature-band/weekday figures — are computed from running lifetime totals, not from the trip/charge lists directly, so archiving never changes any of them. Only the "recent window" you see via the `fahrtenbuch`/`historie` entity attributes and the panel's history views shrinks over time; the full record stays available through `export_fahrtenbuch`.

## Example: pinning a few sensors on a dashboard

The [sidebar panel](Panel-Tour) already covers all of this in far more depth — this is just for pinning a few values onto a dashboard you already have. Replace `your_vehicle` with your device's actual entity_id slug.

```yaml
type: entities
title: EV Assistant
entities:
  - entity: sensor.your_vehicle_available_kwh
  - entity: sensor.your_vehicle_usage_profile_tomorrow
  - entity: binary_sensor.your_vehicle_charge_before_solar_recommended
  - entity: sensor.your_vehicle_evcc_mode_control
```
