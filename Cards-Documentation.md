# Cards & Configuration

This page documents every card of the integration. Card examples assume a profile sensor such as `sensor.menstruation_anna`. If you only want a ready-made dashboard, use the **[Dashboard Panel](Dashboard-Panel)** in the sidebar instead: it contains all of these cards and needs no configuration.

All cards appear in the "Add card" dialog of Home Assistant with a live preview of your first cycle sensor (the statistics, support and inventory cards have no preview). Every card works with the standard card editor; the YAML options below are optional.

The screenshots show invented demo data. All cards follow the **Teen design** switch of the [Dashboard Panel](Dashboard-Panel#appearance-and-teen-design) (look only).

## Card Selection Guide

### Good standalone choices
- `custom:menstruation-gauge-card` for daily interaction
- `custom:menstruation-cycle-compact-status` for quick status display
- `custom:menstruation-cycle-card` for a small status tile with quick log
- `custom:menstruation-pill-card` for the pill pack
- `custom:menstruation-support-card` for first periods and teens
- `custom:menstruation-calendar-card` for month planning
- `custom:menstruation-cycle-history-card-row` for recent trends
- `custom:menstruation-cycle-heatmap-card` for long-term pattern review
- `custom:menstruation-countdown-timer` for product reminders
- `custom:menstruation-product-inventory-card` for shared stock management
- `custom:menstruation-statistics-card` for analytics and hygiene review

### Recommended combinations
- **Daily dashboard:** gauge card + compact status + countdown timer
- **Planning dashboard:** calendar + history row + gauge card
- **Analytics dashboard:** heatmap + statistics + history row
- **Household dashboard:** inventory card + countdown timer + statistics card

## Dashboard layout patterns

| Layout | Recommended cards |
| --- | --- |
| Phone | compact status, countdown timer, calendar |
| Tablet | gauge card, calendar, statistics |
| Desktop | gauge card, history row, heatmap, statistics, inventory |

## Theme examples

`theme_mode: auto`, `light`, and `dark` are available on the gauge card.

---

## 1. Gauge card (main card)
<img width="452" alt="Menstrual Cycle Card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/gauge-card.png" />

**File:** `menstruation-gauge-card.js`  
**Card type:** `custom:menstruation-gauge-card`

Daily-use card: the cycle as a ring with today's position, the days until the next period (with the expected window), fertile window and ovulation markers, a scrollable month strip below it, and a day dialog for logging symptoms, pain strength and period days.

```yaml
type: custom:menstruation-gauge-card
entity: sensor.menstruation_anna
friendly_name: Anna
title: Cycle of Anna
period_duration_days: learnt
show_editor: true
theme_mode: auto
show_fertile_period: true
show_predicted_cycles: true
num_predicted_cycles: 6
calendar_edit_enabled: true
```

| Option | Purpose |
| --- | --- |
| `entity` or `entry_id` | Target profile |
| `friendly_name` | Display label override |
| `title` | Card title |
| `period_duration_days` | Number `1..14` or `learnt` |
| `show_editor` | Show inline editor controls |
| `theme_mode` | `auto`, `light`, or `dark` |
| `show_fertile_period` | Show fertile markers |
| `show_predicted_cycles` | Show forecast overlays |
| `num_predicted_cycles` | Limit future predictions |
| `calendar_edit_enabled` | Allow calendar-based edits |

**Use cases:** daily input, editing history, primary dashboard card  
**Recommended companions:** compact status, calendar, countdown timer

## 2. Compact status card
<img width="392" alt="Compact Card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/cycle-compact-status.png" />

**File:** `menstruation-cycle-compact-status-card.js`  
**Card type:** `custom:menstruation-cycle-compact-status`

Minimal phase and day indicator for glanceable status.

```yaml
type: custom:menstruation-cycle-compact-status
entity: sensor.menstruation_anna
title: Status
show_title: false
```

| Option | Purpose |
| --- | --- |
| `entity` or `entry_id` | Target profile |
| `title` | Optional title |
| `show_title` | Show or hide the label |

**Use cases:** header rows, overview pages, phone dashboards  
**Recommended companions:** gauge card, countdown timer

## 3. History row card
<img width="1132" alt="History row card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/cycle-history-card-row.png" />

**File:** `menstruation-cycle-history-card-row.js`  
**Card type:** `custom:menstruation-cycle-history-card-row`

Timeline-style overview for historical periods, predicted cycles, and special states.

```yaml
type: custom:menstruation-cycle-history-card-row
entity: sensor.menstruation_anna
title: Cycle History
max_rows: 12
show_fertile_window: true
show_pregnancy_status: true
show_menarche_status: true
show_predicted_cycles: true
num_predicted_cycles: 6
```

| Option | Purpose |
| --- | --- |
| `entity` or `entry_id` | Target profile |
| `title` | Card title |
| `max_rows` | Maximum timeline rows |
| `show_fertile_window` | Show fertile window segments |
| `show_pregnancy_status` | Include pregnancy state hints |
| `show_menarche_status` | Include pre-menarche/menarche states |
| `show_predicted_cycles` | Include forecast rows |
| `num_predicted_cycles` | Limit predicted rows |

**Use cases:** reviewing trends, comparing recent cycles  
**Recommended companions:** calendar, heatmap, statistics

## 4. Heatmap card
<img width="452" alt="Heatmap Card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/cycle-heatmap-card.png" />

**File:** `menstruation-cycle-heatmap-card.js`  
**Card type:** `custom:menstruation-cycle-heatmap-card`

Long-term heatmap for pattern review across many cycles. Prepared for additional symptom overlays.

```yaml
type: custom:menstruation-cycle-heatmap-card
entity: sensor.menstruation_anna
title: Cycle Heatmap
max_cycles: 18
period_duration_days: 5
show_fertile_period: true
show_predicted_cycles: true
num_predicted_cycles: 6
cycle_alignment: bottom
symptom_entities:
  - entity: sensor.menstruation_anna_pms_nausea
    name: Nausea
    icon: mdi:emoticon-sick-outline
```

| Option | Purpose |
| --- | --- |
| `entity` or `entry_id` | Target profile |
| `title` | Card title |
| `max_cycles` | Number of cycles to render |
| `period_duration_days` | Period marker length |
| `show_fertile_period` | Show fertile overlays |
| `show_predicted_cycles` | Show forecasts |
| `num_predicted_cycles` | Limit future cycles |
| `cycle_alignment` | `top` or `bottom` alignment |
| `symptom_entities` | Experimental overlay inputs: a list of entity IDs or of objects with `entity`, `name` and `icon` |

**Use cases:** spotting recurring timing patterns  
**Recommended companions:** history row, statistics

## 5. Calendar card
<img width="452" alt="Calendar Card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/calendar-card.png" />

**File:** `menstruation-calendar-card.js`  
**Card type:** `custom:menstruation-calendar-card`

Month view with period, fertile window, ovulation, and cycle-day details.

```yaml
type: custom:menstruation-calendar-card
entity: sensor.menstruation_anna
title: Cycle Calendar
show_fertile_period: true
show_ovulation_marker: true
show_cycle_day_numbers: false
week_start: monday
show_predicted_cycles: true
num_predicted_cycles: 6
```

| Option | Purpose |
| --- | --- |
| `entity` or `entry_id` | Target profile |
| `title` | Card title |
| `show_fertile_period` | Show fertile range |
| `show_ovulation_marker` | Show ovulation marker |
| `show_cycle_day_numbers` | Display cycle day labels |
| `week_start` | `monday` or `sunday` |
| `show_predicted_cycles` | Show predicted future states |
| `num_predicted_cycles` | Limit forecast count |

**Use cases:** month planning, reviewing dates, shared household visibility  
**Recommended companions:** gauge card, history row

## 6. Countdown timer card
<img width="392" alt="Countdown timer card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/countdown-timer.png" />

**File:** `menstruation-countdown-timer.js`  
**Card type:** `custom:menstruation-countdown-timer`

Product replacement timer with direct `menstruation_cycle.log_product_usage` integration.

```yaml
type: custom:menstruation-countdown-timer
entity: sensor.menstruation_anna
tampon_duration: 4
pad_duration: 4
cup_duration: 7
underwear_duration: 6
liner_duration: 8
```

| Option | Purpose |
| --- | --- |
| `entity` or `entry_id` | Target profile |
| `tampon_duration` | Hours before reminder |
| `pad_duration` | Hours before reminder |
| `cup_duration` | Hours before reminder |
| `underwear_duration` | Hours before reminder |
| `liner_duration` | Hours before reminder |
| `product_animations` | Fill animation while the timer runs (`true` by default) |
| `animation_style` | `realistic` (default) or `avoid_blood` |

**Use cases:** active-period reminders and one-tap logging  
**Recommended companions:** statistics, inventory card

## 7. Product inventory card
<img width="392" alt="Product inventory card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/product-inventory-card.png" />

**File:** `menstruation-product-inventory-card.js`  
**Card type:** `custom:menstruation-product-inventory-card`

Shared household stock overview with consume, refill, threshold, and shopping-list workflows.

```yaml
type: custom:menstruation-product-inventory-card
inventory_entity: sensor.household_product_stock
title: Household inventory
member: ""
visible_products:
  - tampon
  - pad
  - cup
  - liner
  - underwear
```

| Option | Purpose |
| --- | --- |
| `inventory_entity` | Household inventory sensor |
| `title` | Card title |
| `member` | Filter/member label for manual actions |
| `visible_products` | Which product tiles to show |
| `product_order` | Optional explicit ordering |
| `thresholds` | Optional warning/critical settings |
| `underwear_total_owned` | Total owned pieces |
| `underwear_washing_threshold` | Washing alert threshold |

**Use cases:** shared households, supply planning, shopping reminders  
**Recommended companions:** countdown timer, statistics card

## 8. Statistics card
<img width="452" alt="Statistics Card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/statistics-card.png" />


**File:** `menstruation-statistics-card.js`  
**Card type:** `custom:menstruation-statistics-card`

Statistics, hygiene usage review, and doctor-report export entry point.

```yaml
type: custom:menstruation-statistics-card
entity: sensor.menstruation_anna
title: Statistics
```

| Option | Purpose |
| --- | --- |
| `entity` or `entry_id` | Target profile |
| `title` | Card title |
| `days_back` | Days included in the doctor report (default 180) |
| `show_badge_highlights` | Show the badge highlights (`true` by default) |

**Use cases:** planning, usage review, report preparation  
**Recommended companions:** heatmap, countdown timer, inventory card

### Product usage data surfaced to cards

When product logging is active, the profile sensor exposes usage-related attributes that several cards reuse:

- `product_usage_today`
- `product_usage_this_cycle`
- `product_usage_stats`
- `product_usage_timeline`

These attributes power the hygiene-focused parts of the statistics and timer workflows.

## 9. Shared helper modules

**Files:** `menstruation-functions.js`, `menstruation-i18n.js`  
**Card type:** none - shared helper assets

`menstruation-functions.js` holds the helpers used by several cards (period window text, error states, the Teen design look for the standalone cards, full-history loading). `menstruation-i18n.js` loads the translations (German, English, Spanish, French, Swedish).

**Use cases:** loaded indirectly by frontend cards  
**Recommended companions:** all card resources

## 10. Status badge card
<img width="392" alt="Status badge card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/cycle-card.png" />

**File:** `menstruation-cycle-card-compact.js`  
**Card type:** `custom:menstruation-cycle-card`

Small card: a status banner (Neutral, Fertile, Period, PMS, ...), the cycle day with the expected period window, and four quick-log buttons for pain types.

```yaml
type: custom:menstruation-cycle-card
entity: sensor.menstruation_anna
```

| Option | Purpose |
| --- | --- |
| `entity` | Target profile |

**Use cases:** small status tile with a quick log  
**Recommended companions:** compact status, calendar

## 11. Pill pack card
<img width="452" alt="Pill pack card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/pill-card.png" />

**File:** `menstruation-pill-card.js`  
**Card type:** `custom:menstruation-pill-card`

Blister view of the pill pack: taken pills (check mark), pause days, today's pill. Tap today's pill to log it. A forgotten day can be added afterwards by tapping its cell; with several forgotten days the card asks whether a new pack starts today. The card only has data when contraception method "pill" is set for the profile.

```yaml
type: custom:menstruation-pill-card
entity: sensor.menstruation_anna
title: Pill pack
show_legend: true
```

| Option | Purpose |
| --- | --- |
| `entity` | Target profile |
| `title` | Card title |
| `show_legend` | Show the legend below the blister |

**Use cases:** daily pill logging, catching up forgotten days  
**Recommended companions:** gauge card, calendar

## 12. Support card
<img width="452" alt="Support card" src="https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/cards/support-card.png" />

**File:** `menstruation-support-card.js`  
**Card type:** `custom:menstruation-support-card`

Age-appropriate help for young people in the early stages: school-day helper reminders, a glossary, a phase graphic, how-to guides (period underwear, cups), a "pack your kit" checklist, school situations and reassurance cards ("Is this normal?"). The card is shown for profiles before the first period or in the early period years. The content is general information, not medical advice.

```yaml
type: custom:menstruation-support-card
entity: sensor.menstruation_anna
show_reminders: true
show_glossary: true
show_phases_graphic: true
show_hygiene_cards: true
show_reassurance_cards: true
show_kit_list: true
show_school_scenarios: true
```

| Option | Purpose |
| --- | --- |
| `entity` | Target profile |
| `show_reminders` | School-day helper reminders |
| `show_glossary` | Glossary of common terms |
| `show_phases_graphic` | Cycle phase graphic |
| `show_hygiene_cards` | How-to guides |
| `show_reassurance_cards` | "Is this normal?" cards |
| `show_kit_list` | "Pack your kit" checklist |
| `show_school_scenarios` | Situations at school |

**Use cases:** first periods, parents and teens  
**Recommended companions:** compact status, calendar

## Example dashboard stack

```yaml
type: vertical-stack
cards:
  - type: custom:menstruation-gauge-card
    entity: sensor.menstruation_anna
    title: Cycle Overview
    show_editor: true
    show_fertile_period: true
    calendar_edit_enabled: true
  - type: custom:menstruation-countdown-timer
    entity: sensor.menstruation_anna
    tampon_duration: 4
    pad_duration: 4
    cup_duration: 7
    underwear_duration: 6
    liner_duration: 8
  - type: custom:menstruation-statistics-card
    entity: sensor.menstruation_anna
    title: Statistics
```
