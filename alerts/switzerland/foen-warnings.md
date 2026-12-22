# FOEN Flood, Forest Fire, and Drought Warnings (Switzerland)

## What this is
Switzerland's Federal Office for the Environment (FOEN; BAFU in German) is responsible for federal warnings about floods, forest fires, and drought. It publishes the current danger level of each river, lake, or region as map files on the federal government's open data server.

Weather warnings come from a different office, MeteoSwiss, and are available only through [MeteoAlarm](../eu/meteoalarm.md).

---

## Who issues it
- **Issuing authority:** Federal Office for the Environment (FOEN). Drought levels are assessed together with MeteoSwiss.
- **Country / region:** Switzerland
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Flooding of rivers and lakes, forest fire danger, and drought
- **Alert types:** Current danger level for every area, including those with no warning
- **Level or colour system:**

| Level | Meaning | Used for |
|---|---|---|
| 1 | No or minor danger | All |
| 2 | Moderate danger | All |
| 3 | Considerable danger | Floods and forest fires |
| 4 | High danger | All |
| 5 | Very high danger | Floods and forest fires |

- **Small and medium rivers** are grouped into regions, which use only three steps: green, yellow, and red.
- **Not included:** Weather and avalanches. See [MeteoAlarm](../eu/meteoalarm.md) and [SLF](./slf-avalanche.md).

---

## Alert content and format
- **Format(s):** GeoJSON
- **CAP version and profile:** Not CAP
- **Languages:** German, French, Italian, and English, plus Romansh for floods and drought. Floods have one file for each language.
- **How areas are given:** Polygons for regions and lakes, lines for rivers, and points for gauges
- **Key fields:**
  - **Flood warnings:** `text` (danger level in words), `description` (area name and level), `w-type` (`Region`, `River`, or `Lake`), and `ws-class` (type and level, e.g., `River.1`). The file has a creation time but no start or end times for warnings.
  - **Flood level at gauges:** `name`, `w-typ`, and `quant-class` (level; 0 appears to mean no level)
  - **Forest fire:** `level`, `title_en`, `name_en`, `canton`, and `valid_from`
  - **Drought:** `warnlevel`, `info_en`, `name_en`, and `valid_from`
- **Updates and cancellations:** Each new file replaces the last one
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**

| Data | File | Updated |
|---|---|---|
| Flood warnings (rivers, lakes, regions) | https://data.geo.admin.ch/ch.bafu.hydroweb-warnkarte_national/ch.bafu.hydroweb-warnkarte_national_en.json | Not stated; about 14 hours old when checked |
| Flood level at gauges | https://data.geo.admin.ch/ch.bafu.hydroweb-messstationen_gefahren/ch.bafu.hydroweb-messstationen_gefahren_en.json | Every 5 to 10 minutes when checked |
| Forest fire danger | https://data.geo.admin.ch/ch.bafu.gefahren-waldbrand_warnung/gefahren-waldbrand_warnung/gefahren-waldbrand_warnung_2056.geojson | Daily |
| Drought | https://data.geo.admin.ch/ch.bafu.trockenheitswarnkarte/trockenheitswarnkarte/trockenheitswarnkarte_2056.json | Weekly |

- **Other languages for floods:** change `_en` to `_de`, `_fr`, `_it`, or `_rm`
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** Current levels only
- **Licence:** opendata.swiss "Open use" – free for any use, including commercial
- **Redistribution conditions:** Naming the source is recommended. The linked data version of the forest fire dataset requires it, so it is safest to always credit "Federal Office for the Environment FOEN".

---

## Notes
- **The coordinates are not latitude and longitude.** All four files use the Swiss LV95 system (EPSG:2056), in metres. Convert them before putting them on a normal web map.
- **Gauge levels are measurements, not warnings.** The gauge file compares the current reading with the flood thresholds. The flood warnings file has the forecasters' assessment.
- **How flood levels are set.** On most rivers, level 2 starts at about a 2-year flood, level 3 at a 10-year flood, level 4 at a 30-year flood, and level 5 at a 100-year flood. Thresholds are adjusted for some gauges. Lakes have their own thresholds.
- **Ignore the ZIP files for floods.** The `data.zip` files in the open data catalogue hold only documentation from 2024 or earlier. The links to the live files are inside.
- **Local rules can differ.** Cantons decide on fire bans and can set their own fire danger level.
- **Data feed vs viewer.** https://www.natural-hazards.ch/ is the public site for federal warnings.
- **Checked against live data:** 22 December 2026 (all four files). Every area was at level 1, except one with no level, so higher levels were not seen.

---

## Official documentation
- Flood warning map: https://opendata.swiss/en/dataset/hochwasserwarnkarte
- Flood danger levels explained: https://www.hydrodaten.admin.ch/en/die-5-gefahrenstufen-fuer-hochwasser
- Forest fire danger: https://opendata.swiss/en/dataset/waldbrandgefahrenwarnung
- Drought danger level: https://opendata.swiss/en/dataset/aktuelle-gefahrenstufe-trockenheit
