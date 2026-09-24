🇬🇧 English · [🇩🇪 Deutsch](Home-DE)

# EV Assistant Wiki

This wiki complements the [README](https://github.com/weskona/ev_assistant#readme) with deeper walkthroughs and practical troubleshooting. The README remains the authoritative reference for installation, the full configuration-step table, every sensor/service, and the panel tour — start there if you're setting up the integration for the first time.

## Pages

- **[Automatic evcc Mode Control — Deep Dive](Automatic-evcc-Mode-Control)** — how the three-tier `pv`/`minpv`/`now` decision, the day-ahead buffer, the PV-surplus carryover, the real-time override, its economic cap, and the home-battery priority all fit together, with a full worked example.
- **[External Charge Detection — Deep Dive](External-Charge-Detection-Deep-Dive)** — the exact state machine behind `ChargeDetector`: starting/ending a session, the regen-braking guard, merging a falsely split session, and the plausibility checks.
- **[Usage Profile & Recency-Weighting — Deep Dive](Usage-Profile-Deep-Dive)** — the live-SoC ratchet vs. the trip log, the 8-day sliding window model, vacation exclusion, and the migration for existing installs.
- **[Panel Customization Guide](Panel-Customization-Guide)** — a practical walkthrough of the Beta panel's card selection, drag-and-drop reordering, and sizing.
- **[Architecture & Contributing](Architecture-and-Contributing)** — the module layout, why the engine/coordinator split matters, and a step-by-step guide to adding a new sensor.
- **[FAQ / Troubleshooting](FAQ-Troubleshooting)** — answers to the questions that come up most once the automatic evcc control is running, e.g. "why is my car charging right now", "why did it charge overnight instead of waiting for solar", "the mode shows `smart` in evcc, is that a bug".

## Other resources

- [CHANGELOG](https://github.com/weskona/ev_assistant/blob/main/CHANGELOG.md) — what changed in each version.
- [Issues](https://github.com/weskona/ev_assistant/issues) — bug reports and feature requests.
- [README (Deutsch)](https://github.com/weskona/ev_assistant/blob/main/README.de.md) — the German mirror of the main README.
