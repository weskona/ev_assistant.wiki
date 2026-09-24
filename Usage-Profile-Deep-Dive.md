🇬🇧 English · [🇩🇪 Deutsch](Usage-Profile-Deep-Dive-DE)

🇬🇧 English · [🇩🇪 Deutsch](Usage-Profile-Deep-Dive-DE)

# Usage Profile & Recency-Weighting — Deep Dive

How ev_assistant learns your vehicle's (and optionally your house's) typical daily energy need, and why it now adapts within weeks instead of years. See the README's [Usage profile](https://github.com/weskona/ev_assistant#usage-profile) section for the sensor reference; this page explains the model behind it.

## Two different sources, one purpose

- **`usage_profile()`** — derived from the trip log (`verbrauch_kwh` per trip, or `km × vehicle_avg_consumption` as an estimate). This is what the "Usage Profile" panel card and the `usage_profile`/`usage_profile_tomorrow` sensors show — a simple, driving-only view.
- **`vehicle_discharge_usage_profile()`** — derived from a **live-SoC ratchet** that tracks the vehicle's *total* net discharge (driving **and** standby drain, e.g. climate preconditioning while parked) continuously from every SoC reading. This is the profile that actually feeds [automatic evcc mode control](Automatic-evcc-Mode-Control) — trip-only figures would miss standby drain and short trips whose SoC drop only gets reported later, while parked between them.

Until 24-09-2026, the mode-control profile fell back to the trip-log figure for any weekday the live tracker hadn't observed yet (mainly the first 1-2 weeks after setup). That fallback was removed entirely (0.98.2) rather than fixed, because it didn't exclude vacation days the way the live tracker does, and would have needed its own vacation-correction logic to match — a fresh install now simply treats an unobserved weekday as 0 kWh need until the tracker catches up, which takes about two weeks.

## The sliding window (0.98.3)

Both the vehicle and (optional) house profile used to be a lifetime cumulative average: `total kWh ÷ number of days observed` since setup. That adapts extremely slowly — a genuinely changed usage pattern (new commute, a seasonal shift) barely moves a multi-year average.

The data model is now a **sliding window of the last `USAGE_PROFILE_WINDOW_DAYS` (8) observed calendar days per weekday**:

```
{"0": [{"date": "2026-09-01", "kwh": 5.2}, {"date": "2026-09-08", "kwh": 6.1}, ...],
 "1": [...], ..., "6": [...]}
```

The average shown anywhere (`usage_profile`, `evcc_mode_control`'s buffer calculation, etc.) is simply the mean of whatever's currently in that weekday's list — the list itself is both the sum and the denominator, which is also what makes the vacation correction below trivial. A day that hasn't been observed yet is just absent from its list (not assumed to be 0 kWh), and once the window has 8 entries for a weekday, adding a 9th evicts the oldest — that eviction *is* the recency weighting, nothing more exotic than "keep the most recent N."

**Concretely**: if your commute changes and adds 5 kWh to every Tuesday going forward, the sliding window fully reflects the new normal after 8 Tuesdays (roughly two months). A lifetime average over two years of history would barely have moved by then.

### Nightly rollover fills in the zeros

A day where the vehicle genuinely wasn't used still needs to count as "observed 0 kWh" for that weekday, or the average would be biased upward by only ever recording days with actual discharge. A nightly rollover hook (`_update_vehicle_discharge_profile()`) walks every calendar day since the last rollover and adds a zero-kWh window entry for any day not already covered by a real booking — `append_recent_weekday_day(..., kwh=0.0, ...)` is additive, so if a real booking already exists for that date it's a no-op, not a double-count.

### Vacation exclusion

A day correctly excluded as vacation (`urlaub_entity` active) simply never gets a window entry at all — it's not counted as a "0 kWh day", which would otherwise pull the average down. If the vacation switch was flipped on *after* the trip already started (a documented production incident), the `urlaub_seit` service retroactively removes that day's entry from the window. Because the sliding window stores one aggregated entry per calendar day rather than a log of individual events, this correction works at calendar-day granularity — it removes the whole day's booking, not just the portion after the exact switch-flip timestamp. In practice that's the relevant case anyway ("I forgot to flip vacation mode before I left this morning").

### Outlier damping (unchanged, orthogonal)

`clamp_weekday_contribution()` caps how far a single day's contribution can pull the current window average before it's added — this is unrelated to the window mechanism itself and applies the same way it always has, just against the window's current average instead of a lifetime one.

## Migration

Existing installations weren't reset to empty when this shipped. A one-time, idempotent migration converts each weekday's old lifetime total/count into a single synthetic window entry (dated "yesterday", so it's the first thing evicted once real data starts flowing in) — your existing average carries over as day 1 of the new window instead of disappearing.
