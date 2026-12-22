# Environment Canada Weather Alerts (ECCC)

## What this is
Environment and Climate Change Canada (ECCC) issues Canada's official weather warnings, watches, advisories, and statements for land and marine areas. This is **the issuer's own feed**: the original CAP messages are published on the MSC Datamart, and the current alerts are also available as GeoJSON from MSC GeoMet.

The same alerts are sent to Canada's national alert aggregator, which also carries non-weather alerts from other authorities. See [Alert Ready (NAAD System)](./alert-ready.md). For weather alerts alone, use this feed: it comes straight from the issuer, has clear licence terms, and keeps a longer history.

---

## Who issues it
- **Issuing authority:** Environment and Climate Change Canada, Meteorological Service of Canada (MSC)
- **Country / region:** Canada (all provinces and territories, and Canadian marine areas)
- **Feed operator:** MSC, through MSC Datamart and MSC GeoMet
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Weather and related environmental hazards. One day of messages (21 December 2026) included snowfall, winter storm, blizzard, blowing snow, snow squall, wind, rainfall, coastal flooding, storm surge, high water level, and waterspout. Severe thunderstorm, tornado, and tsunami alerts are also carried.
- **Alert types:** Warning, watch, advisory, and statement
- **Level or colour system:** Yellow, orange, and red, based on the expected impact and the forecaster's confidence. Not every message has a colour, so handle a missing value.
- **Typical lead time:** Warnings are usually issued 6 to 24 hours ahead. Severe thunderstorm and tornado warnings can come with less than 30 minutes' notice.
- **Not included:** Alerts from other authorities, such as wildfire evacuations, AMBER Alerts, and earthquakes. These go through [Alert Ready](./alert-ready.md).

---

## Alert content and format
- **Format(s):** CAP XML (Datamart); GeoJSON through OGC API – Features, and rendered WMS maps (GeoMet)
- **CAP version and profile:** CAP 1.2 with the Canadian Profile (`profile:CAP-CP:0.4`), plus ECCC's own layers `layer:EC-MSC-SMC:1.0` and `1.1`
- **Languages:** English and French as separate `info` blocks in the same message
- **How areas are given:** Both polygons and codes. Each area has a polygon, Statistics Canada geographic codes (`profile:CAP-CP:Location:0.3`), and an ECCC location code (`layer:EC-MSC-SMC:1.0:CLC`).
- **Key fields:** Besides the standard CAP fields, these ECCC parameters are useful:

| Parameter | Meaning |
|---|---|
| `EC-MSC-SMC:1.0:Alert_Type` | `warning`, `watch`, `advisory`, or `statement` |
| `EC-MSC-SMC:1.1:Colour` | Alert colour |
| `EC-MSC-SMC:1.1:Previous_Colour` | Colour in the previous version of the alert |
| `EC-MSC-SMC:1.1:MSC_Impact`, `MSC_Confidence` | The two inputs to the colour |
| `EC-MSC-SMC:1.1:Alert_Location_Status` | Status for this block: `active`, `ended`, or `transitioned_out` |
| `EC-MSC-SMC:1.1:Event_End_Time` | Expected end of the event, when given |
| `SOREM:1.0:Broadcast_Immediately`, `SOREM:2.0:WirelessImmediate` | Whether the alert interrupts broadcasts or goes to phones |

- **Updates and cancellations:** A change is sent as a new message with `msgType` `Update` that lists the earlier messages in `references`. **An ended alert is also normally sent as an `Update`, not a `Cancel`:** look for `Alert_Location_Status` = `ended` and `responseType` = `AllClear`. One message can end the alert for some areas and continue it for others.
- **Test messages:** None in the day checked. Filter on `status` = `Actual` anyway.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access (Datamart, CAP XML):**
  - Today: `https://dd.weather.gc.ca/today/alerts/cap/{YYYYMMDD}/{OFFICE}/{hh}/`
  - Earlier days: `https://dd.weather.gc.ca/{YYYYMMDD}/WXO-DD/alerts/cap/{YYYYMMDD}/{OFFICE}/{hh}/`
  - `{OFFICE}` is the responsible forecast office (e.g., `CWHX` for Atlantic Canada). Tornado and severe thunderstorm warnings go under `LAND` or `WATR` instead.
  - Files are named `T_{BULLETIN}_C_{OFFICE}_{YYYYMMDDhhmm}_{ID}.cap`, with times in UTC.
