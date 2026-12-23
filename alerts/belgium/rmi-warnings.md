# RMI Weather Warnings (Belgium)

## What this is
RMI is Belgium's national weather service. It publishes its weather warnings as CAP files in an open folder, next to its forecast model data. The same warnings are sent to [MeteoAlarm](../eu/meteoalarm.md).

---

## Who issues it
- **Issuing authority:** Royal Meteorological Institute of Belgium (RMI, also KMI and IRM)
- **Country / region:** Belgium
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Wind, rain, ice and snow, fog, thunderstorms, storm surge, heat, and cold
- **Alert types:** Warnings
- **Level or colour system:** Yellow, orange, and red. Green means that a warning has ended.
- **Typical lead time:** Up to 48 hours for yellow, 24 hours for orange, and 12 hours for red
- **Not included:** River floods and earthquakes

---

## Alert content and format
- **Format(s):** CAP 1.2 XML, with one file for each province and warning
- **CAP version and profile:** CAP 1.2, MeteoAlarm profile v2.0
- **Languages:** Dutch, French, English, and German
- **How areas are given:** Codes only, with no shapes. Provinces use European NUTS2 codes (such as `BE33` for Liège). Some files use MeteoAlarm's EMMA codes instead, such as `BE801`.
- **Key fields:** `event`, `awareness_level`, `awareness_type`, `onset`, `expires`, `description`, and `areaDesc`
- **Updates and cancellations:** When a warning ends, a new file with `-delete` in its name is added. It is an `Update` that names the earlier message in `references` and changes the level to green.
- **Test messages:** None seen in the 2026 files checked

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** https://opendata.meteo.be/ftp/warnings/
- **Push delivery:** MQTT, through the World Meteorological Organization's WIS2 network, on the topic `cache/a/wis2/be-rmib/data/core/weather/advisories-warnings`
- **Update frequency:** Listed as hourly, or continuous
- **Polling and rate limits:** None found
- **Archive depth:** Since June 2024, in the same folder
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit RMI, link to the licence, and say if you changed the data

---

## Notes
- **There is no list of active warnings.** The folder holds every file since June 2024, about 24,700 when checked. Read the file names, open the newest files, and check `onset` and `expires`.
- **For a ready-made list, use MeteoAlarm.** Its [Belgian feed](https://feeds.meteoalarm.org/feeds/meteoalarm-legacy-atom-belgium) lists current warnings.
- **Check the colour, not `severity`.** The `-delete` files still say `Moderate`, and only `awareness_level` changes to green.
- **Do not rely on `sent`.** In several files it did not match the time the file was made. The date and time in the file name were closer, but these use UTC in normal files and Belgian time in `-delete` files.
- **Repeats are common.** The same warning can appear in more than one file with a different number.
- **Data feed vs viewer.** https://www.meteo.be/en/weather/warnings/overview-belgium is the public map.
- **Checked against live data:** 23 December 2026. No warnings were active, and the newest files were fog warnings from 21 December. MQTT was not tested.

---

## Official documentation
- Dataset page and licence: https://publish.geo.be/geonetwork/srv/api/records/RMI_DATASET_WARNINGS
- About the warnings: https://www.meteo.be/en/weather/warnings/info-warnings
- WIS2 record with MQTT addresses: https://wis2-gdc.weather.gc.ca/collections/wis2-discovery-metadata/items/urn:wmo:md:be-rmib:cap-alerts?f=html
