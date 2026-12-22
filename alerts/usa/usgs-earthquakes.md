# USGS Earthquake Feeds

## What this is
The US Geological Survey (USGS) publishes details of earthquakes within minutes of their being detected. The feeds cover **the whole world**, with the most complete coverage in the United States.

These are **notifications of earthquakes that have already happened, not warnings**. Larger events also get a colour-coded estimate of their likely impact. The US early warning system, ShakeAlert, is separate and is not open; see [What's intentionally missing](../README.md#whats-intentionally-missing-for-now).

---

## Who issues it
- **Issuing authority:** US Geological Survey, Earthquake Hazards Program, with regional seismic networks
- **Country / region:** Global
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes. Other seismic events, such as quarry blasts, can appear and are marked in the `type` field.
- **Alert types:** Event reports, which are revised as more data comes in
- **Level or colour system:** The `alert` field gives the PAGER estimate of losses. It is empty for most smaller earthquakes.

| Level | Estimated deaths | Estimated economic losses (USD) |
|---|---|---|
| Green | 0 | Under $1 million |
| Yellow | 1–99 | $1 million to $100 million |
| Orange | 100–999 | $100 million to $1 billion |
| Red | 1,000 or more | Over $1 billion |

The overall level is the higher of the two estimates.

- **Typical lead time:** None. Reports come after the event, and many outside the US take 15 minutes or longer.
- **Not included:** Tsunami alerts. See [NOAA Tsunami Warning Centers](./noaa-tsunami.md).

---

## Alert content and format
- **Format(s):** GeoJSON (recommended for software), Atom, CSV, KML, and QuakeML
- **CAP version and profile:** Not CAP. The GeoJSON fields are described in the documentation below.
- **Languages:** English
- **How areas are given:** A point: longitude, latitude, and depth in km
- **Key fields:** `mag`, `place`, `time`, `updated`, `alert` (PAGER level), `mmi` (estimated shaking), `sig` (significance), and `status` (`automatic` or `reviewed`)
- **Updates and cancellations:** Events are revised in place. Compare `updated` to find changes, and match events by `ids` as well as `id`, because the main ID can change. A deleted event simply disappears from the feed.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/{LEVEL}_{PERIOD}.geojson`
  - `{LEVEL}`: `significant`, `4.5`, `2.5`, `1.0`, or `all`
  - `{PERIOD}`: `hour`, `day`, `week`, or `month`
  - Example: https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_day.geojson
- **Custom searches and history:** https://earthquake.usgs.gov/fdsnws/event/1/ (up to 20,000 events per request)
- **Push delivery:** Email only, through the Earthquake Notification Service
- **Polling and rate limits:** Feeds are refreshed every minute, so there is no benefit in checking more often. Requests are rate-limited; going over returns error 429. USGS asks automated tools to use the feeds rather than the search service.
- **Archive depth:** 30 days in the feeds; the full catalogue through the search service
- **Licence:** Public domain (US government work). USGS asks for credit, e.g., "Credit: U.S. Geological Survey".
- **Redistribution conditions:** None beyond the requested credit

---

## Scope note
This feed reports events rather than issuing warnings. It is included because official earthquake warnings are rarely open data, and because the PAGER level gives an official measure of impact.

---

## Notes
- **The `tsunami` field is not a tsunami alert.** A value of `1` only means a large earthquake in an ocean region. USGS refers users to tsunami.gov.
- **Early values change.** The first magnitude and location are often automatic. Check `status` and `updated`.
- **Canada.** [Earthquakes Canada](../canada/nrcan-earthquakes.md) is the official source for Canadian earthquakes.
- **Checked against live data:** 22 December 2026.

---

## Official documentation
- Feed overview: https://earthquake.usgs.gov/earthquakes/feed/
- GeoJSON format: https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php
- Field definitions: https://earthquake.usgs.gov/data/comcat/data-eventterms.php
- Search service: https://earthquake.usgs.gov/fdsnws/event/1/
- PAGER: https://earthquake.usgs.gov/data/pager/
- Copyright and credit: https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits
