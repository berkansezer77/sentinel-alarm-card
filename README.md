> [!IMPORTANT]
> **This repository is archived.** Since [Sentinel Alarm 1.10.0](https://github.com/berkansezer77/sentinel-alarm/releases/tag/v1.10.0) the card ships inside the integration and loads with it, so there is nothing to install separately.
> If you installed this card from HACS, remove it there and delete any `sentinel-alarm-card` entry under **Settings > Dashboards > Resources**. Your dashboards keep working.

<h1 align="center">Sentinel Alarm Card</h1>
<p align="center">The Lovelace card for <a href="https://github.com/berkansezer77/sentinel-alarm">Sentinel Alarm</a>.<br>
Two faces: a quiet one for every day, and one for the moment the alarm goes off.</p>
<p align="center">
  <a href="https://github.com/hacs/integration"><img src="https://img.shields.io/badge/HACS-Dashboard-41BDF5.svg"></a>
  <img src="https://img.shields.io/badge/license-MIT-green.svg">
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/berkansezer77/sentinel-alarm/main/docs/images/card.gif" width="880">
</p>

## What it shows

- **Room movement timeline** — one lane per room over the last six hours, a tick per
  movement; the rooms that are active right now are picked out
- **Twelve-hour strip** — when the alarm was armed, and when it went off
- **Hold to arm** — nothing arms on a stray tap; with a code set, holding to disarm
  opens a keypad
- **Collapsible** — folds down to a single strip, and remembers your choice
- **A glow that travels the edge** — green while disarmed, red while armed, faster
  while the alarm is going off
- **Your own background image**

The card speaks whatever language the panel is set to.

## Requirements

The [Sentinel Alarm](https://github.com/berkansezer77/sentinel-alarm) integration.
The card reads everything it needs from the alarm entity's attributes — rooms,
sensors, the background image, whether a code is set — so there is nothing to
configure twice.

## Installation

**HACS → ⋮ → Custom repositories**, add this repository under the **Dashboard**
category, then install **Sentinel Alarm Card**. HACS registers the Lovelace resource
for you.

Or copy `sentinel-alarm-card.js` into `config/www/` and add it under
**Settings → Dashboards → Resources** as a JavaScript module.

## Usage

```yaml
type: custom:sentinel-alarm-card
entity: alarm_control_panel.sentinel_alarm
```

`entity` is the only option, and the visual editor fills it in. The background image
is set in the integration's own panel — **Sentinel → settings (gear) → Card** — not
in YAML, so every card picks up the same one.

## Coming from Sentinel Alarm 1.8.0 or earlier

Those versions shipped the card inside the integration and registered the resource
themselves. Before installing this one, delete the old entry under
**Settings → Dashboards → Resources** — with both present the card loads twice and
Lovelace reports *Custom element doesn't exist*.

## License

MIT
