# Swiss Seismological Service Earthquakes

## What this is
The Swiss Seismological Service (SED) at ETH Zurich is the federal agency for earthquakes. It publishes earthquakes in Switzerland and nearby areas through a standard earthquake search service, once a seismologist has checked them.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Swiss Seismological Service (SED) at ETH Zurich
- **Country / region:** Switzerland and nearby areas
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes, including those caused by human activity. Quarry blasts are also listed.
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. A significant earthquake appears within tens of minutes, after a manual check.
- **Not included:** Automatic first results, early warnings, and distant earthquakes

---

## Alert content and format
- **Format(s):** Pipe-separated text and QuakeML
- **CAP version and profile:** Not CAP. The service follows the international FDSN standard.
- **Languages:** Place names only
- **How areas are given:** A point, with depth
- **Key fields:** event ID, time (UTC), latitude, longitude, depth, magnitude and its type, place name, and event type
- **Updates and cancellations:** How revised or removed events are shown was not checked
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Search service:** `https://eida.ethz.ch/fdsnws/event/1/query`
  - Example, text: https://eida.ethz.ch/fdsnws/event/1/query?starttime=2026-12-15&format=text
  - Example, QuakeML: https://eida.ethz.ch/fdsnws/event/1/query?starttime=2026-12-15&format=xml
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** The full Swiss earthquake catalogue, from the year 250
- **Licence:** Not stated
- **Redistribution conditions:** TBD. Credit the Swiss Seismological Service (SED) at ETH Zurich.

---

## Notes
- **Filter out quarry blasts.** They made up 15 of the 55 events in the week checked. Look at the event type in the last column.
- **Most events are small.** Only 3 of the 55 events were magnitude 2 or higher.
- **No results is normal.** A search with no events returns status 204 and an empty page.
- **Data feed vs viewer.** https://www.seismo.ethz.ch/en/ is the public site.
- **Checked against live data:** 22 December 2026 (newest event from 21 December).

---

## Official documentation
- Web services: https://www.seismo.ethz.ch/en/knowledge/earthquake-data-and-analysis-tools/fdsn-web-services/
- FDSN web service standard: https://www.fdsn.org/webservices/
