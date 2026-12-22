# Vigicrues Flood Warnings (France)

## What this is
Vigicrues is the French government's river flood warning service. It gives a colour from green to red for each section of the main rivers in mainland France, for the next 24 hours. The levels and river lines are open as a GeoJSON file.

---

## Who issues it
- **Issuing authority:** Vigicrues network – the central service (SCHAPI / Service Central Vigicrues) and regional flood forecasting services, under the ministry responsible for the environment
- **Country / region:** Mainland France and Corsica
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Flooding of the main rivers
- **Alert types:** Colour level for each river section
- **Level or colour system** (`NivInfViCr`): 1 = green, 2 = yellow, 3 = orange, 4 = red
- **Typical lead time:** Next 24 hours
- **Not included:** Small rivers, flash floods, surface flooding, and coastal flooding

---

## Alert content and format
- **Format(s):** GeoJSON, JSON, and RSS
- **CAP version and profile:** Not CAP
- **Languages:** French
- **How areas are given:** Lines for river sections, with simplified shapes
- **Key fields:** `LbEntCru` (section name), `CdEntCru` (section code), and `NivInfViCr` (level). The issue time, `DtHrInfoVigiCru`, is at the end of the file.
- **Updates and cancellations:** Each new issue replaces the last one
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **River sections with levels (GeoJSON):** https://www.vigicrues.gouv.fr/services/1/InfoVigiCru.geojson
  - **RSS, sections with a warning:** https://www.vigicrues.gouv.fr/territoire/rss
- **Other data:** The same API has river sections, gauges, water levels, and forecasts in JSON. See the documentation.
- **Push delivery:** None
- **Update frequency:** Twice a day, at about 10:00 and 16:00 Paris time, and more often during floods
- **Polling and rate limits:** None found. The RSS feed suggests every 15 minutes.
- **Archive depth:** Current levels only
- **Licence:** Licence Ouverte 2.0 (similar to CC BY)
- **Redistribution conditions:** Credit Vigicrues as the source

---

## Notes
- **Ignore the dates on each section.** `DhCEntCru` and `DhMEntCru` are about the river section itself and can be years old. Use `DtHrInfoVigiCru`.
- **Flood colours also appear in Vigilance.** [Météo-France Vigilance](./meteofrance-vigilance.md) shows the level for each department, under hazard 4.
- **Vigicrues Flash is separate.** This automatic flash flood service for smaller rivers is offered to local authorities and network operators, not as open data.
- **Data feed vs viewer.** https://www.vigicrues.gouv.fr/ is the public map.
- **Checked against live data:** 22 December 2026 (348 river sections, all green). Higher levels were not seen.

---

## Official documentation
- API documentation (French): https://www.vigicrues.gouv.fr/services/v1.1
- Dataset page (French): https://www.data.gouv.fr/datasets/troncons-de-cours-deau-vigicrues-simplifies-avec-niveau-de-vigilance-crues-2
