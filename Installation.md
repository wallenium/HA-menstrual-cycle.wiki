# Installation

This guide covers HACS installation, manual installation, resource registration, cache clearing, restarts, and the most common first-run problems. Card examples assume a profile named *Anna*, whose main sensor is `sensor.menstruation_anna` (the entity ID follows the profile name; check yours under **Settings → Devices & Services → Entities**).

## Install with HACS

### Step 1 - Add the repository
1. Open **HACS**.
2. Add a custom repository: `git: /wallenium/HA-menstrual-cycle`.
3. Category: **Integration**.

### Step 2 - Install the integration
1. Search for **Menstruation Cycle**.
2. Install it.
3. Restart Home Assistant when prompted.

### Step 3 - Add the integration in Home Assistant
1. Open **Settings → Devices & Services**.
2. Click **Add Integration**.
3. Search for **Menstruation Cycle**.
4. Create the first profile with a friendly name and icon.

### Step 4 - Add a dashboard card or switch on the Cycle Dashboard
After the restart, the integration registers its card resources automatically (see [Resource registration](#resource-registration)). You have two options, which can be combined:

**A. Add a card.** In the dashboard editor choose **Add card** and pick one of the Menstruation cards (the dialog shows a live preview), or add one manually:

```yaml
type: custom:menstruation-gauge-card
entity: sensor.menstruation_anna
title: Cycle Overview
show_editor: true
show_fertile_period: true
calendar_edit_enabled: true
```

**B. Switch on the Cycle Dashboard.** It is an optional page in the sidebar with all cards ready-made and is **off by default**: open **Settings → Devices & Services → Menstruation Cycle → Configure** and enable **Show Cycle Dashboard in sidebar**. See [Dashboard Panel](Dashboard-Panel).

### Step 5 - Add the daily refresh automation
Import or recreate [`/examples/daily_recalculate_days_until_next_start.yaml`](https://github.com/wallenium/HA-menstrual-cycle/blob/main/examples/daily_recalculate_days_until_next_start.yaml) so date-based values such as `days_until_next_start` stay current.

```yaml
alias: Menstruation Cycle - Daily Recalculate days_until_next_start
trigger:
  - platform: time
    at: "00:00:05"
action:
  - service: menstruation_cycle.refresh_cycle_model
    data: {}
```

## Manual installation (without HACS)

1. Copy the folder `custom_components/menstruation_cycle` of the repository to `/config/custom_components/menstruation_cycle`.
2. Restart Home Assistant.
3. Add the integration under **Settings → Devices & Services**.
4. Add one profile per tracked person.
5. Add cards to your dashboard or switch on the Cycle Dashboard (see step 4 above).

## Resource registration

The integration registers its JavaScript files itself as dashboard resources (type *JavaScript module*, URL `/menstruation_cycle/<file>?v=<version>`), for HACS and for manual installs alike. Nothing to do if your dashboards are in the default **storage mode**. The sidebar dashboard loads its own file and needs no resource.

Only if you manage resources in YAML (`lovelace: mode: yaml`) must you add them yourself, with the type `module`:

| Resource | Purpose |
| --- | --- |
| `/menstruation_cycle/menstruation-i18n.js` | Translations (shared) |
| `/menstruation_cycle/menstruation-functions.js` | Shared helpers |
| `/menstruation_cycle/menstruation-gauge-card.js` | Gauge card |
| `/menstruation_cycle/menstruation-cycle-card-compact.js` | Status badge card |
| `/menstruation_cycle/menstruation-cycle-compact-status-card.js` | Compact status card |
| `/menstruation_cycle/menstruation-cycle-history-card-row.js` | History row card |
| `/menstruation_cycle/menstruation-cycle-heatmap-card.js` | Heatmap card |
| `/menstruation_cycle/menstruation-calendar-card.js` | Calendar card |
| `/menstruation_cycle/menstruation-countdown-timer.js` | Countdown timer card |
| `/menstruation_cycle/menstruation-product-inventory-card.js` | Product inventory card |
| `/menstruation_cycle/menstruation-statistics-card.js` | Statistics card |
| `/menstruation_cycle/menstruation-support-card.js` | Support card |
| `/menstruation_cycle/menstruation-pill-card.js` | Pill pack card |

## Screenshots and visual references

### Main dashboard example
<img width="1016" height="431" alt="HA Menstruation Cycle dashboard" src="https://github.com/user-attachments/assets/6c516de7-4b1e-4c1c-aa3d-2e9d753a8987" />

### Heatmap example
<img width="1000" height="592" alt="Heatmap example" src="https://github.com/user-attachments/assets/9b5759bd-f343-4640-b7cb-f79e4c6b0847" />

### Theme examples
<img width="494" height="779" alt="Light theme example" src="https://github.com/user-attachments/assets/1ab5a772-8bcb-4936-aacf-fe19266a6a31" />
<img width="494" height="779" alt="Dark theme example" src="https://github.com/user-attachments/assets/850b9750-fd2f-48fc-80b7-90cd182b4fe0" />

## Restart procedures

Use a full Home Assistant restart after:
- installing the integration
- copying files manually into `custom_components`
- updating card files manually
- changing dashboard resources

A browser-only refresh is not enough for backend changes.

## Browser cache clearing tips

If cards still show an old frontend after an upgrade:
- refresh the page with cache bypass once
- fully close and reopen the Home Assistant tab
- clear the app or browser cache if you use the HA Companion app
- confirm that the old resource URL is not still registered in dashboard resources

## Common setup issues and solutions

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Integration not listed in HACS | Custom repo not added correctly | Re-add `git: /wallenium/HA-menstrual-cycle` as an Integration repository |
| Cards do not appear | Missing resource registration or stale cache | Restart HA, verify resources, then clear browser cache |
| `Custom element doesn't exist` | Wrong card type or missing JS resource | Confirm the exact `custom:` type and resource URL |
| Services are missing | Integration not loaded yet | Restart HA and verify the integration is configured |
| Sensor stays unavailable | Profile setup incomplete or entity renamed | Reopen the integration and check the created sensor entity IDs (`sensor.menstruation_<name>`) |
| Cards missing with YAML-mode dashboards | The resources are only registered automatically in storage mode | Add all 13 resources listed under [Resource registration](#resource-registration) |
| No "Cycle Dashboard" in the sidebar | The sidebar page is off by default | Enable **Show Cycle Dashboard in sidebar** in the integration options |
| Old card still used after update | Browser cached prior JS bundle | Force reload or clear cache |

## First-run checklist

- [ ] Integration installed
- [ ] Home Assistant restarted
- [ ] Profile created
- [ ] Sensor entity confirmed
- [ ] Daily refresh automation added
- [ ] At least one dashboard card added, or the Cycle Dashboard switched on
- [ ] Cache cleared if the frontend looks outdated
