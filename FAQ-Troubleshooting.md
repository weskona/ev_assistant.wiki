🇬🇧 English · [🇩🇪 Deutsch](FAQ-Troubleshooting-DE)

# FAQ / Troubleshooting

Practical questions that tend to come up once [automatic evcc mode control](Automatic-evcc-Mode-Control) is running. For setup issues, see the README's own [Troubleshooting / FAQ](https://github.com/weskona/ev_assistant#troubleshooting--faq) section first — this page is about *behavior*, not setup.

### "Why is my car charging right now?"

Check the `evcc_mode_control` sensor's state and attributes:

- **State `minpv`**: this mode never pauses — it charges continuously with at least `wallbox_min_power_w`, PV or not, because `available_kwh` is below the comfortable `target_kwh` buffer. Compare `verfuegbare_kwh` against `min_kwh`/`target_kwh` to see why. If PV is low right now, most of the power is coming from the grid — that's expected for this tier, not a bug.
- **State `now`**: `verfuegbare_kwh` is below even `min_kwh` (tomorrow's typical need) — an urgent full grid charge.
- **State `pv` but still drawing some grid power**: that's the [real-time override](Automatic-evcc-Mode-Control#the-real-time-layer-catching-small-surplus) topping up a small solar surplus that's real but below the wallbox's minimum charge power — check `pv_ueberschuss_w` and `pv_override_mischpreis_kwh`.

### "It charged from the grid overnight even though there was plenty of solar forecast for today"

This was a real production incident, fixed in 0.98.6 — see the [PV-surplus carryover](Automatic-evcc-Mode-Control#the-pv-surplus-carryover) section. Make sure `pv_forecast_today_remaining_entity` is actually configured; without it, today's own PV can't offset anything and the buffer is computed from historical averages alone. If it *is* configured, check `pv_ueberschuss_puffer_kwh` on the `evcc_mode_control` sensor — it shows exactly how much surplus was credited that morning.

### "The blended price / mischpreis looks high even though the car is charging from PV"

The `pv_override_mischpreis_kwh`/live "Wirtschaftlichkeit Netz-Zuschuss" scale is computed from the **whole site's** net grid power (`gridPower`), not from the car's own charging session specifically. The car can be getting priority for whatever solar exists while the rest of the house (base load, a home battery also charging) still pushes the site as a whole into net import at that instant. It's a real-time snapshot and will fluctuate with clouds and house load — a momentarily high reading doesn't mean the car stopped using solar.

### "Should I set the economic cap (minimum solar share), and what value?"

It's off by default (any positive surplus below `wallbox_min_power_w` gets topped up with grid power, unconditionally). A reasonable starting point is **50%** — the exact midpoint between your feed-in tariff and grid price. Below that, more than half the top-up would be grid-sourced, at your (usually much higher) grid price. There's no universally "correct" number — it's a trade-off between "never waste a drop of solar" (0%, current default behavior) and "only ever nudge PV-only charging along a little" (a high share, closer to feed-in price). Watch `pv_override_mischpreis_kwh` for a while without a cap set to get a feel for your own typical values before choosing one.

### "evcc's own UI shows `smart` mode, not `pv`/`minpv` — is that a bug?"

No — evcc 0.316.0 renamed `pv` to `smart` and replaced `minpv` with a separate `alwaysCharge` field (`on`/`once`/`off`). ev_assistant translates transparently in both directions: it still *writes* `pv`/`minpv` (evcc maps them automatically), and *reads back* `smart` + `alwaysCharge` and translates it back to `pv`/`minpv` for its own comparisons and the panel display. You'll only ever see `pv`/`minpv`/`now` in ev_assistant's own sensors and panel, regardless of your evcc version's internal naming.

### "The vehicle's own SoC sensor and evcc disagree"

This is almost always a source-freshness issue, not a bug in either system — check whether the vehicle's own telemetry connection (cloud API, OBD dongle, MQTT bridge) is actually online and recently updated. A stale reading on one side (e.g. a WiCAN/MQTT bridge that dropped off after a network blip) will show a frozen value while the other side keeps updating live.

### "Home battery priority is enabled but `prioritySoc` doesn't seem to change"

Check that the vehicle is actually reported as `connected` by evcc's loadpoint — the override only activates while connected, and only if `evcc_battery_priority_enabled` is on. It restores your own previously-observed `prioritySoc` on disconnect rather than a hardcoded value, so if you never had one set before enabling this feature, check `evcc_battery_priority_baseline_soc` in the integration's stored data isn't stuck at an unexpected value from an earlier session.

### "My usage profile reset / looks different after upgrading"

Two changes are relevant here:

- **0.98.2**: the vehicle usage profile no longer falls back to the (less accurate) trip log for a weekday without Live-SoC data yet — a fresh install now genuinely needs ~1-2 weeks to build up a full profile, with no earlier (if inaccurate) fallback in the meantime.
- **0.98.3**: both vehicle and house profiles switched from a lifetime average to an 8-observation sliding window per weekday. Existing installations were migrated automatically (the old lifetime average became a single seed entry, so nobody's profile reset to empty) — but the profile will now adapt to recent behavior changes within weeks rather than taking years to move, which can look like a "different" number than you remembered even though nothing is wrong.
