# eHYD River Levels and Flood Stages (Austria)

## What this is
eHYD is the Austrian government's water information service. It publishes the latest readings from about 300 river and lake gauges as open data, and gives each one a status from low water to flood stage 3.

These are **reports of the current situation, not flood warnings or forecasts**.

---

## Who issues it
- **Issuing authorities:** The hydrographic services of the nine federal states, viadonau (Danube), and some power companies
- **Country / region:** Austria
- **Feed operator:** Federal Ministry of Agriculture and Forestry, Climate and Environmental Protection, Regions and Water Management (BMLUK)
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** River and lake flooding
- **Alert types:** Current status of each gauge
- **Level or colour system:** The first digit of `gesamtcode` gives the status:

| First digit | Status | Reached at |
|---|---|---|
| 1 | Low water | – |
| 2 | Mean water | – |
| 3 | Raised water | – |
| 4 | Flood stage 1 | HQ1, the flow expected about once a year |
| 5 | Flood stage 2 | HQ10, about once in 10 years |
| 6 | Flood stage 3 | HQ30, about once in 30 years |
| 9 | No data | – |

- **Typical lead time:** None
- **Not included:** Flood warnings and forecasts. eHYD shows flood warnings on its website, but they are not in this open data service.

---

## Alert content and format
- **Format(s):** GeoJSON or GML, from a standard map data service (WFS 2.0)
- **CAP version and profile:** Not CAP
- **Languages:** German
- **How areas are given:** A point for each gauge
- **Key fields:** `messstelle` (gauge), `gewaesser` (river or lake), `wert` (value), `einheit` (unit), `parameter` (`Q` = flow, `W` = water level), `zeitpunkt` (time), `gesamtcode` (status), `hydrodienst` (operator), and `internet` (link to the gauge's page)
- **Updates and cancellations:** Each reading replaces the last one
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **All gauges, GeoJSON:** https://gis.lfrz.gv.at/api/geodata/i000501/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=i000501:pegel_aktuell&outputFormat=application/json
  - **Only gauges in flood:** add `&cql_filter=gesamtcode%3E=400%20AND%20gesamtcode%3C900` to the address above
- **Push delivery:** None
- **Update frequency:** The ministry imports readings every half hour
- **Polling and rate limits:** None found
- **Archive depth:** Latest reading only
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit "Datenquelle: ehyd.gv.at", with a link to https://ehyd.gv.at

---

## Notes
- **The status codes are not documented.** The meanings above come from the symbols on the eHYD map. The second digit appears to show the trend: 1 is rising and 2 is falling, while other values are steady or have no trend.
- **Some lakes have their own rules.** Two small lakes had code 400 in calm conditions when checked, so do not rely on a single gauge.
- **Use the data service, not the website.** eHYD's website forbids downloading data from the site and the services behind it, except where a download is offered. The address above is the officially published open data service.
- **Checked against live data:** 22 December 2026 (300 gauges, most less than an hour old). No river was in flood, so codes 5 and 6 were not seen.

---

## Official documentation
- Dataset description and licence (German): https://geoportal.inspire.gv.at/metadatensuche/inspire/api/records/6a67faa7-3ad7-4faf-91e9-17a518d10685
- Flood stages explained (German): https://www.bmluk.gv.at/themen/wasser/wasser-oesterreich/hydrographie/der-weg-zu-den-daten/2014ehydallginfo.html
- Public map (German): https://ehyd.gv.at/
