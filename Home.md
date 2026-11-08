# HA Menstruation Cycle - Documentation Hub

## What is this?

HA Menstruation Cycle is a Home Assistant custom integration with local storage, sensors, services, and Lovelace cards for cycle tracking, visualization, and household support workflows.

It is designed for people who want menstrual-cycle data to stay inside Home Assistant while still getting practical dashboards, reminders, exports, symptom logging, and multi-profile support.

### Highlights

- HACS-ready integration with UI setup
- Multiple profiles in one Home Assistant instance
- An optional, ready-made **Cycle Dashboard** in the sidebar (today actions, forecasts, charts, calendar, supplies, doctor report, own views, Teen design); switch it on in the integration options, see [Dashboard Panel](Dashboard-Panel#switch-it-on)
- Interactive and compact dashboard cards
- Cycle history, predictions, statistics, and heatmap views
- Product usage logging and household inventory workflows
- Export and automation support

## Quick Start

1. Open HACS and add: `git: /wallenium/HA-menstrual-cycle`
2. Search for **menstruation cycle** and install the integration
3. Add a user profile with a friendly name
4. Restart Home Assistant
5. Add a card such as `custom:menstruation-gauge-card` (the "Add card" dialog shows a preview), or switch on the sidebar **Cycle Dashboard**: **Settings → Devices & Services → Menstruation Cycle → Configure → Show Cycle Dashboard in sidebar** (it is off by default)
6. Add the daily refresh automation from [`/examples/daily_recalculate_days_until_next_start.yaml`](https://github.com/wallenium/HA-menstrual-cycle/blob/main/examples/daily_recalculate_days_until_next_start.yaml)

## Documentation Pages

- [Installation Guide](Installation)
- [Dashboard Panel](Dashboard-Panel)
- [Cards & Configuration](Cards-Documentation)
- [Services & Automations](Services-&-Automations)
- [FAQ & Troubleshooting](FAQ-&-Troubleshooting)
- [Developer Guide](Developer-Guide)
- [Translation Guide](Translation-&-l18n)
- [Disclaimer](Disclaimer)

## Repository Structure

```text
HA-menstrual-cycle/
├── .github/workflows/        (hacs, hassfest, lint, real-ha tests)
├── blueprints/automation/menstruation_cycle/   (15 automation blueprints)
├── docs/screenshots/         (README images)
├── examples/                 (daily refresh and dashboard examples)
├── tests/                    (JavaScript and Python tests)
├── tools/real_ha/            (tests against a real Home Assistant, browser check)
├── CHANGELOG.md  LICENSE  README.md  contract.json  hacs.json  ruff.toml
└── custom_components/
    └── menstruation_cycle/
        ├── __init__.py       services, resources, sidebar panel
        ├── config_flow.py    UI setup and options
        ├── const.py  model.py  sensor.py  storage.py  statistics.py
        ├── calendar.py  ical.py  image.py  todo.py  event.py  logbook.py
        ├── backup.py  badges.py  wall_calendar.py  repairs.py  diagnostics.py
        ├── manifest.json  services.yaml  strings.json  icons.json
        ├── translations/     (de, en, es, fr, sv)
        ├── assets/  brand/
        └── www/
            ├── menstruation-cycle-dashboard-panel.js   (sidebar dashboard)
            ├── menstruation-gauge-card.js
            ├── menstruation-cycle-card-compact.js
            ├── menstruation-cycle-compact-status-card.js
            ├── menstruation-cycle-history-card-row.js
            ├── menstruation-cycle-heatmap-card.js
            ├── menstruation-calendar-card.js
            ├── menstruation-countdown-timer.js
            ├── menstruation-product-inventory-card.js
            ├── menstruation-statistics-card.js
            ├── menstruation-pill-card.js
            ├── menstruation-support-card.js
            ├── menstruation-functions.js
            ├── menstruation-i18n.js
            └── translations/ (de, en, es, fr, sv)
```

## Why This Structure?

### `custom_components/menstruation_cycle/manifest.json`
- Required by Home Assistant so the integration domain can load.
- Without `manifest.json`, initialization fails.

### `hacs.json`
- Required for proper HACS detection as a custom integration.
- Without it, HACS cannot reliably classify the repository.

### `__init__.py`, `sensor.py`, `config_flow.py`
- `__init__.py` registers services and static card resources.
- `sensor.py` exposes states and attributes used by cards and automations.
- `config_flow.py` enables UI setup so manual YAML integration setup is not required.

### `storage.py`
- Persists history and settings in `.storage`.
- Without persistent storage, entered data is lost on restart.

### `model.py`
- Keeps cycle calculation logic separated from Home Assistant framework code.
- Improves maintainability and traceability.

### `www/*.js`
- Lovelace cards and the sidebar dashboard are JavaScript resources.
- The integration serves these files under `/menstruation_cycle/...`.

### `services.yaml`
- Documents services in the Home Assistant UI.
- Without it, services still work but are harder to discover.
