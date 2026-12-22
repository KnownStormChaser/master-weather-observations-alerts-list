# Space Weather Canada Alerts (NRCan)

## What this is
Space Weather Canada, part of Natural Resources Canada (NRCan), runs the Canadian Space Weather Forecast Centre. Its Atom feed carries watches and warnings for major geomagnetic storms over Canada, along with notices of solar flares. This is **the issuer's own feed**.

Geomagnetic storms can affect power grids, pipelines, satellite navigation, radio, and magnetic compasses.

---

## Who issues it
- **Issuing authority:** Natural Resources Canada, Canadian Space Weather Forecast Centre
- **Country / region:** Canada
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Major geomagnetic storms and solar flares
- **Alert types:**

| Type | Meaning |
|---|---|
| Major geomagnetic storm WATCH | Conditions are favourable for hazardous activity, but it is not certain or imminent |
| Major geomagnetic storm WARNING | Hazardous activity is happening or about to start |
| Solar flare notice | A flare has occurred and may affect the ionosphere |

- **Level or colour system:** None. Only major storms are covered; the NOAA G-scale is not used.
- **Typical lead time:** Hours to about two days for a watch; little or none for a warning
- **Not included:** Minor storms

---

## Alert content and format
- **Format(s):** Atom
- **CAP version and profile:** Not CAP
- **Languages:** Separate English and French feeds
- **How areas are given:** In the text only. Either all of Canada, or a magnetic zone such as the auroral zone.
- **Key fields:** `updated` (issue time) and `content` (text). **The type, area, and valid times are only in the text.**
- **Updates and cancellations:** Each new entry repeats everything in effect. There is usually no message when an alert ends.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **English:** https://www.spaceweather.gc.ca/atom/feed-en.xml
  - **French:** https://www.meteospatiale.gc.ca/atom/feed-fr.xml
- **Active alerts:** No active-only list. Read the end time in the newest entry.
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** About 11 months when checked (36 entries, back to 20 January 2026)
- **Licence:** **Not stated on the feed (TBD)**
- **Redistribution conditions:** None stated on the feed

---

## Scope note
This catalog normally leaves out feeds whose details are only in free text. Space weather alerts are a documented exception, because no fully structured official feed was found and the wording follows a steady pattern that software can read.

---

## Notes
- **Reading the text.** Most messages follow `A major geomagnetic storm WATCH is in effect [for the auroral zone] from {DD MON YYYY HH:MM} to {DD MON YYYY HH:MM}`. **Times are in Eastern time (EST or EDT), not UTC.**
- **Allow for typing errors.** One entry on 4 July 2026 had an unfilled `DD MMM YYYY` in place of a date, and a corrected entry followed about three minutes later.
- **The feed's own `updated` time is not useful.** It refreshes even when there is no new alert. Check the entries.
- **Compared with NOAA.** [NOAA's space weather alerts](../usa/noaa-space-weather.md) cover weaker storms, use the G-scale, and are easier to read in software. This feed is specific to Canada.
- **Checked against live data:** 22 December 2026. The latest alert was from 7 November 2026.

---

## Official documentation
- Space Weather Canada: https://www.spaceweather.gc.ca/index-en.php
- Definitions of watch and warning: https://www.spaceweather.gc.ca/info-gen/glossa-en.php
