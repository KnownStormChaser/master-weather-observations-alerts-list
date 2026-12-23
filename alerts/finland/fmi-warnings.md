# FMI Weather Warnings (Finland)

## What this is
The Finnish Meteorological Institute (FMI) publishes its official weather warnings as CAP messages. They cover land and sea areas, for up to five days ahead. The feeds come in Atom and RSS, and FMI also keeps an open archive back to 2020.

This is the **issuer's own feed**. River flood warnings come from a separate agency: see [Syke](./syke-floods.md).

---

## Who issues it
- **Issuing authority:** Finnish Meteorological Institute (Ilmatieteen laitos)
- **Country / region:** Finland and nearby Baltic Sea areas
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered (`eventCode` values):**
  - **Land:** `wind`, `thunderstorm`, `rain`, `trafficWeather`, `pedestrianSafety` (slippery pavements), `coldWeather`, `hotWeather`, `forestFireWeather`, `uvNote`
  - **Sea:** `seaWind`, `seaWaveHeight`, `seaWaterHeight` (high or low sea level), `seaIcing` (ice on ships), `seaThunderstorm`
- **Alert types:** Warnings, with a colour level
- **Level or colour system** (`color` parameter):
  - **Yellow:** dangerous weather may occur (`Moderate`)
  - **Orange:** dangerous weather (`Severe`)
  - **Red:** very dangerous weather (`Extreme`). FMI says that red is very rare.
- **Typical lead time:** Up to five days. The threshold is higher for days 2 to 5, so some warnings appear only in the last 24 hours.
- **Not included:** River floods, avalanche forecasts, and emergency warnings sent to phones

---

## Alert content and format
- **Format(s):** CAP XML, with Atom and RSS feeds. The Atom feed holds the full CAP messages. The RSS feed has only a title, a short text, and a link to each CAP file.
- **CAP version and profile:** CAP 1.2, with [FMI's own profile](https://alerts.fmi.fi/cap/profile/current/) (version 1.1.0). It builds on the same Nordic profile that [MET Norway](../norway/met-alerts.md) uses.
- **Languages:** Finnish (`fi-FI`), Swedish (`sv-FI`), and English (`en-GB`), as separate `info` blocks in every CAP message. Only the titles and short texts differ between the three language versions of a feed.
- **How areas are given:** Polygons, plus codes where one exists: `ISO 3166-2` (region), `FI-kuntanumero` (municipality), or `METAREA` (sea area)
- **Key fields:** `eventCode`, `severity`, `certainty`, `onset`, `expires`, and the parameters `color`, `probability`, `eventCause`, `typicalImpacts`, `windIntensity`, `waveHeight`, `precipitation`, and `temperature`
- **Updates and cancellations:** `Update` and `Cancel` messages name the earlier ones in `references`. A `Cancel` message has a title starting with "REMOVED:", keeps its old colour and `severity`, and has no `onset` or `expires`.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Active alerts, Atom with full CAP messages (recommended):**
  - English: https://alerts.fmi.fi/cap/feed/atom_en-GB.xml
  - Finnish: https://alerts.fmi.fi/cap/feed/atom_fi-FI.xml
  - Swedish: https://alerts.fmi.fi/cap/feed/atom_sv-FI.xml
- **Active alerts, RSS index of CAP files (listed in the WMO Register):**
  - English: https://alerts.fmi.fi/cap/feed/rss_en-GB.rss
  - Finnish: https://alerts.fmi.fi/cap/feed/rss_fi-FI.rss
  - Swedish: https://alerts.fmi.fi/cap/feed/rss_sv-FI.rss
- **Push delivery:** None found
- **Update frequency:** Normally every 3 hours, and at other times if needed
- **Polling and rate limits:** None found for this service. It supports `If-None-Match`, so you can skip the download when nothing has changed.
- **Archive depth:** From 29 June 2020, in folders by year and day
  - CAP files: https://alerts.fmi.fi/cap/2026/
  - Past versions of the feeds: https://alerts.fmi.fi/cap/feed/2026/
- **Licence:** CC BY 4.0, stated in the feeds
- **Redistribution conditions:** Credit the Finnish Meteorological Institute, link to the licence, and note any changes

---

## Notes
- **Atom or RSS?** Both listed the same four warnings when checked. Atom saves you from downloading each CAP file, but it is larger: about 765 KB, or 250 KB compressed, against 4 KB for RSS.
- **One Atom feed is enough.** Each one already has the text in all three languages.
- **Watch for `Cancel`.** In the feeds checked from 16 to 18 December 2026, each cancelled warning appeared in one version of the feed and was gone from the next. Also treat a warning as ended if it is no longer in the feed.
- **Use `eventCode`, not `event`.** FMI's documentation says that the wording of `event` can change.
- **An empty feed is normal,** but not common. The last feed of the day was empty on 11 of the first 357 days of 2026.
- **Most warnings are yellow.** No red warning was in the last feed of any day in 2026, up to 23 December.
- **Aggregator overlap.** These warnings are also in [MeteoAlarm](../eu/meteoalarm.md), but not always all of them. When checked, its Atom feed for Finland had two of the four active warnings.
- **Data feed vs viewer.** https://en.ilmatieteenlaitos.fi/warnings is the public map.
- **Checked against live data:** 23 December 2026 (four active warnings: three traffic weather and one sea wind, all yellow).

---

## Recent version history
- **October 2025** — area shapes simplified, which made the Atom feed and CAP files much smaller. The CAP profile did not change.
- **CAP profile 1.1.0** — the English name of `forestFireWeather` changed from forest fire to wildfire, and `grassFireWeather` was removed. The changelog gives no date.

---

## Official documentation
- CAP profile: https://alerts.fmi.fi/cap/profile/current/
- About the warnings: https://en.ilmatieteenlaitos.fi/information-on-warnings
- Open data changelog: https://en.ilmatieteenlaitos.fi/open-data-changelog
- Licence: https://en.ilmatieteenlaitos.fi/open-data-licence
