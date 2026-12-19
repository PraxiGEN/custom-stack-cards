> 有关中文版本，请参阅 [简体中文](README_CN.md)

# Custom Stack Cards

[![Release](https://img.shields.io/github/v/release/PraxiGEN/custom-stack-cards)](https://github.com/PraxiGEN/custom-stack-cards/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/PraxiGEN/custom-stack-cards/blob/main/LICENSE)
[![Marketplace](https://img.shields.io/badge/Marketplace-Available-blue.svg)](https://www.hacs.xyz/docs/marketplace/)

**Custom Stack Cards** is a custom card library for Home Assistant, providing **Vertical**, **Horizontal**, and **Grid** stack cards. It merges multiple cards into a single `<ha-card>`, automatically removes child card borders and shadows, supports custom styling, and keeps the native UI editor for a cleaner dashboard.

## 🖼️ Preview

<a href="img/AdGuardHome.jpeg"><img src="img/AdGuardHome.jpeg" alt="AdGuardHome preset example" width="420"></a> <a href="img/Portainer.jpeg"><img src="img/Portainer.jpeg" alt="Portainer preset example" width="420"></a>

## ✨ Features

- **Three stack modes**: vertical `custom:vertical-stack-in-card`, horizontal `custom:horizontal-stack-in-card`, grid `custom:grid-stack-in-card`
- **Child card sizing**: control width / height share or track spans per child via `grid_options` (since `v1.1.x`)
- **Custom styles**: `styles.card` supports any CSS property (YAML only, see Notes)
- **Native editor compatible**: keeps the visual editor so child cards can be added and configured in the UI
- **Clean look**: removes default borders, shadows, and backgrounds from child cards
- **Sections view support**: built-in `getGridOptions`, ready for Sections view by default
- **Bilingual UI**: card picker names and empty-state hints follow the Home Assistant language (Chinese / English)

## 📦 Installation

### Via HACS (Recommended)

The card is available in the HACS default marketplace; click the button below to open it directly, or search for it manually:

[![Open your Home Assistant instance and open Custom Stack Cards inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=PraxiGEN&repository=custom-stack-cards&category=plugin)

Manual steps: Open Home Assistant → **HACS** → search **Custom Stack Cards** → click **Download**.

### Manual Installation

1. Download `custom-stack-cards.js` from [Release](https://github.com/PraxiGEN/custom-stack-cards/releases), or use the latest build output.
2. Copy the file to the `www/` folder under your Home Assistant configuration directory (`<config>`); create it first if it does not exist.
3. [Add the resource](https://my.home-assistant.io/redirect/lovelace_resources/): go to **Settings → Dashboards → ⋮ → Resources**, click **+ Add Resource**, set URL to `/local/custom-stack-cards.js?v=1.1.4` and resource type to **JavaScript Module**.
4. Refresh the browser cache; if it still does not take effect, restart Home Assistant.

### Adding a Card

Add a card in your Lovelace dashboard and choose **Vertical Stack In Card** / **Horizontal Stack In Card** / **Grid Stack In Card** (`custom:vertical-stack-in-card`, `custom:horizontal-stack-in-card`, `custom:grid-stack-in-card`), then add child cards via the editor.

## ⚙️ Configuration

```yaml
type: custom:vertical-stack-in-card
title: Living Room
cards:
  - type: sensor
    entity: sensor.temperature
  - type: sensor
    entity: sensor.humidity
```

| Option | Type | Applies to | Description |
| --- | --- | --- | --- |
| `type` | string | All | `custom:vertical-stack-in-card`, `custom:horizontal-stack-in-card`, or `custom:grid-stack-in-card` |
| `title` | string | All | Card title (optional) |
| `cards` | array | All | List of child cards (required) |
| `columns` | number | Grid only | Number of grid tracks, default `1`; a child's span cannot exceed this value |
| `square` | boolean | Grid only | Equal row height (`grid-auto-rows: 1fr`) |
| `grid_options` | object | All | Grid sizing declaration of the parent card itself, supports `rows` (e.g. `rows: 4`) |
| `styles` | object | All | Custom styles; only `styles.card` takes effect; underscores in keys convert to hyphens; YAML only |

## 📐 Child Card Sizing

> Available since `v1.1.x`. Inspired by [`nested-lovelace-card`](https://github.com/Liquidmasl/nested-lovelace-card#child-card-sizing-with-grid_options).

Add `grid_options` to the **child card's own config** to control the width, height, or track span of that child inside the stack. The field names mirror Home Assistant's Sections view `grid_options`, but the meaning of `columns` / `rows` depends on the stack mode:

| Mode | Child `grid_options` | Effect |
| --- | --- | --- |
| Vertical | `rows` | Minimum height of `rows` rows (row height `--row-height` defaults to 56 px, row gap `--row-gap` defaults to 8 px); content height if unset |
| Horizontal | `columns` | 1–12; takes the corresponding share of 12 widths (column gaps deducted); unset children split remaining width equally |
| Grid | `columns` / `rows` | Track spans (`grid-column: span N` / `grid-row: span N`), default `1`; `columns` is capped by the parent's `columns` track count |

> In vertical mode, a child's `rows` only sets a minimum height and does not stretch proportionally; the parent defaults to a minimum height equal to the sum of child `rows`, and you can also set `grid_options.rows` on the **parent** card to fix the whole card's height.

### Vertical stack — `rows`

```yaml
type: custom:vertical-stack-in-card
cards:
  - type: entities
    entities: [...]
    grid_options:
      rows: 2        # takes at least two rows of height
  - type: gauge
    entity: sensor.temperature
    grid_options:
      rows: 1
```

### Horizontal stack — `columns`

```yaml
type: custom:horizontal-stack-in-card
cards:
  - type: weather-forecast
    entity: weather.home
    grid_options:
      columns: 8     # 8 of 12 width units (2/3)
  - type: custom:mini-graph-card
    # no columns → shares remaining width equally with other unset children
```

### Grid stack — `columns` / `rows`

```yaml
type: custom:grid-stack-in-card
columns: 12          # number of grid tracks (default 1)
square: true         # optional: equal row height
cards:
  - type: entities
    entities: [...]
    grid_options:
      columns: 6     # spans 6 tracks (half width)
  - type: gauge
    entity: sensor.temperature
    grid_options:
      columns: 6
```

## ⚠️ Notes

- `styles` only applies to the root card, and only `styles.card` is read; use `card_mod` / `uix` for child card styling.
- `styles` is YAML-only and is not preserved in the visual editor.
- In grid mode, a child's `grid_options.columns` larger than the parent's `columns` is clamped to the track count.
- When the stack has no child cards yet, a bilingual empty-state hint is shown; it disappears once child cards are added.

## 🔗 More

- **Original project:** [ofekashery/vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card) — thanks to the original author [ofekasher](https://github.com/ofekasher) for the open-source contribution.
- **Contributing:** Issues and Pull Requests are welcome. Please read [CONTRIBUTING.md](https://github.com/PraxiGEN/.github/blob/main/CONTRIBUTING.md) before contributing.
- **AI Assistance:** Developed with the help of AI coding agents.
- **License:** [MIT](LICENSE).

## ⭐ Support

If it helps you, a Star is welcome — and so is sharing it with someone who needs it.
