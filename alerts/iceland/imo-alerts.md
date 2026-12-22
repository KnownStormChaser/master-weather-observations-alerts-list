# Icelandic Met Office Alerts (CAP)

## What this is
The Icelandic Meteorological Office (IMO, Veðurstofa Íslands) publishes its official weather and landslide warnings as CAP messages. Its open CAP API offers an RSS feed, the messages in XML or JSON, and an archive going back to 2017.

This is the **issuer's own feed**. IMO's volcano alert levels and earthquake data have their own APIs: see [volcanoes](./imo-volcanoes.md) and [earthquakes](./imo-earthquakes.md).

---

## Who issues it
- **Issuing authority:** Icelandic Meteorological Office
- **Country / region:** Iceland
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Wind, snow storms, rain, and landslides were found in the archive for the second half of 2026. Others may be used at other times.
- **Alert types:** Warnings
- **Level or colour system:** Yellow, orange, and red, in a `Color` parameter. Yellow was marked `Moderate` and orange `Severe` in almost every message checked.
- **Typical lead time:** Not stated
- **Not included:** Avalanche forecasts and volcano alert levels

---

## Alert content and format
- **Format(s):** CAP XML, JSON, and an RSS index
- **CAP version and profile:** CAP 1.2. A separate set of requests gives the same alerts in MeteoAlarm's profile.
- **Languages:** Icelandic (`is-IS`) and English (`en-US`), as separate `info` blocks in the same message. For the RSS feed, choose with the `language` parameter.
- **How areas are given:** Polygons, with the name of the forecast region
- **Key fields:** `event`, `category` (`Met` or `Geo`), `severity`, `onset`, `expires`, `headline`, `description`, and the `Color` parameter
- **Updates and cancellations:** `Update` messages name the earlier one in `references`. No `Cancel` message was found among 377 messages, so rely on `expires` and on the list of active alerts.
- **Test messages:** None seen

> **Do not use `responseType` here.** Most live warnings are marked `AllClear` (318 of 377 checked), a value that normally means the danger is over. In Iceland's feed it does not. The same value does mark ended warnings in some other feeds, such as [DWD](../germany/dwd-warnings.md).

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **All active alerts (RSS):** https://api.vedur.is/cap/capbroker/active/feed/all
  - **Weather only (RSS):** https://api.vedur.is/cap/capbroker/active/feed/met
  - **Geological only, such as landslides (RSS):** https://api.vedur.is/cap/capbroker/active/feed/geo
  - **All active alerts, full details (JSON):** https://api.vedur.is/cap/capbroker/active/detailed/all
  - **Address in the WMO Register:** https://api.vedur.is/cap/v1/capbroker/active/feed/met
- **One message:** `https://api.vedur.is/cap/capbroker/sender/{sender}/identifier/{identifier}/sent/{sent}/xml` (or `/json`)
- **Other requests:** by location and distance, by date range, and a list of forecast regions
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** Back to September 2017, by date range, e.g., https://api.vedur.is/cap/capbroker/sent/from/2026/12/1/to/2026/12/22/category/all
- **Licence:** CC BY 4.0
- **Redistribution conditions:** IMO asks users to name the Icelandic Meteorological Office and the date the data was downloaded, and to describe any changes

---

## Notes
- **Use `all`, not only `met`.** The feed listed in the WMO Register covers weather only, so it leaves out landslide warnings.
- **An empty feed is normal.** No alerts were active when checked. The JSON address then returns an empty reply (HTTP 204).
- **Two paths work.** The addresses with and without `/v1/` both answered. The current documentation uses the one without.
- **Aggregator overlap.** IMO's weather warnings are also in [MeteoAlarm](../eu/meteoalarm.md). When checked, its feed for Iceland still listed four snow storm warnings that had expired more than a day earlier.
- **Data feed vs viewer.** https://en.vedur.is/ is the public site.
- **Checked against live data:** 22 December 2026 (no active alerts; 377 archived messages from July to December 2026: 336 weather and 41 landslide). No red warning was among them.

---

## Official documentation
- API documentation (choose "CAP"): https://api.vedur.is/
- Terms of use: https://en.vedur.is/about-imo/the-web/conditions
