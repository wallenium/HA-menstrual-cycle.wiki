# Dashboard Panel

The integration can add a full dashboard to the Home Assistant sidebar: **Cycle Dashboard** (see [Switch it on](#switch-it-on); it is off by default). It needs no card configuration. Open it, pick a profile and everything is there: today's actions, forecasts, charts, calendar, supplies, statistics and a doctor report. It is the best place to start, the [cards](Cards-Documentation) are for building your own Lovelace dashboards.

The screenshots on this page show invented demo data (one profile, eight cycles).

![Dashboard, light](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/overview-light.png)

![Dashboard, dark](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/overview-dark.png)

## Contents

- [Switch it on](#switch-it-on)
- [Header](#header)
- [Today card and quick log](#today-card-and-quick-log)
- [Cards of the dashboard](#cards-of-the-dashboard)
- [Edit the dashboard](#edit-the-dashboard)
- [Appearance and Teen design](#appearance-and-teen-design)
- [Exports](#exports)
- [Privacy](#privacy)
- [Phone](#phone)
- [Good to know](#good-to-know)

## Switch it on

The sidebar page is optional and **off by default**. To switch it on (or off again) open **Settings → Devices & Services → Menstruation Cycle → Configure** and enable **Show Cycle Dashboard in sidebar**. Your cards and dashboards keep working either way. Settings you make in the dashboard are saved per Home Assistant user and profile.

## Header

![Header](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/header.png)

| Element | What it does |
| --- | --- |
| Profile picture | Switches between the profiles of the household (only profiles you may see). |
| Date | Today's date and the name of the active view. |
| **Discreet mode** | Hides all sensitive cards (see [Privacy](#privacy)). Useful when somebody looks over your shoulder. |
| **Jump to a section** | Jump bar with the groups *Overview*, *History*, *Calendar*, *Supplies* and *Insights*. A tap scrolls to the first visible card of the group. It appears once at least three groups have a visible card. |
| Period of the charts | *Default*, 3, 6, 12 months or *All*. Applies to the cycle history, long-term trend, pain and mood and the heat grid. |
| Printer button | Print view: controls, the Today card and dialogs are hidden, cards are not split across pages. |
| View switcher | Appears when you have created more than one view (see [Views](#views)). |
| Pencil button | Edit mode (see [Edit the dashboard](#edit-the-dashboard)). |
| Chat button | A small question box ("When is my next period?", "What phase am I in?"). It runs completely locally, no external AI is involved. |

The header stays at the top while you scroll.

## Today card and quick log

![Today card](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/today.png)

The **Today** card collects everything you may want to do today. It only shows rows that make sense right now, and a counter tells how many are still open:

- **Period started today / yesterday** (buttons for the period start, also for the day before).
- **Ovulation test today** (LH test positive / negative): only inside the fertile window, not during the period.
- **Basal temperature today**: only if you measured in the last 14 days. A check mark shows when it is done.
- **Pain strength 0 to 10**: while the period is running or when you recently logged pain. Tap the same number again to remove it.
- **Pill**: only with a pill pack, not on pause days. One tap logs today's pill.
- **Stock low**: products that reached the warning threshold, with a button that jumps to the inventory card.
- **Same as yesterday**: copies yesterday's symptom entries to today (pill, test, intercourse, medication, temperature and note are not copied). Undo is available for a few seconds.

Under **More** you find the doctor report, the wall calendar and the history CSV (see [Exports](#exports)).

### Log today

![Quick log](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/quick-log.png)

The **Log today** button opens the quick log dialog:

- A date or a date range (several days at once), **Same as yesterday** and a search field for categories.
- **Often for you**: the entries you log most are offered as one-tap chips.
- All categories (bleeding strength, clots, bleeding type, spotting, pain, mood, discharge, cervical mucus, tests, contraception, medication and more) as large icon buttons. You can hide categories and change their order in [edit mode](#edit-the-dashboard).
- A field for the pain strength (0 to 10).
- **Save** writes the entry through the `add_symptom` service. After saving there is an **Undo** for a few seconds.

On the calendar you can also open any day, copy a day ("Like yesterday", "Like this cycle day last cycle") and delete all entries of a day with an undo.

## Cards of the dashboard

The default layout is a 12-column grid. Every card can be hidden, moved and resized in [edit mode](#edit-the-dashboard). Cards that make no sense for a life stage (for example the pregnancy card) appear automatically only when they fit the profile.

### Overview

![Today status](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/kpi-strip.png)

**Today status**: ring with cycle day and phase, next period with the expected window ("expected 23 to 29 Nov"), estimated ovulation, cycle variability, how confident the forecast is and what would improve it.

![Cycle phase overview](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/phase-timeline.png)

**Cycle phase overview**: the typical hormone curves over your own cycle length with today's position and the LH surge.

| Card | Content |
| --- | --- |
| ![Next 7 days](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/week-ahead.png) | **Next 7 days**: period, fertile window, ovulation, pill pack, supplies and reminders in one sorted list. |
| ![Week in review](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/week-review.png) | **Week in review**: logged days, pain strength, the most frequent entry; the **Share** button sends the summary as text. |
| ![Phase distribution](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/phase-donut.png) | **Phase distribution**: how many days your cycle spends in each phase. |

Further overview cards, off by default and switchable in edit mode: **Status** (the compact status card) and **Cycle & quick log** (the small cycle card with the pain quick log). Life-stage cards (pregnancy prediction, fetal development, postpartum, menopause) appear automatically.

### History

![Cycle history](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/cycle-history.png)

**Cycle history** shows the length of each cycle as a bar with the average, the shortest and the longest cycle, and consistency.

![Basal temperature](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/basal-temp.png)

**Basal temperature**: the last 30 days with the cover line, and a hint whether the temperature rise is confirmed (three-over-six rule). Values are shown in your unit (°C or °F).

![Long-term trend](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/long-term-trend.png)

**Long-term trend**: cycle length over months with a trend line.

![Compare cycles](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/cycle-compare.png)

**Compare cycles**: pick two cycles (default: the running cycle against the one before) and compare length, logged days, pain strength and the most frequent entries. Below you get a curve of the **temperature** or the **pain strength** over the cycle day, the second cycle dashed, plus the average of all cycles as a dotted line. Under the curve a band shows:

- bleeding days of both cycles,
- fertile days and ovulation, **estimated** with the calendar method (pale),
- ovulation **measured** by a positive LH test (the day after the test), or by a confirmed temperature rise (the rise day), drawn solid and darker.

"Only cycles with values" limits the pickers to cycles that have values for the chosen curve. Your choices are remembered per profile.

![Forecast check](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/prediction-check.png)

**How accurate was the forecast**: for each recent cycle the predicted against the real period start, as a bar from the centre. Green means off by two days or less.

![This cycle day before](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/cycle-day-earlier.png)

**This cycle day before**: what you logged on the same cycle day in earlier cycles, and values that came back in at least two of them.

![Search history](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/history-search.png)

**Search history**: free text, category and period; a hit opens that day in the quick log.

Other history cards: **Pain & mood trend** (bars for the pain strength) and **Anomaly insights** (cycles that were clearly longer or shorter than usual and a running cycle that is overdue; a tap on a finding opens the comparison for that cycle).

### Calendar

![Calendar](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/calendar-card.png)

The **Calendar** is the [calendar card](Cards-Documentation#5-calendar-card) inside the dashboard: period, fertile days, ovulation, predictions with confidence, pain strength bars and the day dialog with all entries.

![Year overview](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/year-overview.png)

**Year at a glance**: twelve months of the year with periods, fertile windows and ovulation. Fertile windows outside the running cycle are estimates.

### Supplies

![Product usage](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/product-usage.png)

**Product usage** logs tampons, pads, cups, liners and period underwear with a tap and shows today, this cycle, the average and the remaining stock with a forecast ("about 10 days left"). **Product inventory**, **Timer** and **Pill pack** are the cards of the same name:

![Inventory](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/inventory-card.png)
![Timer](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/timer-card.png)

When stock falls below the warning threshold the product is added to the Home Assistant shopping list (`todo.shopping_list`), see [Services](Services-&-Automations).

### Insights

![Symptom heat grid](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/symptom-heatmap.png)

**Symptom heat grid** with the most common symptoms and the cycle heatmap. **Symptom insights** shows which symptoms appear more often in which phase. **Progress** collects the badges you earned:

![Progress](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/progress-badges.png)

**Statistics** is the [statistics card](Cards-Documentation#8-statistics-card) with the doctor report data, and **Support & education** the [support card](Cards-Documentation#12-support-card) for young people.

## Edit the dashboard

Press the pencil button. The grid itself becomes editable.

![Edit mode, cards](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/edit-grid.png)

| Action | How |
| --- | --- |
| Move a card | Drag it (on a touch screen: the handle at the top centre). |
| Resize | Drag the lower right corner, 3 to 12 of 12 columns, snaps to whole columns (from 900 px width, below that everything is one column). |
| Hide | The small **x** at the top left. Hidden cards are listed under **Hidden widgets**, a tap brings them back. |
| Keyboard | Select a card and use the arrow keys. |
| Collapse | Outside edit mode a click on a card title folds the card down to its title. The state is saved per view. |
| Save / Cancel / Reset | The edit bar stays visible while scrolling. *Reset* restores the preset layout of the current view only. |

Cards with a single hint ("No temperature data") shrink to one line.

![Edit mode, settings](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/edit-appearance.png)

The edit page also contains discreet mode, animations (on or off; also off when your system asks for reduced motion), the theme, the accent colour, the Teen design, the look code, the order and visibility of the quick log categories and your **views**.

### Views

A view is a named layout: it remembers which cards are shown, their order, width and collapsed state. Create up to eight views (for example *Daily*, *Analysis*, *Doctor visit*), each starts as a copy of the current one. There are three templates (*Doctor visit*, *On the go*, *Minimal*), and a view can be exported and imported as a code (*Copy view code* / *Import from code*). With two or more views a switcher appears in the header. The period of the charts, discreet mode, animations and the name are shared by all views.

**Copy to another profile** transfers your layout including the views to another profile.

### Settings are stored in Home Assistant

The layout and the look are saved on the Home Assistant server per user and profile, so they are the same on every device. Only a few small things (the scroll position, the selected cycles in the comparison) are remembered in the browser.

## Appearance and Teen design

- **Theme**: *Auto* (follows Home Assistant), *Light* or *Dark*.
- **Accent colour**: six colours.
- **Look code**: *Copy look code* and *Apply look code* move theme, accent colour and Teen design to another device. It does not contain views, cards or names.
- **Teen design**: *Automatic*, *On* or *Off* per profile. *Automatic* switches it on for profiles in the stage "before first period" or "early periods" and for profiles of age 0 to 15. It changes only the look: pastel cards with a dashed border, round corners, round font, pill-shaped buttons, friendlier wording ("Your day"), and **stickers** for badges in the *Progress* card ("New!" marks what you earned since you last looked). The standalone cards follow the same switch (look only, no stickers or other texts). Contrast of the pastel colours is checked automatically for light and dark mode.

## Exports

Under **Today, More**:

- **Doctor report**: choose the period (90, 180 or 365 days) and a name. The report is a printable HTML page (saved in `/config/menstruation_cycle_exports/`, opened in a new browser tab; use "Print to PDF" for a PDF).
- **Wall calendar**: a printable one-page year calendar (HTML, saved in `/config/menstruation_cycle_exports/`) with periods, expected periods, estimated fertile days and ovulation; choose the year. The Teen design is used automatically for young profiles (service `export_wall_calendar` with `style: auto | standard | teen`).
- **History as CSV**: the complete logged history as a file for Excel or Numbers (formula-safe).

## Privacy

- **Discreet mode** hides every card that shows sensitive health data, so the dashboard can stay open in a room.
- The visibility level of the profile (*Full*, *Status only*, *Private*, set in the integration options) decides which data the sensor delivers at all; the dashboard cannot show what the sensor does not deliver.
- Everything is calculated locally in Home Assistant. Nothing is sent to a cloud service, the chat runs locally.

## Phone

On a phone (up to 700 px) the dashboard is one column. A fixed bar at the bottom holds **Log today** for the thumb, the chat button sits above it, and the printer button and date are hidden. In edit mode cards move only by their handle so that the page still scrolls.

![Phone](https://raw.githubusercontent.com/wiki/wallenium/HA-menstrual-cycle/images/dashboard/phone.png)

## Good to know

- The dashboard works in German, English, Spanish, French and Swedish (the language of your Home Assistant user).
- Forecasts are statistical estimates, not medical advice or a method of contraception. See [Disclaimer](Disclaimer).
- Heatmap and statistics card inside the dashboard do not follow the chart period yet.
