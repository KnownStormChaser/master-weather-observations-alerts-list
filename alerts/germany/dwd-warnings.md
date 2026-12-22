# DWD Weather Warnings (Germany)

## What this is
Deutscher Wetterdienst (DWD), Germany's national weather service, publishes its official weather warnings as CAP messages. They come from its open data server as ZIP files, and from an RSS or Atom feed.

This is the **issuer's own feed**. River flood warnings come from the German states: see [LHP](./lhp-flood-warnings.md).

---

## Who issues it
- **Issuing authority:** Deutscher Wetterdienst (DWD)
- **Country / region:** Germany
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Wind, thunderstorms, heavy rain, snow, ice, frost, thaw, fog, and heat
- **Alert types:** Official warnings
- **Level or colour system:** Four levels, given by `severity` in CAP:
  - **Level 1, yellow** (`Minor`): weather warning
  - **Level 2, orange** (`Moderate`): warning of significant weather
  - **Level 3, red** (`Severe`): severe weather warning
  - **Level 4, violet** (`Extreme`): extreme severe weather warning
- **Typical lead time:** Not stated
- **Not included:** River floods, storm surges, avalanches, and civil protection alerts

---

## Alert content and format
- **Format(s):** CAP XML, in ZIP files or linked from an RSS or Atom index
- **CAP version and profile:** CAP 1.2 with DWD's own profile (version 2.1.14 when checked)
- **Languages:** Separate files in German (`DE`), English (`EN`), French (`FR`), and Spanish (`ES`). The `MUL` files hold all of these plus Arabic, Polish, Russian, and Turkish, as separate `info` blocks.
- **How areas are given:** Polygons and DWD warning cell codes (`WARNCELLID`). `EXCLUDE_POLYGON` marks holes in a polygon, so handle it when drawing areas.
- **Key fields:** `event`, `severity`, `onset`, `expires`, `description`, `instruction`, `responseType`, `AREA_COLOR`, and measured limits in `parameter` (e.g., visibility)
- **Updates and cancellations:** An `Update` names the earlier message in `references`. **Watch for `responseType` = `AllClear`:** the ended warnings checked were sent as `Update` messages with that value and a headline starting with "Cancellation of". No `Cancel` message was seen in two days of files.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Open data server:** https://opendata.dwd.de/weather/alerts/cap/
  - **RSS index:** https://www.dwd.de/DWD/warnungen/cap-feed/en/rss.xml or https://www.dwd.de/DWD/warnungen/cap-feed/de/rss.xml
  - **Atom index:** https://www.dwd.de/DWD/warnungen/cap-feed/en/atom.xml or https://www.dwd.de/DWD/warnungen/cap-feed/de/atom.xml
- **Active alerts:** the `LATEST` file in any `_STAT` folder, e.g., https://opendata.dwd.de/weather/alerts/cap/COMMUNEUNION_EVENT_STAT/Z_CAP_C_EDZW_LATEST_PVW_STATUS_PREMIUMEVENT_COMMUNEUNION_EN.zip
- **Push delivery:** None
- **Update frequency:** New files about every 10 minutes, and more often when warnings change
- **Polling and rate limits:** None found
- **Archive depth:** About two days
- **Licence:** GeoNutzV, effectively CC BY 4.0. Credit "Source: Deutscher Wetterdienst". The RSS and Atom feeds describe themselves as public domain.
- **Redistribution conditions:** The area shapes carry their own credit: "© GeoBasis-DE / BKG 2021 (Daten modifiziert)"

---

## Which folder to use
The open data server offers the same warnings in 12 folders. Each name has three parts:

| Part | Options | Meaning |
|---|---|---|
| **Area** | `COMMUNEUNION` | By municipality, merged into larger areas |
| | `DISTRICT` | By district |
| **Update method** | `EVENT` | One message follows a weather event. Fewest messages, and best for maps. |
| | `CELLS` | Updates are worked out for each warning cell |
| | `DWD` | As `CELLS`, but with DWD's own rules, which explicitly cancel severe weather warnings |
| **Content** | `STAT` | All warnings now in force |
| | `DIFF` | Only the changes since the last file |

- **For most uses, start with `COMMUNEUNION_EVENT_STAT`.** Its messages match the RSS feed.
- **Do not mix folders.** The same warning has different identifiers in each one, so duplicates cannot be matched.
- **Empty `DIFF` files are normal.** A 22-byte ZIP file means that nothing changed.

---

## Notes
- **RSS or open data server?** All 32 messages in the English `COMMUNEUNION_EVENT_STAT` file were also in the English RSS feed, which had 34 entries when checked a few minutes later. The RSS feeds are simpler; the server adds more languages, district areas, and change-only files.
- **Aggregator overlap.** DWD's warnings are also in [MeteoAlarm](../eu/meteoalarm.md).
- **Text products.** https://opendata.dwd.de/weather/alerts/txt/ holds plain-text bulletins, which have no separate fields.
- **Data feed vs viewer.** https://www.dwd.de/warnungen is the public warning page, not the feed.
- **Checked against live data:** 22 December 2026 (32 to 40 active messages depending on the folder, all level 1). Levels 2 to 4 were not seen live.

---

## Official documentation
- CAP profile (German, v2.1.14): https://www.dwd.de/DE/leistungen/opendata/help/warnungen/cap_dwd_profile_de_pdf_2_1_14.pdf?__blob=publicationFile&v=3
- Product overview (English, 2020): https://www.dwd.de/DE/leistungen/opendata/help/warnungen/dwd_warnings_products_overview_en_pdf.pdf?__blob=publicationFile&v=4
