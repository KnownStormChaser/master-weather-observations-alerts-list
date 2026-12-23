# ANEPC Active Incidents (Portugal)

## What this is
ANEPC, Portugal's national civil protection authority, publishes a live list of the incidents that emergency services are handling. It includes wildfires, floods, and landslides, along with other events such as road accidents.

These are **reports of incidents that are already happening, not warnings**.

---

## Who issues it
- **Issuing authority:** Autoridade Nacional de Emergência e Proteção Civil (ANEPC)
- **Country / region:** Mainland Portugal
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** All kinds of incidents, natural and other
- **Alert types:** Incident reports with a status
- **Level or colour system:** No severity level. Each incident has a status, such as dispatched, in progress, being resolved, or being monitored.
- **Typical lead time:** None
- **Not included:** Evacuation orders, public safety warnings, Madeira, and the Azores

---

## Alert content and format
- **Format(s):** GeoJSON and JSON (ArcGIS map layer)
- **CAP version and profile:** Not CAP
- **Languages:** Portuguese
- **How areas are given:** A point, with municipality and parish names
- **Key fields:** `Numero` (incident number), `Natureza` (type, with a code), `EstadoOcorrencia` (status), `DataInicioOcorrencia` (start), `Concelho` (municipality), `Operacionais` (number of responders), `MeiosTerrestres` and `MeiosAereos` (vehicles and aircraft), and `DataDosDados` (data time)
- **Updates and cancellations:** The list shows current incidents only. Closed ones are removed.
- **Test messages:** TBD

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **All active incidents, GeoJSON:** https://services-eu1.arcgis.com/VlrHb7fn5ewYhX6y/arcgis/rest/services/OcorrenciasSite/FeatureServer/0/query?where=1%3D1&outFields=*&outSR=4326&f=geojson
  - **Layer details:** https://services-eu1.arcgis.com/VlrHb7fn5ewYhX6y/arcgis/rest/services/OcorrenciasSite/FeatureServer/0
- **Push delivery:** None
- **Update frequency:** Every few minutes. The data was about two minutes old when checked.
- **Polling and rate limits:** Up to 2,000 records for each request
- **Archive depth:** None in this layer
- **Licence:** Not stated on the layer. ANEPC lists its open incidents on the national [open data portal](https://dados.gov.pt/pt/datasets/60d36765078190811474dcbc/) under CC BY, but the links there are out of date.
- **Redistribution conditions:** Credit ANEPC

---

## Notes
- **Filter by type.** `Natureza` starts with a code. Floods were `1101 - Cheia` and landslides `3313 - Movimento de massa` when checked.
- **Wildfires were not seen.** None were active when checked, so their exact codes still need to be confirmed.
- **Some entries are not incidents nearby.** The list also has long-running support operations and missions abroad.
- **Check `DataDosDados`.** Other users report that the feed has frozen in the past while still answering normally.
- **This address is not documented.** ANEPC marks the layer as public and authoritative, but does not describe it as a data service, so it could change.
- **Data feed vs viewer.** https://prociv.gov.pt/pt/ocorrencias/ is the public page.
- **Checked against live data:** 23 December 2026 (29 active incidents).

---

## Official documentation
- No official description of this layer was found
- Open data portal listing (Portuguese): https://dados.gov.pt/pt/datasets/60d36765078190811474dcbc/
