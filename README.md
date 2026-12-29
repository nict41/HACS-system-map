# System Map Card

[![HACS custom repository](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![Latest release](https://img.shields.io/github/v/release/nict41/HACS-system-map)](https://github.com/nict41/HACS-system-map/releases)
[![Validate](https://github.com/nict41/HACS-system-map/actions/workflows/validate.yml/badge.svg)](https://github.com/nict41/HACS-system-map/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A dashboard card that draws a live map of your Home Assistant server: its
hardware, the add-ons that use it, your network, the ways in from the internet,
and every integration. Anything with a problem is outlined in red.

[![Part of the System Map card: hardware, network services, apps and administration tools in labelled groups, joined by their connections, with a red ring around a broker that has an unavailable entity](https://raw.githubusercontent.com/nict41/HACS-system-map/main/docs/overview.webp)](https://github.com/nict41/HACS-system-map/blob/main/docs/screenshot.png)

*Part of the map, drawn from sample data. Select it to see the whole card, with
the status bar, host statistics and the app and integration grids.*

It builds itself from Home Assistant's own data, so there is nothing to set up
and no extra add-on to install.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Updating and removing](#updating-and-removing)
- [Documentation](#documentation)
- [Support](#support)

## Features

- **Complete**: every add-on and integration appears, grouped into hardware,
  services, network and remote access
- **Shows what depends on what**, such as which add-on owns a USB stick or
  serves a disk
- **Finds problems**: unavailable entities, open repairs and System Health
  issues are marked on whatever is responsible
- **Shows what is public**, with each service's LAN address and outside hostname
- **Status bar and host tiles** for versions, updates, backups, uptime, CPU,
  memory and disk
- **Entity finder** that shows what serves any entity
- **Detail on click**: state, version, ports and live resource use
- **Zoom, pan and keyboard control**, a visual editor, and PNG export

## Requirements

| | Home Assistant OS or Supervised | Container or Core |
|---|---|---|
| Integrations, problems and entity finder | Yes | Yes |
| Host CPU, memory and disk tiles | With [System Monitor](https://www.home-assistant.io/integrations/systemmonitor/) or similar sensors | The same |
| Add-ons, discovered hardware, full status bar | Yes | No, they come from the Supervisor |

**The person viewing the dashboard must be an administrator** to see the parts that
come from the Supervisor, because Home Assistant gives that data only to
administrators. Everyone else sees the card as it is on Container.

Home Assistant now calls add-ons "apps". The card and its options still say
"add-on", so this page does too.

## Installation

### HACS (recommended)

1. In [HACS](https://hacs.xyz/), open the **⋮** menu and choose **Custom repositories**.
2. Add `https://github.com/nict41/HACS-system-map` with type **Dashboard**.
3. Find **System Map Card** in the list and click **Download**.
4. Reload your browser, then add a card to any dashboard with
   `type: custom:system-map-card`.

HACS registers the dashboard resource for you.

### Manual

1. Download `system-map-card.js` from the
   [latest release](https://github.com/nict41/HACS-system-map/releases/latest) into
   `config/www` in your Home Assistant installation.
2. Go to **Settings > Dashboards**, open the **⋮** menu and choose **Resources**.
   Add `/local/system-map-card.js` as a **JavaScript module**.
3. Reload your browser, then add the card as above.

## Configuration

Every option has a sensible default and can be changed in the visual editor
(card **⋮** menu → **Edit**). In YAML:

```yaml
type: custom:system-map-card
title: System Map
graph_height: 600
group_by_area: true
```

<details>
<summary>All options</summary>

| Option | Default | What it does |
| --- | --- | --- |
| `title` | `System Map` | Card heading |
| `graph_height` | `480` | Height of the map area, in pixels |
| `group_services` | `true` | Split the services tier into Apps / Network services / Administration, from each add-on's own manifest |
| `columns` | `6` | Service cards per row (3–12). The canvas widens to suit, so a wide dashboard can use its width |
| `refresh_interval` | `60` | Seconds between background refreshes; `0` disables. Also how long fetched data is reused: reopening the view within this window paints from cache instead of refetching. The &#8635; button always re-checks everything. |
| `hide_inactive` | `false` | Start with stopped/disabled things hidden |
| `tiers` | all four | Which tiers to draw: a list of `hardware`, `services`, `network` and `remote` |
| `show_status_bar` | `true` | The status strip along the top |
| `show_host_stats` | `true` | CPU / RAM / disk tiles |
| `show_sparklines` | `true` | One-hour history behind those tiles |
| `show_legend` | `true` | Colour key over the map |
| `show_entity_finder` | `true` | The entity search box |
| `show_addon_grid` | `true` | Auto-grid of add-ons not pinned to the map |
| `show_integration_grid` | `true` | Auto-grid of every config entry |
| `show_integration_list` | `true` | The scrollable integration chip list |
| `highlight_problems` | `true` | Unavailable-entity / repair-issue rings |
| `show_counts` | `true` | Device and entity counts on nodes |
| `discover_hardware` | `true` | Build the hardware tier from `/hardware/info` |
| `group_by_area` | `false` | Split the integrations grid by area |
| `show_addon_stats` | `true` | Live CPU/RAM in the detail panel |
| `show_addon_logs` | `false` | Log tail in the detail panel (see note below) |
| `scan_service_logs` | `false` | Read every running add-on's log for services it dials |
| `show_debug` | `false` | Evidence panel: what the card saw and concluded |
| `cpu_entity`, `ram_entity`, `disk_entity`, `temperature_entity` | found automatically | Sensors to use for the host tiles, if yours aren't found automatically |

</details>

> [!CAUTION]
> `show_addon_logs` is off by default because add-on logs can contain tokens and
> passwords, which you may not want on a wall tablet.

## Troubleshooting

**Something is missing or in the wrong place.** Turn on **Show the evidence
panel** in the visual editor, under **Live data & joins**. It shows what the card
read for each add-on and what it concluded.
[When the map is missing something](docs/how-it-works.md#when-the-map-is-missing-something)
explains how to read it.

**Add-ons, hardware or the status bar are missing.** These need Home Assistant OS or
a Supervised install, and a user who is an administrator. See
[Requirements](#requirements).

**The CPU, memory or disk tiles are empty.** The card looks for System Monitor's
sensors. If yours have other names, set `cpu_entity`, `ram_entity`, `disk_entity`
and `temperature_entity`.

**The card says "Custom element doesn't exist".** The browser hasn't loaded the file
yet. Reload the page, and if that doesn't help, clear the browser's cache.

## Updating and removing

HACS shows new versions under **Settings**. After an update, reload your browser.

To remove the card, delete it from your dashboards first, then open **System Map Card** in HACS
and choose **⋮ → Remove**.

## Documentation

- [How the map is worked out](docs/how-it-works.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md): development, tests and releases

## Support

Found a bug or have an idea? Open an
[issue](https://github.com/nict41/HACS-system-map/issues). If something is
missing from the map, include what the evidence panel shows for it, after
removing any hostnames or addresses you want to keep private.

## License

[MIT](LICENSE)
