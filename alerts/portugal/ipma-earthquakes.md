# IPMA Earthquakes (Portugal)

## What this is
IPMA runs Portugal's national seismic network. Its open data service has two JSON files with the last 30 days of earthquakes: one for the Azores, and one for the mainland and Madeira.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Instituto Português do Mar e da Atmosfera (IPMA)
- **Country / region:** Portugal and nearby areas, including the Azores and Madeira
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes
- **Alert types:** Event reports
- **Level or colour system:** None. The files give the magnitude, and the intensity for earthquakes that people felt.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, tsunami alerts, and volcano alert levels

---

## Alert content and format
- **Format(s):** JSON
- **CAP version and profile:** Not CAP
- **Languages:** Place names in Portuguese
- **How areas are given:** A point, with depth
- **Key fields:** `time` (UTC), `lat`, `lon`, `depth`, `magnitud`, `magType`, `obsRegion` (area), `sensed` (felt), `degree` (intensity), and `local` (place where it was felt)
- **Updates and cancellations:** `dataUpdate` shows when an event was updated. How removed events are shown was not checked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes, for non-profit use
- **Is the data downloadable?** Yes
- **Access tier:** Open with restrictions (no account, but non-profit use only)
- **Primary access:**
  - **Mainland and Madeira:** https://api.ipma.pt/open-data/observation/seismic/7.json
  - **Azores:** https://api.ipma.pt/open-data/observation/seismic/3.json
- **Push delivery:** None
- **Update frequency:** Hourly
- **Polling and rate limits:** None found
- **Archive depth:** 30 days
- **Licence:** IPMA's own [terms of use](https://api.ipma.pt/)
- **Redistribution conditions:** Free for personal or public use that is not for profit. Credit IPMA, and use its logo with a link when showing its data on a web page. IPMA also asks users to email webmaster@ipma.pt and say what they use the data for.

---

## Notes
- **Ignore magnitudes of -99.** This value means that no magnitude is available. Five events had it when checked.
- **Some `dataUpdate` values are not real.** Events in the Azores file can show the year 2099.
- **Numbers are stored as text.** Magnitudes and coordinates need converting.
- **Azores alerts.** The regional civil protection service publishes notices about felt earthquakes in its own [alert feed](./azores-alerts.md).
- **Data feed vs viewer.** https://www.ipma.pt/pt/geofisica/sismicidade/ is the public map.
- **Checked against live data:** 23 December 2026 (347 events in the two files, the newest about two hours before the last update).

---

## Official documentation
- Open data service and terms (Portuguese): https://api.ipma.pt/
