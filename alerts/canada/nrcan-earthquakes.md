# Earthquakes Canada (NRCan)

## What this is
Earthquakes Canada, part of Natural Resources Canada (NRCan), locates earthquakes in and near Canada and publishes them as an Atom feed and through a standard earthquake search service. It is the official source of earthquake information for Canada.

These are **notifications of earthquakes that have already happened, not warnings**. Canada's Earthquake Early Warning system is separate: its public alerts are sent through [Alert Ready](./alert-ready.md).

---

## Who issues it
- **Issuing authority:** Natural Resources Canada, Canadian Hazards Information Service
- **Country / region:** Canada and nearby parts of the United States and oceans
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes. Events linked to mining or industry are included and labelled.
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, tsunami alerts, and earthquakes elsewhere in the world

---

## Alert content and format
- **Format(s):** Atom with GeoRSS points; pipe-separated text and QuakeML (search service)
- **CAP version and profile:** Not CAP. The search service follows the international FDSN standard.
- **Languages:** Separate English and French Atom feeds. The search service gives place names in both languages in the same field.
- **How areas are given:** A point, with depth
- **Key fields:** Text output gives event ID, time (UTC), latitude, longitude, depth, magnitude type, magnitude, and location
- **Updates and cancellations:** Not documented. Compare events by ID (e.g., `ca2026zfir`).
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Last 30 days (Atom, English):** https://www.earthquakescanada.nrcan.gc.ca/cache/earthquakes/canada-en.atom
  - **Last 30 days (Atom, French):** https://www.earthquakescanada.nrcan.gc.ca/cache/earthquakes/canada-fr.atom
  - **Search service:** `https://www.earthquakescanada.nrcan.gc.ca/fdsnws/event/1/query`
  - Example, magnitude 3 and up: https://www.earthquakescanada.nrcan.gc.ca/fdsnws/event/1/query?format=text&starttime=2026-12-15&minmagnitude=3
- **Push delivery:** None for data
- **Polling and rate limits:** None found in the documentation
- **Archive depth:** 30 days in the Atom feed; back to 1985 through the search service
- **Licence:** **Not stated on the live feeds.** NRCan's historical earthquake datasets are published on Canada's open data portal. **TBD:** whether the same open licence covers the live feeds.
- **Redistribution conditions:** NRCan asks users to cite "Natural Resources Canada (1985). Canadian National Earthquake Database", with the DOI on its citation page

---

## Scope note
This feed reports events rather than issuing warnings. It is included for the same reason as the [USGS earthquake feeds](../usa/usgs-earthquakes.md): official warnings are rarely open data.

---

## Notes
- **Use the event time, not `updated`.** In the Atom feed, the `updated` value of the entries checked was midnight on the day of the event. The real time is in the entry title, or in the search service.
- **Many events are tiny.** Magnitudes from 0.2 to 4.4 appeared in one week. Filter by magnitude for alerting.
- **Filter by type.** The Atom category separates known earthquakes from known mining events and suspected industry-related events.
- **GeoJSON is not offered.** Requests for `format=json` or `format=geojson` return an error.
- **Compared with USGS.** The [USGS feeds](../usa/usgs-earthquakes.md) are easier to use in software and include impact estimates. This source is the official one for Canada and includes many small Canadian events.
- **Checked against live data:** 22 December 2026 (263 events in the Atom feed).

---

## Official documentation
- Recent earthquakes: https://www.earthquakescanada.nrcan.gc.ca/recent/index-en.php
- Earthquake Early Warning: https://www.earthquakescanada.nrcan.gc.ca/eew-asp/system-en.php
- Citation: https://www.earthquakescanada.nrcan.gc.ca/cite-en.php
- FDSN web service standard: https://www.fdsn.org/webservices/
