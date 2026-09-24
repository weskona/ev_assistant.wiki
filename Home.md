🇬🇧 English · [🇩🇪 Deutsch](Home-DE)

# EV Assistant Wiki

This wiki complements the [README](https://github.com/weskona/ev_assistant#readme) with deeper walkthroughs and practical troubleshooting. The README remains the authoritative reference for installation, the full configuration-step table, every sensor/service, and the panel tour — start there if you're setting up the integration for the first time.

## Pages

- **[Automatic evcc Mode Control — Deep Dive](Automatic-evcc-Mode-Control)** — how the three-tier `pv`/`minpv`/`now` decision, the day-ahead buffer, the PV-surplus carryover, the real-time override, its economic cap, and the home-battery priority all fit together, with a full worked example.
- **[FAQ / Troubleshooting](FAQ-Troubleshooting)** — answers to the questions that come up most once the automatic evcc control is running, e.g. "why is my car charging right now", "why did it charge overnight instead of waiting for solar", "the mode shows `smart` in evcc, is that a bug".

## Other resources

- [CHANGELOG](https://github.com/weskona/ev_assistant/blob/main/CHANGELOG.md) — what changed in each version.
- [Issues](https://github.com/weskona/ev_assistant/issues) — bug reports and feature requests.
- [README (Deutsch)](https://github.com/weskona/ev_assistant/blob/main/README.de.md) — the German mirror of the main README.
