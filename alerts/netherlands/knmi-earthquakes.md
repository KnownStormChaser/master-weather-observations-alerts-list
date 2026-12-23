# KNMI Earthquakes (Netherlands)

## What this is
KNMI also runs the Dutch seismic network. It publishes earthquakes in and around the Netherlands through a standard earthquake search service, including those caused by gas extraction in Groningen.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Koninklijk Nederlands Meteorologisch Instituut (KNMI)
- **Country / region:** Netherlands and nearby areas, and the north-eastern Caribbean around the Dutch islands there
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Natural earthquakes, and those caused by human activity. Quarry blasts are also listed.
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings and tsunami alerts

---

## Alert content and format
- **Format(s):** QuakeML, pipe-separated text, CSV, and JSON
- **CAP version and profile:** Not CAP. The service follows the international FDSN standard.
- **Languages:** English field names, with some Dutch place names
- **How areas are given:** A point, with depth
- **Key fields:** `Time` (UTC), `Latitude`, `Longitude`, `Depth/km`, `Magnitude`, `MagType`, `EventLocationName`, and `EventType`
- **Updates and cancellations:** The service cannot search by update time. How removed events are shown was not checked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Search service:** `https://rdsa.knmi.nl/fdsnws/event/1/query`
  - Latest 100 events, text: https://rdsa.knmi.nl/fdsnws/event/1/query?format=text&limit=100
  - Example, JSON: https://rdsa.knmi.nl/fdsnws/event/1/query?starttime=2026-12-10T00:00:00&format=json
- **Push delivery:** None
- **Update frequency:** TBD
- **Polling and rate limits:** None found
- **Archive depth:** The oldest event is from 1911
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit KNMI, and include the DOI given on the service page

---

## Notes
- **Filter by event type.** `earthquake` is a natural event, `induced or triggered event` is linked to human activity, and `quarry blast` is not an earthquake.
- **Many events are in the Caribbean.** To see only the European Netherlands, add limits such as `minlatitude=50&maxlatitude=54&minlongitude=3&maxlongitude=8`.
- **JSON uses `format=json`.** The value `geojson` returned an error.
- **The older files have ended.** The map files on `cdn.knmi.nl` and the earthquake datasets on the KNMI Data Platform stopped in January 2025.
- **Data feed vs viewer.** https://www.knmi.nl/nederland-nu/seismologie/aardbevingen is the public page.
- **Checked against live data:** 23 December 2026 (26 events since 1 December, the newest from 21 December).

---

## Official documentation
- Service page, licence, and how to cite: https://rdsa.knmi.nl/fdsnws/event/1/
- All KNMI seismic data services: https://rdsa.knmi.nl/
- FDSN web service standard: https://www.fdsn.org/webservices/
