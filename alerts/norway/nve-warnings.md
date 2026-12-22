# NVE Flood, Landslide, and Avalanche Warnings (Norway)

## What this is
The Norwegian Water Resources and Energy Directorate (NVE) runs Norway's national warning services for floods, landslides, and snow avalanches. The warnings appear on the public site Varsom.no and are open as CAP messages, JSON, and XML.

This is the **issuer's own feed**. One CAP feed combines all three services, and each service also has its own API. For weather warnings, see [MET Norway](./met-alerts.md).

---

## Who issues it
- **Issuing authority:** Norwegian Water Resources and Energy Directorate (Norges vassdrags- og energidirektorat, NVE)
- **Country / region:** Norway, including Svalbard
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Floods; landslides (debris avalanches, debris flows, and slush flows); snow avalanches
- **Alert types:** Warnings for floods and landslides; daily danger forecasts for avalanches
- **Level or colour system:**
  - **Floods and landslides:** `ActivityLevel` 1 green, 2 yellow, 3 orange, 4 red
  - **Avalanches:** European danger scale, 1 low, 2 moderate, 3 considerable, 4 high, 5 very high. In CAP, level 1 is marked green, level 2 yellow, and level 3 orange. Levels 4 and 5 were not seen in the messages checked.
- **Typical lead time:** Avalanche forecasts cover today and the next two days
- **Not included:** Weather warnings. NVE also publishes lake ice warnings on Varsom.no, but no feed was found for them.

---

## Alert content and format
- **Format(s):** CAP XML with an RSS index; JSON and XML from the APIs
- **CAP version and profile:** CAP 1.2, with the same [Nordic profile](https://git.smhi.se/metcoop/metcoop-cap-profile/blob/version-1.0/metcoop-cap-profile.md) as MET Norway
- **Languages:** Norwegian and English, as separate `info` blocks in the same CAP message. RSS titles are in Norwegian only. In the APIs, `1` is Norwegian and `2` is English.
- **How areas are given:** Polygons in CAP, plus municipality numbers (`MunicipalityId`) for floods and landslides, or `AvalancheRegionId` for avalanches
- **Key fields:** `event`, `severity`, `effective`, `onset`, `expires`, `awareness_level`, `consequences`, and `eventEndingTime` (floods and landslides) or `avalancheDangerLevel` (avalanches)
- **Updates and cancellations:** Flood and landslide updates are new `Update` messages that name the earlier ones in `references`. No `Cancel` message was seen in the 39 messages checked.
- **Test messages:** Test versions of the APIs have separate addresses. The `CapStatus` field also marks test messages.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **All three services (RSS index of CAP files):** https://cap.nve.no/
  - **Flood API:** `https://api01.nve.no/hydrology/forecast/flood/v1.0.10/api`
  - **Landslide API:** `https://api01.nve.no/hydrology/forecast/landslide/v1.0.10/api`
  - **Avalanche API:** `https://api01.nve.no/hydrology/forecast/avalanche/v6.3.2/api`
- **Requests by date:** add these to an API address above
  - `/Cap/Feed/{start}/{end}` — RSS index of CAP files, all three APIs
  - `/Warning/All/{language}/{start}/{end}` — floods and landslides, all municipalities, including green
  - `/RegionSummary/Simple/{language}/{start}/{end}` — avalanche danger levels by region
  - Example: https://api01.nve.no/hydrology/forecast/avalanche/v6.3.2/api/RegionSummary/Simple/2/2026-12-22/2026-12-24
- **Format choice:** Send `Accept: application/json` for JSON
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** Past warnings are available through the date requests. Flood and landslide warnings from May 2020 were still there; the full depth is **TBD**.
- **Licence:** Norwegian Licence for Open Government Data (NLOD). The CAP feed also names CC BY 4.0, while the API pages describe NLOD as compatible with CC BY 3.0 Norway. Credit NVE.
- **Redistribution conditions:** None stated beyond credit. Data is provided as is, with no guarantee.

---

## Notes
- **The combined feed includes low danger.** `cap.nve.no` lists an avalanche forecast for each region and day, even at level 1. Filter by `awareness_level` if you want only real warnings.
- **Floods and landslides appear only when there is a warning.** All 72 items in the combined feed were avalanche forecasts when checked. The flood and landslide messages described here come from October to December 2026.
- **Avalanche regions have two types.** 24 `A` regions had daily forecasts, and 22 `B` regions showed level `0`, "No Rating". A `B` region is forecast only when danger is high (level 4 or 5), so `0` does not mean safe.
- **Avalanche season.** Daily forecasts run from 1 December to 31 May.
- **Versions change.** NVE keeps old API versions for at least six months, then removes them without notice.
- **Some fields are uneven.** Landslide messages had an empty `awareness_type`, and some English texts keep Norwegian place descriptions.
- **Large and slow responses.** Three days of `/Warning/All` was about 1 MB. Requests for several weeks of avalanche CAP data can time out.
- **Aggregator overlap.** NVE's avalanche forecasts were not in [MeteoAlarm](../eu/meteoalarm.md) when checked. No flood or landslide warning was active, so whether those are shared is **TBD**.
- **Data feed vs viewer.** https://www.varsom.no/en/ is the public site, not the feed.
- **Checked against live data:** 22 December 2026 (72 avalanche messages, plus 19 flood and 20 landslide messages since October).

---

## Official documentation
- API overview: https://api.nve.no/doc/
- Floods: https://api.nve.no/doc/flomvarsling/
- Landslides: https://api.nve.no/doc/jordskredvarsling/
- Avalanches: https://api.nve.no/doc/snoeskredvarsel/
- Licence (NLOD): https://data.norge.no/nlod/
