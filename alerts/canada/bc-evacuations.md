# British Columbia Evacuation Orders and Alerts

## What this is
The Government of British Columbia publishes the evacuation orders and alerts now in force across the province as open map data. Each record is a polygon with the event, hazard type, order or alert status, and issuing agency.

Local governments and First Nations issue the orders and alerts. The province collects them into one dataset, so this is an **official aggregator**. It covers evacuations only. For weather warnings, see [Environment Canada](./eccc-alerts.md); for public alerts of every kind, see [Alert Ready](./alert-ready.md).

---

## Who issues it
- **Issuing authorities:** Local governments and First Nations in British Columbia
- **Country / region:** British Columbia, Canada
- **Feed operator:** Government of British Columbia
- **Feed type:** Official aggregator
- **Contributing authorities:** Named in each record (`ISSUING_AGENCY`)

---

## Hazards and alert levels
- **Hazards covered:** Any hazard that leads to an evacuation. The documentation gives fire, flood, landslide, infrastructure damage, sinkhole, drought, heat, heavy snow, avalanche, tsunami, pandemic, tornado, and other as examples.
- **Alert types:** Two, in `ORDER_ALERT_STATUS`:
  - `Alert` — be ready to leave on short notice
  - `Order` — leave the area immediately
- **Level or colour system:** None beyond alert and order
- **Typical lead time:** Not stated
- **Not included:** The hazard warnings themselves, and hazards with no evacuation

---

## Alert content and format
- **Format(s):** GeoJSON, JSON, GML, KML, and PBF, depending on the access route
- **CAP version and profile:** Not CAP. Fields are described on the [dataset page](https://catalogue.data.gov.bc.ca/dataset/evacuation-orders-and-alerts).
- **Languages:** English
- **How areas are given:** Polygons
- **Key fields:**
  - `EVENT_NAME`, `EVENT_TYPE`, and `EVENT_START_DATE` (when the event was first reported)
  - `ORDER_ALERT_NAME`, `ORDER_ALERT_STATUS`, and `ISSUING_AGENCY`
  - `MULTI_SOURCED_POPULATION` and `MULTI_SOURCED_HOMES` (estimates of the people and homes affected)
  - `DATE_MODIFIED` (when the record last changed)
- **Missing fields:** No expiry time, severity, instructions, or link to the original order. No field gives the date that a current order or alert was issued.
- **Updates and cancellations:** When an order or alert is rescinded, its status becomes `All Clear` and it moves to the [historical dataset](https://catalogue.data.gov.bc.ca/dataset/historical-orders-and-alerts)
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** all routes return only the orders and alerts in force
  - **WFS, as GeoJSON:** https://openmaps.gov.bc.ca/geo/pub/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=WHSE_HUMAN_CULTURAL_ECONOMIC.EMRG_ORDER_AND_ALERT_AREAS_SP&outputFormat=application/json&srsName=EPSG:4326
  - **ArcGIS REST, as GeoJSON:** https://services6.arcgis.com/ubm4tcTYICKBpist/arcgis/rest/services/Evacuation_Orders_and_Alerts/FeatureServer/0/query?where=1%3D1&outFields=*&f=geojson
  - **WMS (map images):** https://openmaps.gov.bc.ca/geo/pub/WHSE_HUMAN_CULTURAL_ECONOMIC.EMRG_ORDER_AND_ALERT_AREAS_SP/ows?service=WMS&request=GetCapabilities
  - **KML:** https://openmaps.gov.bc.ca/kml/geo/layers/WHSE_HUMAN_CULTURAL_ECONOMIC.EMRG_ORDER_AND_ALERT_AREAS_SP_loader.kml
- **Push delivery:** None
- **Update frequency:** Hourly, at 10 minutes past the hour. It can be more often during active emergencies.
- **Polling and rate limits:** None found. The ArcGIS service returns up to 1,000 records per request.
- **Archive depth:** Rescinded orders and alerts since summer 2017, in the separate [historical dataset](https://catalogue.data.gov.bc.ca/dataset/historical-orders-and-alerts) (same licence)
- **Licence:** [Open Government Licence - British Columbia](https://www2.gov.bc.ca/gov/content?id=A519A56BC2BF44E4A008B33FCF527F61). Commercial use is allowed. Default attribution: "Contains information licensed under the Open Government Licence – British Columbia."
- **Redistribution conditions:** Credit the source, link to the licence where possible, and do not suggest official status or endorsement

---

## Scope note
**This is an overview, not the authoritative source.** The province warns of a possible delay between an order being issued and it appearing here, and advises checking with the local government or First Nation first.

---

## Notes
- **Long-running records.** An old record is not necessarily out of date. When checked, three of the 12 records had last been modified in 2022 or 2023.
- **Dates differ by route.** The ArcGIS service gives dates as milliseconds since 1970 (UTC). WFS gives the date only.
- **Coordinates.** Both GeoJSON links above return longitude and latitude. The data is stored in BC Albers (EPSG:3005), so other requests may return that instead.
- **Overlap with Alert Ready.** Some evacuations are also sent as BC Emergency Alerts through [Alert Ready](./alert-ready.md). BC publishes a [yearly archive](https://catalogue.data.gov.bc.ca/dataset/bc-emergency-alert-archive) of those messages since 2021; it is not live.
- **Data feed vs viewer.** https://www.emergencyinfobc.gov.bc.ca/ is the public information site. It has an RSS feed, but the newest post was from March 2024 when checked.
- **Checked against live data:** 22 December 2026 (12 records: 5 flood, 4 landslide, 3 fire; 6 orders and 6 alerts).

---

## Official documentation
- Dataset page: https://catalogue.data.gov.bc.ca/dataset/evacuation-orders-and-alerts
- Historical dataset: https://catalogue.data.gov.bc.ca/dataset/historical-orders-and-alerts
- What evacuation alerts and orders mean: https://www2.gov.bc.ca/gov/content/safety/emergency-management/preparedbc/evacuation-recovery/evacuee-guidance
- Licence: https://www2.gov.bc.ca/gov/content?id=A519A56BC2BF44E4A008B33FCF527F61
