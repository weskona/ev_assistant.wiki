🇬🇧 English · [🇩🇪 Deutsch](Panel-Customization-Guide-DE)

# Panel Customization Guide

A practical walkthrough of the Beta Overview tab's card customization — see the README's [Overview (Beta) tab](https://github.com/weskona/ev_assistant#panel--dashboard) section for the one-paragraph summary.

## Opening it

On the **Overview (Beta)** tab, click the gear-icon **"Anpassen"** button next to the pill row at the top. This opens a popup listing every available card for the current [charging mode](https://github.com/weskona/ev_assistant#charging-mode) (Home only / Mixed / Away only) — the set of available cards adapts the same way the tab itself already does (e.g. no wallbox card in Away-only mode).

## What you can change

- **Visibility** — a checkbox per card. Unchecking a card hides it from the tab, but it **stays in this picker list** so you can bring it back later — it isn't deleted, just not currently shown.
- **Order** — drag a card's row up or down (works with both touch and mouse — the implementation uses pointer events rather than native HTML5 drag-and-drop specifically so it behaves identically on a phone). A ghost element follows your finger/cursor while a dashed placeholder shows where it'll land.
- **Size** — each card has a width selector: **1/3, 1/2, 2/3, or full**. This is what lets you put cards side by side instead of always full-width and stacked. On narrow screens (mobile), every size collapses to full width regardless of what you picked — the size choice only matters on wide enough viewports.

## Where it's saved

The layout is stored **server-side** (the `set_panel_layout` service under the hood, persisted on the integration's own storage, exposed as the `panel_layout` attribute on the `count` sensor) — not in browser local storage. Open the panel from your phone, your tablet, or a different browser and you'll see the exact same layout. There's no "reset to default" button; if you want the original arrangement back, re-check/reorder everything to match it manually (or just re-hide/re-show individual cards you changed your mind about).

## Practical layout ideas

- **Compact single-column** (good for a phone-sized always-on dashboard tile): leave every card full width, just reorder so the ones you check most often (e.g. Wallbox status, KPI row) are at the top.
- **Wide desktop pair-up**: put the cost hero card at full width at the top, then set the KPI row and the wallbox status card to 1/2 each so they sit side by side beneath it, followed by the comparison and location-breakdown cards (also 1/2 each) below that.
- **Minimal "just charging status" view**: hide everything except the wallbox status card and the automatic-charging-control card (if you have `evcc_mode_control_enabled` on) — useful for a small always-visible tablet mounted near the front door.

## The bug that made a single hidden card break everything (fixed before release)

Worth knowing if you're digging through history or an old cached panel build: an early version of this feature had a dispatcher function that updated card contents in a fixed order, gated on the *first* card in that order always existing. Hiding that one specific card (or, before the layout was split into fully independent cards, hiding either half of a combined "hero"/"bottom" pair) silently aborted the entire update function partway through — any card listed *after* the hidden one in the internal update order stopped refreshing entirely, which looked exactly like "the card I selected just doesn't show up." This was fixed by guarding every value-setting block individually instead of relying on one shared early-return check. If you ever see a card silently not updating after picking an unusual combination on an old cached JS build, a hard-refresh (clearing the cached panel bundle) is the first thing to try.