- **Active alerts (GeoMet, GeoJSON):** https://api.weather.gc.ca/collections/weather-alerts/items?f=json
  - By province: `https://api.weather.gc.ca/collections/weather-alerts/items?f=json&province=NB`
  - One feature is returned per forecast area, not per alert. Recently ended alerts are still listed, so check `status_en`.
- **Push delivery:** AMQP, using the free Sarracenia client. This is ECCC's recommended way to get alerts in real time. A ready-made alerts configuration (`ddc_cap-xml.conf`) is linked from the AMQP page below.
- **Polling and rate limits:** Contact MSC before reaching 86,400 requests per day (about one per second). ECCC asks users **not** to poll the Datamart directory listings for new files; use AMQP instead.
- **Archive depth:** About 30 days on the Datamart. GeoMet has current alerts only.
- **Licence:** Environment and Climate Change Canada Data Services End-use Licence (version 2.1.1, August 2026). Attribution is required, for example: "Data Source: Environment and Climate Change Canada". Link to the licence where possible.
- **Redistribution conditions:** Alerts must be reproduced **without altering their content or intent**.

---

## Zone boundaries
The forecast zones are available as versioned shapefile packages at https://dd.weather.gc.ca/today/meteocode/geodata/ (versions 6.13.0 to 6.15.0 were listed in December 2026). They are optional for simple maps, because every message already contains its polygons.

---

## Notes
- **Aggregator overlap.** All 93 ECCC messages listed in the older NAAD feed on 22 December 2026 were also on the Datamart, with the same identifiers. The NAAD copy adds a second digital signature.
- **Two kinds of area.** Since August 2026, severe thunderstorm and tornado **warnings** use polygons drawn by the forecaster around the threat. Watches and all other alerts still use fixed forecast zones. **TBD:** how the drawn polygon and the older zones appear together in one CAP message; no such warning was available to check in December.
- **`expires` is not the end of the event.** It is when the message lapses if it is not updated, at most 16 hours after issue in the day checked. Use `Event_End_Time` for the expected end.
- **Large files.** Messages ranged from about 14 KB to 500 KB, mostly because of the polygons.
- **Data feed vs viewer.** The alert map at https://weather.gc.ca/ and the GeoMet `Current-Alerts` WMS layer are rendered maps, not the data feed.
- **Checked against live data:** 22 December 2026, using all 234 CAP files from 21 December.

---

## Recent version history
- **October 2026** — CAP service update announced: coastal flooding alerts for the Hudson Bay and James Bay coasts of Ontario and for northern Quebec, updated time zones in Western Canada, the new `Previous_Colour` parameter, and changed event values for some alert types.
- **August 11, 2026** — Severe thunderstorm and tornado warnings changed from fixed zones to forecaster-drawn polygons (Convective Alert Modernization).
- **November 26, 2025** — Colour-coded alerts added to the CAP data.

---

## Official documentation
- Alerts overview: https://eccc-msc.github.io/open-data/en/msc-data/alerts/readme_alerts/
- Alerts on MSC Datamart (CAP): https://eccc-msc.github.io/open-data/en/msc-data/alerts/readme_alerts-datamart/
- Alerts on MSC GeoMet: https://eccc-msc.github.io/open-data/en/msc-data/alerts/readme_alerts-geomet/
- AMQP push delivery: https://eccc-msc.github.io/open-data/en/msc-datamart/amqp/
- Licence: https://eccc-msc.github.io/open-data/en/licence/
- Usage policy: https://eccc-msc.github.io/open-data/en/usage-policy/
- Change announcements (dd_info mailing list): https://comm.collab.science.gc.ca/mailman3/hyperkitty/list/dd_info@comm.collab.science.gc.ca/
