# GeoSphere Austria Weather Warnings

## What this is
GeoSphere Austria is Austria's national weather and geological service (formerly ZAMG). Its open Warn API gives the official weather warnings for every municipality in Austria, up to 4 days ahead, plus automatic short-term thunderstorm warnings.

GeoSphere also sends its warnings to [MeteoAlarm](../eu/meteoalarm.md) in CAP format, by district. The Warn API is more detailed: it works by municipality and includes polygons.

---

## Who issues it
- **Issuing authority:** GeoSphere Austria – Bundesanstalt für Geologie, Geophysik, Klimatologie und Meteorologie
- **Country / region:** Austria
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered** (`wtype` in the data):

| Code | Hazard |
|---|---|
| 1 | Storm (wind) |
| 2 | Rain |
| 3 | Snow |
| 4 | Black ice |
| 5 | Thunderstorm |
| 6 | Heat |
| 7 | Cold |

- **Alert types:** Warnings written by forecasters, and separate automatic thunderstorm warnings
- **Level or colour system** (`wlevel`): 1 = yellow, 2 = orange, 3 = red. Levels consider likely impacts, not only the weather values.
- **Typical lead time:** Up to 4 days
- **Not included:** High mountain areas (warnings apply to permanently settled areas), floods, avalanches, and earthquakes

---

## Alert content and format
- **Format(s):** GeoJSON
- **CAP version and profile:** Not CAP. CAP versions are available through MeteoAlarm.
- **Languages:** German and English for the texts of a single location (`lang=de` or `lang=en`). The nationwide list has codes only.
- **How areas are given:** Polygons, plus a list of official municipality numbers (`gemeinden`)
- **Key fields:**
  - **Nationwide:** `warnid`, `wtype`, `wlevel`, `start` and `end` (Unix time), `gemeinden`
  - **One location:** also `text`, `auswirkungen` (impacts), `empfehlungen` (advice), `meteotext`, `create`, and `updategrund` (reason for the update)
- **Updates and cancellations:** `chgid` is the version number of a warning. How cancelled warnings are shown was not checked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **All current warnings:** https://warnungen.zamg.at/wsapp/api/getWarnstatus
  - **Automatic thunderstorm warnings:** https://warnungen.zamg.at/wsapp/api/getGewitterAuto
  - **One location, with full texts:** https://warnungen.zamg.at/wsapp/api/getWarningsForCoords?lon=13.04&lat=47.80&lang=en
- **Push delivery:** None
- **Update frequency:** When warnings change
- **Polling and rate limits:** None found
- **Archive depth:** Current warnings only
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit GeoSphere Austria as the data source

---

## Notes
- **The polygons are not in latitude and longitude.** They use the Austria Lambert projection (EPSG:31287), in metres. Convert them before putting them on a normal web map.
- **Full texts need one request per location.** The nationwide list has only the hazard, level, times, and areas.
- **Compared with MeteoAlarm.** When checked, both of GeoSphere's active warnings were also in MeteoAlarm's [JSON feed for Austria](https://feeds.meteoalarm.org/api/v1/warnings/feeds-austria), but MeteoAlarm's Atom feed for Austria was empty.
- **Data feed vs viewer.** https://warnungen.zamg.at/ is the public warning map.
- **Checked against live data:** 22 December 2026 (a yellow snow warning and a yellow rain warning for 24 and 25 December; no automatic thunderstorm warnings were active).

---

## Official documentation
- Dataset page: https://data.hub.geosphere.at/dataset/warnungen-v1
- API documentation: https://openapi.hub.geosphere.at/warnapi/v1/
