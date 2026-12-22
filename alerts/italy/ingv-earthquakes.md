# INGV Earthquakes (Italy)

## What this is
Italy's National Institute of Geophysics and Volcanology (INGV) locates earthquakes in Italy and nearby, day and night, and publishes them through a standard earthquake search service. Larger earthquakes elsewhere in the world are included too.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Istituto Nazionale di Geofisica e Vulcanologia (INGV)
- **Country / region:** Italy and nearby, plus larger earthquakes worldwide
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes, including those near Etna, Vesuvius, and Campi Flegrei
- **Alert types:** Event reports, which are revised as more data comes in
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, tsunami alerts, and volcano alert levels

---

## Alert content and format
- **Format(s):** Pipe-separated text, GeoJSON, QuakeML, and KML
- **CAP version and profile:** Not CAP. The search service follows the international FDSN standard.
- **Languages:** Mainly Italian place names
- **How areas are given:** A point, with depth
- **Key fields:** `eventId`, `time` (UTC), `mag`, `magType`, `author`, `place`, `type`, and `version`, with depth as the third coordinate in GeoJSON
- **Updates and cancellations:** `version` goes up when an event is revised. How removed events are shown was not checked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Search service:** `https://webservices.ingv.it/fdsnws/event/1/query`
  - Example, GeoJSON: https://webservices.ingv.it/fdsnws/event/1/query?starttime=2026-12-15&minmagnitude=2&format=geojson
  - Example, text: https://webservices.ingv.it/fdsnws/event/1/query?starttime=2026-12-15&minmagnitude=2&format=text
- **Push delivery:** None
- **Polling and rate limits:** Replies can be stored for 60 seconds, so there is no gain in asking more often. Very large requests are refused.
- **Archive depth:** Back to at least January 1985
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit INGV

---

## Notes
- **Automatic results.** Events with the author `SURVEY-INGV-A` appear to be automatic; most events use `SURVEY-INGV`.
- **Most events are small.** Only 43 of the 284 events in one week were magnitude 2 or higher.
- **Checked against live data:** 22 December 2026 (newest event about 50 minutes old).

---

## Official documentation
- Search service: https://webservices.ingv.it/fdsnws/event/1/
- Public earthquake list: https://terremoti.ingv.it/en
- FDSN web service standard: https://www.fdsn.org/webservices/
