# BGS Earthquakes (UK)

## What this is
The British Geological Survey (BGS) locates earthquakes in and around the UK and publishes them as RSS feeds with coordinates (GeoRSS) and as KML. There are separate feeds for UK earthquakes, earthquakes caused by human activity in the UK, and large earthquakes worldwide.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** British Geological Survey
- **Country / region:** United Kingdom and nearby seas, plus large earthquakes worldwide
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes, including induced ones
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings and tsunami alerts

---

## Alert content and format
- **Format(s):** RSS 2.0 with coordinates, and KML
- **CAP version and profile:** Not CAP
- **Languages:** English
- **How areas are given:** A point (`geo:lat` and `geo:long`)
- **Key fields:** `geo:lat`, `geo:long`, and `pubDate` (time of the earthquake). **Magnitude and depth are only in the text** of `description`, in a fixed layout.
- **Updates and cancellations:** Not documented
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **UK earthquakes (RSS):** https://quakes.bgs.ac.uk/feeds/MhSeismology.xml
  - **UK earthquakes (KML):** https://quakes.bgs.ac.uk/feeds/recent_uk_events.kml
  - **UK induced earthquakes (RSS):** https://earthquakes.bgs.ac.uk/feeds/MhInduced.xml
  - **Worldwide (RSS):** https://quakes.bgs.ac.uk/feeds/WorldSeismology.xml
  - **Worldwide (KML):** https://quakes.bgs.ac.uk/feeds/recent_world_events.kml
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** About two months in the UK feed when checked
- **Licence:** Open Government Licence. Attribution: "Contains British Geological Survey materials © UKRI [year]".
- **Redistribution conditions:** None stated beyond credit

---

## Notes
- **"Alert" in the title is not a warning.** Every item is titled "UK Earthquake alert", even for very small events.
- **Most events are tiny.** Filter by magnitude for alerting.
- **Time zone.** `pubDate` has no time zone. Earthquake times are normally in UTC, but the feed does not say so (**TBD**).
- **Compared with others.** The [USGS](../usa/usgs-earthquakes.md) and [GEOFON](../germany/geofon-earthquakes.md) feeds are better for worldwide earthquakes. This one is the official source for small UK events.
- **Checked against live data:** 22 December 2026 (48 events in the UK feed).

---

## Official documentation
- Data feeds and terms: https://earthquakes.bgs.ac.uk/feeds/feeds.html
- GeoRSS feeds: https://www.bgs.ac.uk/data/services/georss.html
