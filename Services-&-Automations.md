# Services & Automations

All services live in the `menstruation_cycle.*` domain. In most cases you should target a profile with `entity_id` (examples use `sensor.menstruation_anna`, the main sensor of a profile named Anna). Many services also accept `profile` or `entry_id`. The full field list of every service is in **Developer Tools → Actions**.

## Service reference

| Service | What it does | Key parameters |
| --- | --- | --- |
| `menstruation_cycle.add_cycle_start` | Add one confirmed bleeding day | `date` |
| `menstruation_cycle.remove_cycle_start` | Remove one confirmed bleeding day | `date` |
| `menstruation_cycle.set_cycle_history` | Replace the full recorded history | `dates[]` |
| `menstruation_cycle.import_cycle_history` | Add cycle starts without replacing the existing history (ISO and `DD.MM.YYYY` dates; slashes only with `date_format`) | `dates[]`, `date_format` |
| `menstruation_cycle.import_symptom_history` | Bulk-add symptom entries, only filling gaps, never overwriting | `entries[]`, `date_format` |
| `menstruation_cycle.set_period_duration` | Set forecasted period duration | `days` |
| `menstruation_cycle.erase_all_history` | Delete the stored cycle history, i.e. the cycle start dates (administrators only; symptoms and product usage stay) | `entity_id`, `erase_all: true` |
| `menstruation_cycle.export_history` | Export one profile's history to `csv` or `txt` | `format`, `filename` |
| `menstruation_cycle.export_full_backup` | Write one JSON backup of all profiles (without the calendar-feed token) | `filename` |
| `menstruation_cycle.import_full_backup` | Restore such a backup into existing profiles (administrators only; `merge` fills gaps, `overwrite` replaces) | `filename`, `mode`, `confirm` |
| `menstruation_cycle.refresh_cycle_model` | Recalculate date-based values | optional target |
| `menstruation_cycle.send_test_notification` | Send a test message to the profile's notification target | optional target |
| `menstruation_cycle.reimport_basal_temp_statistics` | Re-import the basal temperatures into long-term statistics | optional target |
| `menstruation_cycle.set_profile_visibility` | Set the visibility level (`full`, `status_only`, `private`), optionally reverting after a time | `level`, `revert_after_minutes` |
| `menstruation_cycle.log_product_usage` | Log tampon/pad/cup/liner/underwear usage | `product`, `action`, `quantity`, `date` |
| `menstruation_cycle.manage_household_inventory` | Manage shared stock | `inventory_action`, `product`, `quantity` |
| `menstruation_cycle.add_symptom` | Add or merge symptom data | `date`, `symptom_data` |
| `menstruation_cycle.remove_symptom` | Remove symptom data for one date | `date` |
| `menstruation_cycle.get_symptom` | Read symptom data for one date | `date` |
| `menstruation_cycle.get_full_history` | Read the complete symptom history and product usage of recent days (up to 730) | `days` |
| `menstruation_cycle.get_cycle_predictions` | Fertile window and ovulation estimates for past and future cycles | `days_back`, `future_cycles` |
| `menstruation_cycle.compare_current_cycle` | Compare the running cycle with the recent average (read-only) | optional target |
| `menstruation_cycle.get_last_cycle_summary` | Summary of the last completed cycle (read-only) | optional target |
| `menstruation_cycle.create_periods_from_bleeding` | Turn logged bleeding that never became a period into period days | optional target |
| `menstruation_cycle.confirm_contraception_renewal` | Record a renewed IUD, implant or injection, or a new patch, ring or pill pack | `date` |
| `menstruation_cycle.set_pregnancy_mode` | Enable or disable pregnancy mode | `is_pregnant`, `pregnancy_start_date` |
| `menstruation_cycle.update_pregnancy_date` | Update the pregnancy start/LMP date | `pregnancy_start_date` |
| `menstruation_cycle.set_menarche_mode` | Enable pre-menarche tracking or confirm menarche | `is_menarche`, `estimated_menarche_date`, `family_menarche_age` |
| `menstruation_cycle.update_menarche_date` | Record the actual menarche date | `date` |
| `menstruation_cycle.log_first_period` | Record menarche and first period together | `date` |
| `menstruation_cycle.get_menarche_info` | Read menarche tracking data | optional target |
| `menstruation_cycle.add_pre_menarche_sign` | Add a puberty body sign | `pre_menarche_sign`, `tanner_stage` |
| `menstruation_cycle.remove_pre_menarche_sign` | Remove a puberty body sign | `pre_menarche_sign` |
| `menstruation_cycle.set_menopause_mode` | Enable or disable menopause mode | `is_menopause`, `menopause_start_date` |
| `menstruation_cycle.update_menopause_date` | Update menopause start date | `menopause_start_date` |
| `menstruation_cycle.save_timer_state` | Persist countdown timer state (called by the timer card) | `remaining_seconds`, `total_seconds`, `selected_product`, `is_running`, `saved_at` |
| `menstruation_cycle.export_doctor_report` | Generate an HTML report for clinical review (30 to 730 days; default 180; language default `de`) | `days_back`, `patient_name`, `patient_birthdate`, `language` |
| `menstruation_cycle.export_wall_calendar` | Generate a printable one-page year calendar as HTML | `year`, `language`, `title`, `style` |
| `menstruation_cycle.get_household_summary` | One-glance overview across all profiles (respects each profile's visibility) | none |
| `menstruation_cycle.repair_storage` | Read-only check of the stored data for discarded or inconsistent values (administrators only) | none |
| `menstruation_cycle.get_dashboard_prefs`, `save_dashboard_prefs` | Internal: the dashboard's saved layout and look; not for automations | `profile`, `prefs` |

## Common service examples

### Add one cycle start
```yaml
service: menstruation_cycle.add_cycle_start
data:
  entity_id: sensor.menstruation_anna
  date: "2026-03-01"
```

### Replace the full history
```yaml
service: menstruation_cycle.set_cycle_history
data:
  entity_id: sensor.menstruation_anna
  dates:
    - "2026-01-14"
    - "2026-02-14"
    - "2026-03-16"
```

### Change period duration
```yaml
service: menstruation_cycle.set_period_duration
data:
  entity_id: sensor.menstruation_anna
  days: 5
```

### Export a backup
```yaml
service: menstruation_cycle.export_history
data:
  entity_id: sensor.menstruation_anna
  format: csv
  filename: cycle_backup
```

Files are written to `<config>/menstruation_cycle_exports/`. For a backup of **all** profiles in one file use `export_full_backup`.

### Import history from another app
```yaml
service: menstruation_cycle.import_cycle_history
data:
  entity_id: sensor.menstruation_anna
  dates:
    - "14.01.2026"
    - "14.02.2026"
```

Unlike `set_cycle_history` this keeps what is already stored. Dates that cannot be read are skipped and reported back.

### Delete the cycle history safely
```yaml
service: menstruation_cycle.erase_all_history
data:
  entity_id: sensor.menstruation_anna
  erase_all: true
```

Only administrators (and automations) can call it. It empties the list of cycle starts; logged symptoms, product usage and already exported files are not touched. To remove a profile completely, delete the profile and answer the notice under **Settings → Repairs** with "delete everything" (the notice also offers a backup file first).

### Log product usage
```yaml
service: menstruation_cycle.log_product_usage
data:
  entity_id: sensor.menstruation_anna
  product: tampon
  action: used
  quantity: 1
```

### Manage household stock
```yaml
service: menstruation_cycle.manage_household_inventory
data:
  inventory_action: add
  product: pad
  quantity: 24
```

### Add symptom data
```yaml
service: menstruation_cycle.add_symptom
data:
  entity_id: sensor.menstruation_anna
  date: "2026-03-15"
  symptom_data:
    bleeding_strength: medium
    pain:
      - cramps
      - lower_back
    hygiene:
      - pad
```

### Enable pregnancy mode
```yaml
service: menstruation_cycle.set_pregnancy_mode
data:
  entity_id: sensor.menstruation_anna
  is_pregnant: true
  pregnancy_start_date: "2026-01-15"
```

### Export wall calendar
```yaml
service: menstruation_cycle.export_wall_calendar
data:
  entity_id: sensor.menstruation_anna
  year: 2026
  language: en
  style: auto
```

`style` is `auto` (default: playful Teen design for young profiles), `standard` or `teen`. The HTML file is written to `<config>/menstruation_cycle_exports/` and can be printed from the browser.

### Export doctor report
```yaml
service: menstruation_cycle.export_doctor_report
data:
  entity_id: sensor.menstruation_anna
  days_back: 180
  patient_name: Anna Müller
  patient_birthdate: "1995-06-15"
  language: en
```

## Automation examples

### 1. Daily cycle recalculation
```yaml
alias: Menstruation Cycle - Daily Refresh
trigger:
  - platform: time
    at: "00:00:05"
action:
  - service: menstruation_cycle.refresh_cycle_model
```

### 2. PMS reminder automation
```yaml
alias: PMS Reminder
trigger:
  - platform: state
    entity_id: sensor.menstruation_anna
    to: pms
action:
  - service: notify.mobile_app_phone
    data:
      message: "PMS phase started - prep supplies or routines if needed."
```

### 3. Product usage logging shortcut
```yaml
alias: Log Pad Usage
trigger:
  - platform: event
    event_type: mobile_app_notification_action
    event_data:
      action: log_pad_usage
action:
  - service: menstruation_cycle.log_product_usage
    data:
      entity_id: sensor.menstruation_anna
      product: pad
      action: used
      quantity: 1
```

### 4. History import workflow
```yaml
alias: Import Past History
trigger:
  - platform: homeassistant
    event: start
action:
  - service: menstruation_cycle.set_cycle_history
    data:
      entity_id: sensor.menstruation_anna
      dates:
        - "2026-01-14"
        - "2026-02-14"
```

### 5. Backup export on the first of the month
```yaml
alias: Monthly Cycle Backup
trigger:
  - platform: time
    at: "02:00:00"
condition:
  - condition: template
    value_template: "{{ now().day == 1 }}"
action:
  - service: menstruation_cycle.export_history
    data:
      entity_id: sensor.menstruation_anna
      format: csv
      filename: monthly_cycle_backup
```

### 6. Data erasure workflow with manual confirmation
```yaml
alias: Confirm Cycle Data Erasure
trigger:
  - platform: event
    event_type: erase_cycle_history_requested
action:
  - service: menstruation_cycle.erase_all_history
    data:
      entity_id: sensor.menstruation_anna
      erase_all: true
```

### 7. Multi-profile refresh
```yaml
alias: Refresh All Cycle Profiles
trigger:
  - platform: time
    at: "00:15:00"
action:
  - service: menstruation_cycle.refresh_cycle_model
    data: {}
```

### 8. Conditional automation based on cycle state
```yaml
alias: Quiet Morning Routine During Period
trigger:
  - platform: state
    entity_id: sensor.menstruation_anna
    to: period
action:
  - service: scene.turn_on
    target:
      entity_id: scene.quiet_morning
```

### 9. Household inventory shopping reminder
```yaml
alias: Low Period Product Stock
trigger:
  - platform: time_pattern
    hours: "/12"
condition:
  - condition: template
    value_template: >-
      {{ (state_attr('sensor.household_product_stock', 'inventory') or {}).get('pad', 0) | int(0) < 10 }}
action:
  - service: notify.mobile_app_phone
    data:
      message: "Pads are running low."
```

### 10. Assistive climate routine
```yaml
alias: PMS Comfort Climate
trigger:
  - platform: state
    entity_id: sensor.menstruation_anna
    to: pms
action:
  - service: climate.set_temperature
    target:
      entity_id: climate.bedroom
    data:
      temperature: 22
```

### 11. Medication or hydration reminder
```yaml
alias: Cycle-Aware Reminder
trigger:
  - platform: state
    entity_id: sensor.menstruation_anna
    to: period
action:
  - service: notify.mobile_app_phone
    data:
      message: "Remember hydration, rest, or your agreed routine."
```

### 12. Pre-menarche tracking support
```yaml
alias: Record Pre-Menarche Sign
trigger:
  - platform: event
    event_type: puberty_sign_logged
action:
  - service: menstruation_cycle.add_pre_menarche_sign
    data:
      entity_id: sensor.menstruation_anna
      pre_menarche_sign: breast_development
      tanner_stage: stage_2
```

## Notes and guardrails

- Use automations as assistive support, not as a medical decision engine.
- Prefer `entity_id` targeting in multi-profile setups.
- Reserve destructive services for manual or clearly confirmed flows (`erase_all_history` and `import_full_backup` are limited to administrators).
- Export files locally and back them up if the data matters to you.
