# Developer Guide

## Architecture overview

The integration follows a straightforward data flow:

`const.py` → `model.py` → `sensor.py` → Lovelace cards

- `const.py` centralizes domain names, storage keys, service constants, and shared attribute names.
- `model.py` holds the cycle calculation logic and normalized model generation.
- `sensor.py` exposes Home Assistant sensor state and attributes for dashboards and automations.
- `__init__.py` wires the integration together, registers services, serves frontend resources, registers the optional sidebar dashboard and handles setup/teardown.
- `www/*.js` renders the frontend cards and the dashboard panel based on the sensor attributes.
- Besides the sensors the integration provides a calendar (`calendar.py`), a to-do list (`todo.py`), an image (`image.py`) and an event entity (`event.py`).

## File structure and why each file exists

| Path | Purpose |
| --- | --- |
| `custom_components/menstruation_cycle/__init__.py` | Integration setup, service registration, resource registration |
| `custom_components/menstruation_cycle/config_flow.py` | UI-based setup flow |
| `custom_components/menstruation_cycle/const.py` | Shared constants and public contract keys |
| `custom_components/menstruation_cycle/model.py` | Domain logic for cycle calculations |
| `custom_components/menstruation_cycle/sensor.py` | Sensor entity implementation |
| `custom_components/menstruation_cycle/storage.py` | Persistent storage and normalization |
| `custom_components/menstruation_cycle/services.yaml` | Service descriptions for Home Assistant UI |
| `custom_components/menstruation_cycle/statistics.py` | Analytics helpers and doctor-report generation (`generate_doctor_report_html`) |
| `custom_components/menstruation_cycle/wall_calendar.py` | Printable year calendar (`export_wall_calendar`) |
| `custom_components/menstruation_cycle/backup.py` | Full backup and restore |
| `custom_components/menstruation_cycle/badges.py` | Progress badges |
| `custom_components/menstruation_cycle/calendar.py`, `ical.py` | Native calendar entity and the optional calendar feed (ICS) |
| `custom_components/menstruation_cycle/image.py`, `todo.py`, `event.py`, `logbook.py` | Phase image, hospital-bag list, cycle events, logbook entries |
| `custom_components/menstruation_cycle/repairs.py`, `diagnostics.py` | Repair issues and diagnostics |
| `custom_components/menstruation_cycle/www/menstruation-cycle-dashboard-panel.js` | The sidebar dashboard (one large file, loaded by the sidebar panel) |
| `custom_components/menstruation_cycle/www/*.js` | Lovelace custom cards and shared assets |
| `tests/*.js`, `tests/*.py` | Lightweight frontend and backend regression tests |
| `tools/real_ha/` | Tests against a real Home Assistant, the browser check (including accessibility with axe-core) and the screenshot generator |
| `contract.json`, `tools/contract.py` | The public contract (services and fields) that tests compare against |

## Key concepts

### DOMAIN
`DOMAIN = "menstruation_cycle"` is the integration namespace used for:
- config-entry storage in `hass.data`
- service names such as `menstruation_cycle.refresh_cycle_model`
- HTTP paths like `/menstruation_cycle/...`
- dispatcher signals and resource registration keys

### STORAGE_KEY and persistence
`STORAGE_KEY = "menstruation_cycle.history"` is used by `storage.py` for persisted profile data. Stored blocks include:
- `history`
- `period_duration_days`
- `symptom_history`
- `product_usage`
- `pregnancy_data`
- `menarche_data`
- `pre_menarche_data`
- `menopause_data`
- `noncycle_data`
- `cycle_length_override`
- `onboarding_stage`, `visibility_level` (per profile settings)
- `hospital_bag_items`

The saved layout and look of the dashboard live in separate stores (`menstruation_cycle.history.dashboard_prefs`, `.household_inventory`).

### Legacy storage key support
`STORAGE_KEY_LEGACY = "menstruation_gauge.history"` allows migration from the older domain naming. `MenstruationStorage.async_load()` checks the current store first, then the legacy store.

### Services registration
`__init__.py` registers the domain services. Service definitions live in `services.yaml`, but the actual behavior and validation live in Python.

### Lovelace resource serving
`__init__.py` serves the files from `www/` under `/menstruation_cycle/...`, builds versioned URLs from the version in `manifest.json` and registers the card files as Lovelace module resources (for dashboards in storage mode). The dashboard panel is not a resource: the sidebar panel loads it directly. The sidebar panel exists only when the option `dashboard_enabled` ("Show Cycle Dashboard in sidebar") is on; it is off by default.

## Why this structure matters

- `manifest.json` is required so Home Assistant can load the integration at all.
- `hacs.json` makes the repository discoverable and correctly classified in HACS.
- `__init__.py`, `sensor.py`, and `config_flow.py` separate setup, entity exposure, and UI configuration.
- `storage.py` keeps history and related data persistent across restarts.
- `model.py` isolates domain calculations from Home Assistant-specific code.
- `www/*.js` contains the Lovelace resources served under `/menstruation_cycle/...`.
- `services.yaml` documents backend services in the Home Assistant service UI.

## Contributing guidelines

- Keep changes focused and small.
- Preserve backward compatibility where practical, especially for legacy card names and stored data.
- Update README or wiki pages when user-facing behavior changes.
- Prefer extending existing patterns instead of introducing parallel implementations.

## Code style expectations

- Follow existing Python and JavaScript style in nearby files.
- Reuse constants from `const.py` instead of repeating raw strings.
- Keep UI labels and service names aligned with translations and `services.yaml`.
- Avoid changing unrelated formatting while working on a narrow fix.

## How to add a new card

1. Add the new JS file under `custom_components/menstruation_cycle/www/`.
2. Register the custom element and `window.customCards` metadata.
3. Add the file name to the `CARD_FILES` list in `__init__.py` (this serves it and registers the Lovelace resource).
4. Add or update tests in `/tests` for rendering or config behavior.
5. Document the card in [`Cards-Documentation.md`](Cards-Documentation.md).

## How to add a new service

1. Define the service constant in `const.py`.
2. Add the service schema and handler in `__init__.py`.
3. Document it in `services.yaml` so it appears correctly in Home Assistant UI.
4. Add backend tests when the logic is non-trivial.
5. Add usage docs in [`Services-&-Automations.md`](Services-&-Automations.md).

## Testing approach

Current tests are lightweight and close to the changed surface:
- JavaScript card tests can be run directly with `node tests/<file>.test.js`; check the exit code and look for error lines, not only for "ok"
- `tools/real_ha/` runs the integration against a real Home Assistant and drives the cards and the panel in a real browser (`browser_check.py`, `run.sh`, `browser.sh`)
- Backend behavior is covered by targeted Python tests in `/tests`
- For docs-only changes, validate markdown structure, links, and affected examples manually

## Common pitfalls

- Forgetting to register a new frontend resource in `__init__.py`
- Breaking compatibility with the older `menstruation_gauge` naming where migration support still matters
- Updating frontend config options without updating editor UI or docs
- Assuming cache refresh is enough when a backend restart is required
- Adding new service behavior without reflecting it in `services.yaml`

## Future roadmap ideas

- richer symptom overlays in the heatmap
- more clinical export/reporting options
- broader household planning workflows
- additional frontend editors and visualizations
- expanded regression coverage for newer service areas
