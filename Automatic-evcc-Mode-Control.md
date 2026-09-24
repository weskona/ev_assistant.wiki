🇬🇧 English · [🇩🇪 Deutsch](Automatic-evcc-Mode-Control-DE)

# Automatic evcc Mode Control — Deep Dive

This page walks through everything `evcc_mode_control_enabled` actually does, step by step, with a real worked example. See the README's [Automatic evcc Mode / SoC Control](https://github.com/weskona/ev_assistant#automatic-evcc-mode--soc-control) section for the condensed reference; this page is for understanding *why* a particular mode was chosen on a particular day.

## The three tiers

`engine.determine_evcc_mode(available_kwh, min_kwh, target_kwh)` is a pure comparison:

- `available_kwh >= target_kwh` → **`pv`** — comfortable buffer, pure solar charging, no rush.
- `min_kwh <= available_kwh < target_kwh` → **`minpv`** — below the comfortable buffer, charge steadily now (minimum power + whatever solar is available), day or night.
- `available_kwh < min_kwh` → **`now`** — below even tomorrow's need, force full grid charging.

`available_kwh` is simply current SoC × usable battery capacity. The interesting part is how `min_kwh`/`target_kwh` are built.

## Building the buffer: `min_kwh` / `target_kwh`

Both start from the same weekday usage profile (a recency-weighted sliding window over the last 8 observed days per weekday, sourced from the live-SoC discharge tracker — see the README's Usage Profile section):

```
min_raw    = rest_heute + profile[tomorrow]
target_raw = rest_heute + profile[tomorrow] + profile[day_after_tomorrow]   # EVCC_MODE_TARGET_DAYS = 2
min_kwh    = min_raw    * (1 + buffer_pct / 100)
target_kwh = target_raw * (1 + buffer_pct / 100)
```

`rest_heute` is today's own remaining need — the weekday average, tapered down proportional to how much of today has already elapsed (`remaining_today_kwh()`), minus what's already been used today, minus today's forecasted PV surplus (`pv_forecast_today_remaining_entity`, net of the house's own remaining need if `home_consumption_entity` is configured).

The 2-day look-ahead in `target_kwh` exists specifically so that a known high-consumption day *after* tomorrow gets a full day of gentle `minpv` charging as a warning, instead of only being discovered as an emergency `now` once it's "tomorrow" and already too late to charge gently.

### The PV-surplus carryover

Here's the part that surprised us in production: today's PV forecast doesn't only offset *today's* need — any of it left over after that also reduces `min_kwh`/`target_kwh`, because that leftover surplus will (once actually captured by a normal `pv`-mode charge) raise the battery's starting point for tomorrow.

```
pv_ueberschuss_nach_heute = max(0, pv_fuer_auto - rest_heute_roh)
min_raw    = max(0, (rest_heute + profile[tomorrow])                         - pv_ueberschuss_nach_heute)
target_raw = max(0, (rest_heute + profile[tomorrow] + profile[day_after])    - pv_ueberschuss_nach_heute)
```

Without this, a single unusually high-consumption day inside the buffer window could force overnight grid pre-charging hours in advance, even on a day with plenty of solar still to come that would have covered it on its own.

**Worked example (the incident that led to this fix):** Thursday, 06:00, `available_kwh = 21.5`, buffer 30%. Weekday profile: Friday (tomorrow) 9.75 kWh, Saturday (day after) 16.5 kWh — a big weekend-trip day. Today's own need is already fully covered by today's forecast, and there's `32.5 kWh` of solar still forecasted for today beyond that.

Without the carryover: `target_raw = 9.75 + 16.5 = 26.25` → `target_kwh = 34.1`. `available_kwh (21.5) < target_kwh (34.1)` → **`minpv`**, charging from the grid at 6am even though it's a sunny day.

With the carryover: leftover surplus `28.8 kWh` (32.5 minus the tiny bit today still needed) more than covers the whole `26.25 kWh` window → `target_raw = 0` → **`pv`**. The car waits for solar as intuitively expected.

The `evcc_mode_control` sensor's `pv_ueberschuss_puffer_kwh` attribute shows exactly how much surplus was credited this way, so you can see this mechanism working (or not) on any given morning.

## The real-time layer: catching small surplus

The tiers above are recomputed roughly once a minute — intentionally slow, day-scale logic. On top of it, a faster layer reacts to the *current* PV surplus (site PV minus grid export) and can upgrade `pv` → `minpv` in real time (never the other direction):

- Surplus below `wallbox_min_power_w` (default 1380 W = 6 A × 230 V) but still positive → in pure `pv` mode the wallbox wouldn't draw anything at all (an EV charger can't modulate below its minimum current), so the surplus would just be exported. The override upgrades to `minpv` so it gets used, topped up with a bit of grid power to reach the minimum.
- A 100 W hysteresis band prevents flapping once it's in `minpv`: it only drops back to `pv` once surplus clears the threshold by that margin.

### The economic cap

Charging with a mostly-grid top-up to catch a small solar dribble isn't automatically a good deal: solar used for charging isn't free either — every kWh not exported instead forgoes the feed-in tariff. `evcc_realtime_override_min_solar_share` (a percentage, off by default) gates the upgrade: it only happens if the resulting blended price implies at least that much solar share.

```
blended_price = (surplus_w × feed-in tariff + grid_topup_w × grid price) / wallbox_min_power_w
```

The equivalent price ceiling for your configured share is computed **fresh every cycle** from evcc's own live tariffs (`tariffFeedIn`/`tariffGrid`), not stored as a fixed number — so it stays correct automatically if your tariff changes. A sensible starting point is 50% (the exact midpoint between your feed-in tariff and grid price): `ceiling = (feed_in + grid) / 2`. The Analyse panel tab has a "Wirtschaftlichkeit Netz-Zuschuss" card visualizing this live.

## Home battery priority (separate mechanism)

`evcc_battery_priority_enabled` is unrelated to the mode decision above — it's about evcc's own `prioritySoc` setting (how much PV surplus the home battery gets before the vehicle does). A `prioritySoc` fixed at 100% means the battery always fills up completely first on any PV-surplus day; if the vehicle leaves right around when that happens, it gets essentially no solar charge. When enabled, ev_assistant lowers `prioritySoc` while the vehicle is plugged in (giving it priority over the battery) and restores your own setting once it disconnects. This only affects how *charging* surplus is split — it has no effect on the battery's *discharge* behavior.

## Everything that can override the profile-based mode

In priority order, roughly:

1. **Vacation** (`urlaub_entity` active) — the whole control pauses, nothing is written.
2. **Weekly full-charge balancing** (`weekly_full_charge_enabled`, due) — forces `minpv` / target 100%.
3. **A manual mode or the write-back pause** (`set_evcc_manual_mode`, `set_evcc_mode_control_pause`) — the panel keeps showing the computed recommendation, but nothing is written to evcc until it's cleared.
4. **An active charge plan** (`set_evcc_charge_plan`) — the automatic control steps back entirely; evcc's own tariff-/PV-optimized planning takes over.
5. The three-tier decision + PV-surplus carryover (above).
6. The real-time override + economic cap (above), only ever `pv` → `minpv`.
7. The opportunistic surplus target raise (`target_soc` → 100% while real surplus is available and mode is already `pv`).
