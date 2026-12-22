# National Weather Service Alerts (NWS)

## What this is
The US National Weather Service (NWS) issues the official weather, water, fire weather, and marine warnings, watches, and advisories for the United States and its territories. This is **the issuer's own feed**, served through the public NWS API (`api.weather.gov`) as GeoJSON, CAP XML, or Atom.

The feed also relays some alerts that the NWS sends out for other agencies, such as avalanche, volcano, and civil emergency messages.

---

## Who issues it
- **Issuing authority:** NOAA / National Weather Service, mainly its local forecast offices
- **Country / region:** United States, including Puerto Rico, Guam, other territories, and US marine areas
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Wind, snow, ice, cold, heat, thunderstorms, tornadoes, flooding, tropical cyclones, storm surge, fire weather, fog, dust, air quality, surf, rip currents, and marine hazards. Tsunami, avalanche, ashfall, earthquake, and civil emergency event types also exist.
- **Alert types:** Mainly warning, watch, advisory, and statement. The full list is at https://api.weather.gov/alerts/types.
- **Level or colour system:** None in the data. The event name (e.g., `Winter Storm Warning`) sets the level, together with the CAP `severity`, `urgency`, and `certainty` fields.
- **Typical lead time:** From minutes (tornado warnings) to several days (watches)
- **Not included:** The Storm Prediction Center's own tornado watch text. Tornado watches appear as alerts from each local office instead.

---

## Alert content and format
- **Format(s):** GeoJSON (default), JSON-LD, Atom, and CAP XML. Choose with the `Accept` header, e.g., `application/geo+json`, `application/atom+xml`, or `application/cap+xml` (single alerts).
- **CAP version and profile:** CAP 1.2 with the US IPAWS profile (`IPAWSv1.0`)
- **Languages:** English
- **How areas are given:** Every alert has zone or county codes (`UGC` and `SAME`). **Most have no polygon:** 737 of 755 active alerts had an empty geometry when checked. Polygons are mostly used for short-fuse, storm-based warnings.
- **Key fields:** Besides the standard CAP fields, these are useful:

| Field | Meaning |
|---|---|
| `ends` (GeoJSON), `eventEndingTime` (CAP) | Expected end of the event |
| `parameters.VTEC` | Coded event number and action, used to follow one event through its updates |
| `parameters.NWSheadline` | Short headline written by the forecaster |
| `parameters.maxWindGust`, `maxHailSize` | Storm threat values, where given |
| `affectedZones` | Links to the boundary of each zone |

- **Updates and cancellations:** `Update` and `Cancel` messages that list earlier messages in `references`
- **Test messages:** **Present in the active feed.** A `Test Message` with `status` = `Test` was there when checked. Keep only `status` = `Actual`.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account). A `User-Agent` header is required; requests without one return error 403.
- **Active alerts:** https://api.weather.gov/alerts/active
  - By state: `https://api.weather.gov/alerts/active?area=ME`
  - By zone: `https://api.weather.gov/alerts/active?zone=MEZ029`
  - By point: `https://api.weather.gov/alerts/active?point=44.80,-68.77`
- **Recent alerts:** https://api.weather.gov/alerts
- **Example:**

```
curl -H "User-Agent: (myapp.example, contact@example.com)" \
     -H "Accept: application/geo+json" \
     "https://api.weather.gov/alerts/active?area=ME"
```

- **Push delivery:** None in the API
- **Polling and rate limits:** No more than one request every 30 seconds for alerts. The API's general rate limit is not published; wait about 5 seconds and retry if you reach it.
- **Archive depth:** 7 days in the API. For older alerts, the NWS refers users to the National Centers for Environmental Information (NCEI).
- **Licence:** Public domain (US government work)
- **Redistribution conditions:** Do not present changed content as official, claim it as your own, or imply NWS endorsement. The NWS name and logo are protected.

---

## Zone boundaries
Because most alerts have no polygon, mapping them needs the zone shapes. Either follow the links in `affectedZones`, or download the shapefiles at https://www.weather.gov/gis/AWIPSShapefiles. Counties, public forecast zones, fire weather zones, and marine zones are separate files, and they are updated from time to time.

---

## Notes
- **`expires` is not the end of the event.** `expires` is when the message lapses, and it is often earlier than `ends`. Use `ends` where it is given.
- **Aggregator overlap.** NWS alerts are also sent to FEMA's IPAWS system, whose live feed is approval-gated. See [What's intentionally missing](../README.md#whats-intentionally-missing-for-now).
- **Related feeds.** For full detail on tsunamis, volcanoes, and avalanches, use the issuers' own feeds: [NOAA Tsunami Warning Centers](./noaa-tsunami.md), [USGS Volcano Notices](./usgs-volcanoes.md), and [Avalanche.org](./avalanche-org.md).
- **Data feed vs viewer.** The map at https://www.weather.gov/ is a viewer, not the data feed.
- **Checked against live data:** 22 December 2026 (755 active alerts).

---

## Recent version history
- **December 2, 2025** — Planned retirement date of the older alerts website (`alerts.weather.gov`), with the API as the replacement (SCN 25-73).
- **May 22, 2025** — API version 2.5 added missing CAP fields to alerts, including `scope`, `language`, `eventCode`, and `web`.

---

## Official documentation
- API documentation: https://www.weather.gov/documentation/services-web-API
- Alerts web service: https://www.weather.gov/documentation/services-web-alerts
- NWS CAP information: https://vlab.noaa.gov/web/nws-common-alerting-protocol
- Terms of use: https://www.weather.gov/disclaimer
