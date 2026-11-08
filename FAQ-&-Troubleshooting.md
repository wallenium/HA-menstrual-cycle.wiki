# FAQ & Troubleshooting

## FAQ

### How do I add another person's profile?
Add the integration again or add another profile through the existing integration flow, then place separate cards that point to that profile's sensor entity.

### Can I import my history from another app?
Yes. Use `menstruation_cycle.import_cycle_history` to add start dates without touching existing data (it reads `YYYY-MM-DD` and `DD.MM.YYYY`; slash dates need `date_format`), and `menstruation_cycle.import_symptom_history` for logged symptoms. `set_cycle_history` replaces the whole history instead.

### How do I back up my data?
Use `menstruation_cycle.export_full_backup` for one JSON file with all profiles (restore with `import_full_backup`, administrators only), `export_history` for one profile's cycle starts as CSV or TXT and `export_doctor_report` for an HTML summary. Keep normal Home Assistant backups as well.

### How do I delete all data?
`menstruation_cycle.erase_all_history` (administrators only, explicit `entity_id` and `erase_all: true`) deletes the cycle history, but not logged symptoms, product usage or exported files. To remove everything of a profile, delete the profile and answer the notice under **Settings → Repairs** with "delete everything". States in the recorder leave with the recorder purge.

### Does the integration support multiple profiles?
Yes. Multi-profile use is one of the main design goals. Target automations and cards with the correct `entity_id`.

### HACS or manual installation?
HACS is easier because it handles updates. The integration registers its frontend resources itself in both cases (for dashboards in storage mode); only with YAML-mode dashboards must you add them by hand, see [Installation](Installation#resource-registration).

### Where is data stored?
Cycle history and related data are stored locally in Home Assistant storage via the integration's storage helpers.

### Can I use this for contraception or conception planning?
No. Predictions are approximations and the project is not a medical device.

### Can I log product usage and symptoms?
Yes. Use the countdown timer, statistics flows, or call `menstruation_cycle.log_product_usage` and `menstruation_cycle.add_symptom` directly.

### What about pregnancy, menarche, or menopause states?
The integration includes dedicated services and sensor handling for those lifecycle modes.

## Troubleshooting

### Why are my cards not showing?
Usually one of these is true:
- the JS resource is missing
- the browser is using a stale cached bundle
- the card type is wrong

Check the resource list in [Installation](Installation#resource-registration), then reload the browser cache.

### I cannot find the Cycle Dashboard in the sidebar.
The sidebar page is optional and off by default. Enable **Show Cycle Dashboard in sidebar** under **Settings → Devices & Services → Menstruation Cycle → Configure**. See [Dashboard Panel](Dashboard-Panel#switch-it-on).

### I get `Custom element doesn't exist`.
Verify the card type exactly:
- `custom:menstruation-gauge-card`
- `custom:menstruation-cycle-card`
- `custom:menstruation-cycle-compact-status`
- `custom:menstruation-calendar-card`
- `custom:menstruation-cycle-history-card-row`
- `custom:menstruation-cycle-heatmap-card`
- `custom:menstruation-countdown-timer`
- `custom:menstruation-product-inventory-card`
- `custom:menstruation-statistics-card`
- `custom:menstruation-pill-card`
- `custom:menstruation-support-card`

The full list with options is on [Cards & Configuration](Cards-Documentation).

### Services are not found.
Restart Home Assistant and confirm the integration loaded successfully. Services are registered by the backend, so frontend reloads alone are not enough.

### The sensor is not updating.
Add the daily refresh automation for `menstruation_cycle.refresh_cycle_model`. Without it, date-based values do not automatically roll forward once per day.

### Browser cache issues after an update.
Try this order:
1. Hard refresh the page
2. Close and reopen the tab
3. Clear browser or app cache
4. Re-check dashboard resources

### Manual installation partly works, but some cards fail.
With YAML-mode dashboards one or more resource URLs were probably skipped. Register all 13 resources listed in [Installation](Installation#resource-registration).

### What is the difference between the gauge card and `custom:menstruation-cycle-card`?
`custom:menstruation-gauge-card` is the main card for daily use. `custom:menstruation-cycle-card` is a small status badge with a quick pain log.

### Why does export create files locally instead of downloading immediately?
Exports are written to `<config>/menstruation_cycle_exports/` so they remain available inside your Home Assistant environment.

### How do I sync multi-profile automations correctly?
Write one automation per profile when the behavior differs, or use a shared automation that targets all profiles by leaving the refresh service unscoped.

### Is performance a concern with many cards?
Usually no for normal households, but very dense dashboards render faster if you split daily views and analytics views across separate dashboards.

### The statistics card looks empty.
It becomes more useful after history and product usage data exist. Log a few cycles or hygiene events first.

### The inventory card does not match our household stock.
Initialize it with `menstruation_cycle.manage_household_inventory`, then set thresholds and update quantities. The card shows the sensor `sensor.household_product_stock`.

### Can I recover erased data?
Only from a backup (`export_full_backup`, `import_full_backup`) or a Home Assistant backup. Treat erasure as destructive and keep backups.

### Does this work with the HA Companion app?
Yes, but app cache behavior can lag behind browser behavior after frontend updates, so clearing the app cache may be necessary.

## Safe-use reminders

- Use the project for visibility and support, not medical certainty.
- Get explicit agreement before using shared notifications or automations.
- Keep backups if the stored data matters to you.
