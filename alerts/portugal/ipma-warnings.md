# IPMA Weather Warnings (Portugal)

## What this is
IPMA is Portugal's national weather service. Its open data service has one JSON file with the current weather warnings for mainland Portugal, Madeira, and the Azores. The same warnings are sent to [MeteoAlarm](../eu/meteoalarm.md), which carries them as CAP.

---

## Who issues it
- **Issuing authority:** Instituto Português do Mar e da Atmosfera (IPMA)
- **Country / region:** Portugal, including Madeira and the Azores
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Rough seas, wind, rain, snow, thunderstorms, fog, cold, and heat
- **Alert types:** Warnings
- **Level or colour system:** Yellow, orange, and red. Green means no warning.
- **Typical lead time:** Up to 3 days
- **Not included:** River floods, forest fire danger, earthquakes, and tsunamis

---

## Alert content and format
- **Format(s):** JSON
- **CAP version and profile:** Not CAP. Use [MeteoAlarm](../eu/meteoalarm.md) for CAP versions.
- **Languages:** Portuguese
- **How areas are given:** Three-letter area codes, with no shapes. There is one for each mainland district, four for Madeira, and three for the Azores.
- **Key fields:** `awarenessTypeName` (hazard), `awarenessLevelID` (level), `idAreaAviso` (area), `startTime`, `endTime`, and `text` (description)
- **Updates and cancellations:** The file shows only the current state. There are no alert numbers or issue times.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes, for non-profit use
- **Is the data downloadable?** Yes
- **Access tier:** Open with restrictions (no account, but non-profit use only)
- **Primary access:**
  - **Warnings:** https://api.ipma.pt/open-data/forecast/warnings/warnings_www.json
  - **Area codes and names:** https://api.ipma.pt/open-data/distrits-islands.json
- **Push delivery:** None
- **Update frequency:** Not stated for warnings
- **Polling and rate limits:** None found
- **Archive depth:** None in this file
- **Licence:** IPMA's own [terms of use](https://api.ipma.pt/)
- **Redistribution conditions:** Free for personal or public use that is not for profit. Credit IPMA, and use its logo with a link when showing its data on a web page. IPMA also asks users to email webmaster@ipma.pt and say what they use the data for.

---

## Notes
- **Filter out green entries.** The file lists every hazard for every area, even with no warning. Only 7 of the 207 entries were real warnings when checked.
- **Times have no time zone in the file.** IPMA's website shows its warnings in UTC.
- **Maps need area shapes.** IPMA's website uses GeoJSON files with the same area codes for its own map, such as [this one for the mainland](https://www.ipma.pt/bin/file.data/po-ww.geojson). They are not part of the documented service.
- **Data feed vs viewer.** https://www.ipma.pt/pt/otempo/prev-sam/ is the public map.
- **Checked against live data:** 23 December 2026 (seven yellow warnings, matching MeteoAlarm's count).

---

## Official documentation
- Open data service and terms (Portuguese): https://api.ipma.pt/
