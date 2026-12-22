# GEOFON Earthquakes (GFZ)

## What this is
GEOFON is the earthquake service of the GFZ Helmholtz Centre for Geosciences, a national research centre in Potsdam, Germany. It publishes the location and magnitude of earthquakes **worldwide** in near real time, as RSS, GeoJSON, and through a standard search service.

These are **reports of earthquakes that have already happened, not warnings**. For small earthquakes in Germany, see [BGR](./bgr-earthquakes.md).

---

## Who issues it
- **Issuing authority:** GFZ Helmholtz Centre for Geosciences, using data from partner networks
- **Country / region:** Global
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes
- **Alert types:** Event reports, which are revised as more data comes in
- **Level or colour system:** None. A status shows how far each event has been checked:
  - **A:** automatic, not reviewed
  - **C:** automatic, then confirmed by a person
  - **M:** manually revised
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, tsunami alerts, and impact estimates

---

## Alert content and format
- **Format(s):** GeoJSON, RSS, pipe-separated text, and QuakeML
- **CAP version and profile:** Not CAP. The search service follows the international FDSN standard.
- **Languages:** English
- **How areas are given:** A point, with depth
- **Key fields:** GeoJSON gives `id`, `mag`, `magType`, `place`, `status`, `time` (UTC), and `url`, with depth as the third coordinate
- **Updates and cancellations:** Values can change often in the first minutes. How removed events are shown is not documented.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **GeoJSON:** https://geofon.gfz.de/eqinfo/list.php?fmt=geojson (add `&nmax=` to set the number of events)
  - **RSS, last 20 events:** https://geofon.gfz.de/eqinfo/list.php?fmt=rss
  - **Search service:** `https://geofon.gfz.de/fdsnws/event/1/query`
  - Example, magnitude 5 and up: https://geofon.gfz.de/fdsnws/event/1/query?starttime=2026-12-15&minmagnitude=5&format=text&orderby=time
- **Push delivery:** None
- **Update frequency:** At most once a minute
- **Polling and rate limits:** Requests every few seconds are considered excessive and can lead to a block
- **Archive depth:** The search service returned events from August 2007 onward
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit GEOFON and the GFZ Helmholtz Centre for Geosciences, and its partner networks

---

## Notes
- **Automatic results can be wrong.** Use `status` to separate reviewed from automatic events.
- **Short outages.** The search service returned a few 502 errors when checked, then recovered. Build in retries.
- **Prefer GeoJSON to RSS.** The RSS feed puts time, position, depth, and status together in one text field.
- **Compared with USGS.** The [USGS feeds](../usa/usgs-earthquakes.md) also cover the world and add impact estimates. GEOFON is a useful independent second source.
- **Checked against live data:** 22 December 2026 (newest event about 1 hour 40 minutes old).

---

## Official documentation
- Earthquake list and FAQ: https://geofon.gfz.de/eqinfo/faq/
- Search service: https://geofon.gfz.de/fdsnws/event/1/
- FDSN web service standard: https://www.fdsn.org/webservices/
