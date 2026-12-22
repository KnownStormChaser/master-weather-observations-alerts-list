# Icelandic Volcano Alert Levels (IMO)

## What this is
The Icelandic Meteorological Office (IMO) monitors Iceland's volcanoes and publishes their current alert levels through an open JSON API. The API also has the notices issued when a level changes, aviation notices, and weekly activity reports.

This is the **issuer's own feed**.

---

## Who issues it
- **Issuing authority:** Icelandic Meteorological Office (Veðurstofa Íslands)
- **Country / region:** Iceland
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Volcanic unrest, eruptions, and ash
- **Alert types:** Alert level notices (VALS), aviation notices (VONA), and weekly reports (VWR)
- **Level or colour system:** Two separate scales, which can differ for the same volcano.

**Volcano Alert Level System (VALS)**, for impacts on the ground:

| Level | Colour | Meaning |
|---|---|---|
| 0 | Green | Normal background |
| 1 | Yellow | Volcanic unrest |
| 2 | Orange | Heightened volcanic unrest |
| 3 | Red | Eruption ongoing or imminent |

**Aviation Color Code**, for aircraft:

| Colour | Meaning |
|---|---|
| Grey | Appears quiet, but not monitored well enough to be sure |
| Green | Normal, not erupting |
| Yellow | Unrest above the normal level |
| Orange | Heightened unrest, or an eruption with little or no ash |
| Red | Eruption with significant ash imminent or under way |

- **Typical lead time:** Varies
- **Not included:** Ash cloud advisories, which come from the Volcanic Ash Advisory Centres

---

## Alert content and format
- **Format(s):** JSON
- **CAP version and profile:** Not CAP. Fields are described in the API documentation.
- **Languages:** Level names and meanings in Icelandic and English. Notice text is in English.
- **How areas are given:** A point for each volcano. Crater rims and fissure areas can be added with `include_geometry`.
- **Key fields:**
  - **Volcano list:** `code` (e.g., `REY`), `name`, `si_code` (Smithsonian volcano number), and `vals.current` and `vona.current`
  - **VALS notice:** `alert_level_info`, `hazards`, `activity_summary`
  - **VONA notice:** `aviation_color`, `activity_status`, `cloud_height`, `remarks`
- **Updates and cancellations:** Each change is a new notice. `current` and `previous` show the latest two for each volcano.
- **Test messages:** The lists contain notices for actual events only

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **All volcanoes, with current levels:** https://api.vedur.is/volcanoes/volcanoes
  - **Alert level notices (VALS):** https://api.vedur.is/volcanoes/vals
  - **Aviation notices (VONA):** https://api.vedur.is/volcanoes/vona
  - **Weekly reports (VWR):** https://api.vedur.is/volcanoes/vwr
  - **One notice in full:** add its `id`, e.g., https://api.vedur.is/volcanoes/vona/714
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** VONA from March 2015, VALS from January 2025, and weekly reports from February 2014
- **Licence:** CC BY 4.0
- **Redistribution conditions:** IMO asks users to name the Icelandic Meteorological Office and the date the data was downloaded, and to describe any changes

---

## Notes
- **The lists leave out the details.** `/vals` and `/vona` give only the level and date. Request the notice by `id` for the full text.
- **Show both scales.** When checked, Reykjanes was orange (level 2) on the ground scale but yellow for aviation. Two others, Bárðarbunga and Ljósufjöll, were at level 1 but green for aviation.
- **A level can stay the same for a long time.** Reykjanes had been at level 2 since October 2025, so an old date does not mean that the data is out of date.
- **Beerenberg (Jan Mayen, Norway) is listed, but had no levels.**
- **Data feed vs viewer.** https://en.vedur.is/earthquakes-and-volcanism/volcanoes/vona-notifications/ shows the aviation notices on the public site.
- **Checked against live data:** 22 December 2026 (34 volcanoes, 33 with current levels).

---

## Official documentation
- API documentation (choose "Volcanoes"): https://api.vedur.is/
- Volcano Alert Level System: https://en.vedur.is/earthquakes-and-volcanism/volcanoes/volcano-alert-level-system/
- Terms of use: https://en.vedur.is/about-imo/the-web/conditions
