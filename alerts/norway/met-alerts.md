# MET Norway Weather Alerts (MetAlerts)

## What this is
MetAlerts is the official weather warning service of the Norwegian Meteorological Institute (MET Norway). It covers wind, rain, snow, ice, lightning, storm surge, forest fire danger, and hazards at sea, as CAP messages, an RSS index, and GeoJSON.

This is the **issuer's own feed**. Flood, landslide, and avalanche warnings come from a separate agency: see [NVE](./nve-warnings.md).

---

## Who issues it
- **Issuing authority:** Norwegian Meteorological Institute (Meteorologisk institutt)
- **Country / region:** Norway, coastal waters, and nearby sea areas
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered (`event` values):** `blowingSnow`, `forestFire`, `gale`, `ice`, `icing` (on ships), `lightning`, `polarLow`, `rain`, `rainFlood`, `snow`, `stormSurge`, `wind`
- **Alert types:** Warnings, with a colour level
- **Level or colour system:**
  - **Yellow:** less severe weather, or severe weather with a probability under 50%
  - **Orange:** severe weather, or extreme weather with a probability under 50%
  - **Red:** extreme weather with a probability over 50%. These events usually have a name (`incidentName`).
- **Typical lead time:** Not stated
- **Not included:** River flood, landslide, and avalanche warnings. `rainFlood` covers flooding caused by heavy rain.

---

## Alert content and format
- **Format(s):** CAP XML, RSS index with GeoRSS polygons, and GeoJSON (labelled experimental)
- **CAP version and profile:** CAP 1.2, with a [profile shared by Nordic weather services](https://git.smhi.se/metcoop/metcoop-cap-profile/blob/version-1.0/metcoop-cap-profile.md)
- **Languages:** Norwegian and English, as separate `info` blocks in the same CAP message. RSS and GeoJSON use one language, chosen with `lang=no` or `lang=en`.
- **How areas are given:** Polygons
- **Key fields:** `event`, `severity`, `certainty`, `onset`, `expires`, and the parameters `awareness_level`, `awareness_type`, `riskMatrixColor`, `triggerLevel` (e.g., `13.9m/s`), `consequences`, and `geographicDomain` (`land` or `marine`)
- **Updates and cancellations:** A new message replaces the earlier one. **Check for a green level as well as `msgType`:** ended warnings are sent as `Update` messages with a green level. In the last 30 days of data, 8 had a title starting with "Cancelled" and 6 with "Downgraded". The cancelled ones kept their old `severity`, so do not rely on that field. None used `Cancel`, although the documentation allows it.
- **Test messages:** Kept at separate addresses (`/test` and `/example`)

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** use `lang=en` or `lang=no`
  - **Active alerts (RSS index of CAP files):** https://api.met.no/weatherapi/metalerts/2.0/current.rss?lang=en
  - **Active alerts (GeoJSON):** https://api.met.no/weatherapi/metalerts/2.0/current.json?lang=en
  - **Address in the WMO Register:** https://alert.met.no/feed?lang=en or https://alert.met.no/feed?lang=no
  - **Last 30 days:** https://api.met.no/weatherapi/metalerts/2.0/all.json?lang=en
  - **One CAP message:** `https://api.met.no/weatherapi/metalerts/2.0/current?cap=<guid>`, with the `guid` from the RSS index
- **Filters:** `event`, `county`, `geographicDomain`, and `lat` with `lon`
- **Required header:** The terms require a `User-Agent` that identifies your application and gives a contact, such as a website or email address. Fake or random values can lead to a ban.
- **Push delivery:** None
- **Polling and rate limits:** Do not repeat a request before the time in the `Expires` header, and send `If-Modified-Since`. Stay under 20 requests per second per application. A CAP file never changes once issued, so download each one only once.
- **Archive depth:** 30 days at `/all`; by month from January 2019 at `/archive` (e.g., `archive.rss?period=2026-04`). The archive is updated once a year and ended at April 2026 when checked.
- **Licence:** Norwegian Licence for Open Government Data (NLOD) 2.0 and CC BY 4.0. Suggested attribution: "Data from MET Norway".
- **Redistribution conditions:** Credit the source, link to the licence, note any changes, and do not suggest that MET Norway endorses your service

---

## Notes
- **Two addresses, same alerts.** The WMO Register's address and the main API listed the same 29 alerts when checked. The main API is the documented one, and adds GeoJSON, filters, and the archive.
- **GeoJSON is not for heavy use.** MET Norway describes it as slow and not meant for high volumes. Use RSS and CAP for a busy service.
- **Many alerts are marine.** All 29 active alerts were for sea areas. Filter with `geographicDomain=land` if you need only land.
- **Aggregator overlap.** These alerts are also in [MeteoAlarm](../eu/meteoalarm.md), with the same identifiers.
- **Data feed vs viewer.** https://www.yr.no/ and https://www.varsom.no/ show these warnings, but are not the feed.
- **Checked against live data:** 22 December 2026 (29 active alerts: 20 gale and 9 icing).

---

## Official documentation
- MetAlerts documentation: https://api.met.no/weatherapi/metalerts/2.0/documentation
- Terms of service: https://api.met.no/doc/TermsOfService
- Licence: https://api.met.no/doc/License
