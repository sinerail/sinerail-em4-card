# SineRail EM4-PoE Cockpit

[![GitHub Release](https://img.shields.io/github/v/release/SineRail/sinerail-em4-card?style=flat-square&color=E5B24C)](https://github.com/SineRail/sinerail-em4-card/releases)
[![License: MIT](https://img.shields.io/github/license/SineRail/sinerail-em4-card?style=flat-square)](./LICENSE)
[![Validate HACS](https://img.shields.io/github/actions/workflow/status/SineRail/sinerail-em4-card/validate.yml?style=flat-square&label=HACS%20Validate)](https://github.com/SineRail/sinerail-em4-card/actions/workflows/validate.yml)

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SineRail&repository=sinerail-em4-card&category=plugin)

Official zero-dependency Lovelace card for the **SineRail EM4-PoE** DIN35 3-Phase PoE Smart Energy Meter. Brings the precision power analyzer telemetry cockpit, IEC vector phasor diagram, and 7-point electrical alert center natively into Home Assistant.

> **Using Home Assistant 2026.3+?** Install the official **[SineRail integration](https://github.com/sinerail/sinerail-homeassistant)** instead — it connects directly over local HTTP (no MQTT broker needed) and **bundles this Cockpit card automatically** with zero manual resource setup. Use this standalone `sinerail-em4-card` repository only if you connect via **MQTT Discovery** or run **legacy Home Assistant (< 2026.3)**.

## Preview

| Dark Theme | Light Theme |
| :---: | :---: |
| ![SineRail EM4-PoE Cockpit Dark](./docs/preview-dark.png) | ![SineRail EM4-PoE Cockpit Light](./docs/preview-light.png) |

## Key Features

- **Zero-Config Device Binding**: Pick your SineRail EM4-PoE device from a dropdown in the visual editor. All telemetry, billing, demand, alarm, event, diagnostic, and maintenance entities bind automatically from either the official **Local HTTP** integration or **MQTT Discovery** (resilient to custom channel names, with `[Local HTTP]` / `[MQTT]` source labels).
- **Live Power Oscilloscope**: Real-time rolling power waveform with `Total` (bidirectional Import/Export fill) and `Per-Phase` views, automatic 10-minute History API backfill on load, true elapsed time-span axis ticks (`-10m`, `-5m`, `-60s`, `LIVE`), and a 3-phase load balance bar.
- **IEC Vector Phasor Analyzer**: CCW positive-sequence phasor diagram (`Ua=0°`, `Ub=-120°`, `Uc=+120°`), CW lagging current vectors (`arccos(|PF|)`, automatically flipped 180° during solar export), phase-loss dimming, 3-phase voltage unbalance %, and line-to-line voltages (`UAB` / `UBC` / `UCA`).
- **7-Point Electrical Alert Center**: Built-in `Telemetry | Alerts` header tabs (or `combined` / `alerts_only` layouts) covering all 7 on-board Core-1 monitors (`Grid Outage`, `Phase Loss`, `Voltage Out of Range`, `Unbalance / Neutral High`, `Overload`, `Wiring / Sense Fault`, `Device AFE Fault`), latest `electrical_alarm_event` details, hardware diagnostics, and one-click remote maintenance (`Clear Energy`, `Reset AFE`, `Reboot Meter`).
- **15-Min Demand & Per-Channel Cost**: Displays 15-minute sliding-window demand, today & cycle peak demand (`kW`), per-circuit cycle cost, and a clickable header firmware update pill when HA detects an available EM4-PoE OTA update.
- **Adaptive Light / Dark & Multi-Language**: Automatically follows Home Assistant's Light/Dark theme (`hass.themes.darkMode` + native HA CSS tokens) and interface language (`en` default, `zh-CN`, `zh-TW`, `de`, `fr`, `es`, `ko`, `ja`). Full support for HA `sections` (`getGridOptions`) and `panel` full-width views.

## Official Automation Blueprints

One-click import ready-to-use automations for your SineRail EM4-PoE:

| Blueprint | Purpose | Import |
| --- | --- | --- |
| **Critical Electrical Alerts** | Instant mobile push on grid outage, phase loss, voltage alarm, overload, or wiring/AFE fault | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsinerail%2Fsinerail-em4-card%2Fblob%2Fmain%2Fblueprints%2Fem4_critical_electrical_alerts.yaml) |
| **Solar Surplus Load Control** | Auto-enable EVSE / water heater when solar export exceeds threshold and turn off on grid import | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsinerail%2Fsinerail-em4-card%2Fblob%2Fmain%2Fblueprints%2Fem4_solar_surplus_load_control.yaml) |
| **Monthly Billing Summary** | Scheduled cycle summary notification with import kWh, export/solar, net bill & peak demand | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsinerail%2Fsinerail-em4-card%2Fblob%2Fmain%2Fblueprints%2Fem4_monthly_billing_summary.yaml) |

## Installation

### Method 1: One-Click HACS Install (Recommended)

Click the badge below to open this repository directly in HACS, then select **Download** and reload your browser:

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SineRail&repository=sinerail-em4-card&category=plugin)

### Method 2: HACS Custom Repository (Manual)

1. Open **HACS** in Home Assistant.
2. Click the three-dots menu (**⋮**) in the top-right corner and select **Custom repositories**.
3. Enter `https://github.com/SineRail/sinerail-em4-card` and choose category **Dashboard** (or **Lovelace**).
4. Click **Add**, locate **SineRail EM4-PoE Cockpit**, click **Download**, and refresh your browser.

### Method 3: Manual Installation (`/config/www/`)

1. Download `sinerail-em4-card.js` from the [latest release](https://github.com/SineRail/sinerail-em4-card/releases/latest) and copy it to `/config/www/sinerail-em4-card.js`.
2. Go to **Settings -> Dashboards -> (⋮) Resources -> Add Resource**:
   - **URL**: `/local/sinerail-em4-card.js`
   - **Resource type**: `JavaScript Module`
3. Reload your browser (`Ctrl/Cmd + Shift + R`).

## Configuration

### Visual Editor (Zero YAML)

1. Edit any Home Assistant dashboard and click **+ Add Card**.
2. Search for **SineRail EM4-PoE Cockpit**.
3. Select your meter under **SineRail EM4-PoE Device** (or leave on auto-detect), optionally adjust **Color Theme**, **View Layout**, **Language**, and header/banner toggles, then click **Save**.

### Minimal YAML

```yaml
type: custom:sinerail-em4-card
```

### Full YAML Example

```yaml
type: custom:sinerail-em4-card
device_id: ""               # Optional: leave blank to auto-detect the first SineRail EM4-PoE
title: "Main Panel EM4-PoE" # Optional: custom header title
theme: auto                 # auto | light | dark
view_mode: tabs             # tabs | combined | telemetry_only | energy_only | alerts_only | compact
language: auto              # auto | en | de | fr | es | ko | ja | zh-CN | zh-TW
show_header: true
show_alerts: true
compact: false
# Optional explicit entity overrides (takes priority over auto-discovery):
# entities:
#   p_tot: sensor.sinerail_em4_total_active_power
#   e_imp: sensor.sinerail_em4_total_energy_import
```

### Options Reference

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `device_id` | `string` | Auto | Home Assistant device ID of the target SineRail EM4-PoE meter. |
| `title` | `string` | Device name | Custom card header title. |
| `theme` | `string` | `auto` | Color theme: `auto` (follows HA Light/Dark), `light`, or `dark`. |
| `view_mode` | `string` | `tabs` | Layout mode (alias `view`): `tabs`, `combined`, `telemetry_only` (`telemetry`), `energy_only` (`billing`), `alerts_only` (`alerts`), or `compact`. |
| `language` | `string` | `auto` | UI language: `auto` (follows `hass.language`) or explicit locale code. |
| `show_header` | `boolean` | `true` | Show the top brand header and view switcher. |
| `show_alerts` | `boolean` | `true` | Show the emergency alert banner on the Telemetry view when alarms trigger. |
| `compact` | `boolean` | `false` | Reduce inner padding for compact dashboards or wall tablets. |
| `entities` | `object` | `{}` | Optional map of slot keys (`p_tot`, `u0`..`pf2`, `i3`, `uab`, `alm_outage`, `alarm_event`, etc.) to explicit entity IDs. |

---

Designed for the **SineRail EM4-PoE** DIN35 3-Phase Smart Energy Meter — [https://sinerail.com](https://sinerail.com).
