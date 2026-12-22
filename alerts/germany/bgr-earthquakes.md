# BGR Earthquakes (Germany)

## What this is
The Federal Institute for Geosciences and Natural Resources (BGR) locates earthquakes in and around Germany and publishes them through a standard earthquake search service. It is the national source, and includes many small local events.

These are **reports of earthquakes that have already happened, not warnings**. For faster worldwide reports, see [GEOFON](./geofon-earthquakes.md).

---

## Who issues it
- **Issuing authority:** Bundesanstalt für Geowissenschaften und Rohstoffe (BGR)
- **Country / region:** Germany and neighbouring countries
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes, mining explosions, and induced or triggered events, labelled by type
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings

---

## Alert content and format
- **Format(s):** Pipe-separated text and QuakeML
- **CAP version and profile:** Not CAP. The search service follows the international FDSN standard.
- **Languages:** English
- **How areas are given:** A point, with depth
- **Key fields:** Text output gives event ID, time (UTC), latitude, longitude, depth, magnitude type, magnitude, location name (country or region), and event type
- **Updates and cancellations:** Not documented
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Search service:** `https://eida.bgr.de/fdsnws/event/1/query`
  - Example, magnitude 2 and up since a given date: https://eida.bgr.de/fdsnws/event/1/query?starttime=2026-12-01&minmagnitude=2&format=text&orderby=time
- **Push delivery:** None
- **Update frequency:** BGR describes its earthquake web service as updated once a day, with new events included by the next day at the latest
- **Polling and rate limits:** None found
- **Archive depth:** Recent events, plus historical ones going back to the year 813
- **Licence:** **Not stated for this service.** BGR's German Earthquake Catalogue is published under GeoNutzV, the German government's open geodata terms. **TBD:** whether that covers the search service too.
- **Redistribution conditions:** Credit BGR, Hannover

---

## Notes
- **Not for immediate alerts.** The newest event was about 24 hours old when checked.
- **Filter by event type.** Many entries are not natural earthquakes. In December 2026, mining explosions and induced events were common, and some entries had no type.
- **GeoJSON is not offered.** A request for `format=json` returned an error.
- **Checked against live data:** 22 December 2026.

---

## Official documentation
- Search service: https://eida.bgr.de/fdsnws/event/1/
- Recent earthquakes: https://www.bgr.bund.de/EN/Themen/Kernwaffenteststopp-Geogefahren/Erdbebendienst_Bund/Aktuelle-Erdbeben/aktuelle-erdbeben_node.html
- FDSN web service standard: https://www.fdsn.org/webservices/
