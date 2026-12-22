# Avalanche.org Danger Ratings (USA)

## What this is
Avalanche.org brings together the daily backcountry avalanche danger ratings of the regional avalanche centers in the United States. Its public API returns every forecast zone as GeoJSON, with the current danger level and whether an avalanche warning is in effect.

This is an **official aggregator**: the ratings come from the individual centers, which work independently under a shared initiative.

---

## Who issues it
- **Issuing authority:** The regional avalanche centers
- **Country / region:** United States (mountain areas with an avalanche center)
- **Feed operator:** Avalanche.org; the API guide is published by the National Avalanche Center
- **Feed type:** Official aggregator
- **Contributing authorities:** 29 centers in the feed when checked, listed at https://avalanche.org/us-avalanche-centers/

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches in the backcountry
- **Alert types:** Daily danger rating, plus a flag for special products such as an avalanche warning
- **Level or colour system:** North American Avalanche Danger Scale: 1 Low, 2 Moderate, 3 Considerable, 4 High, 5 Extreme. Zones without a rating show `no rating` and a `danger_level` of `-1`.
- **Typical lead time:** Up to about one day
- **Not included:** Detailed forecasts, which are on each center's website, and avalanche control at ski areas or on highways

---

## Alert content and format
- **Format(s):** GeoJSON
- **CAP version and profile:** Not CAP
- **Languages:** English
- **How areas are given:** Forecast zone polygons
- **Key fields:** `name`, `center`, `state`, `danger`, `danger_level`, `start_date`, `end_date`, `warning`, `travel_advice`, `link`, and `off_season`
- **Updates and cancellations:** Replaced in place with each new forecast
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - All zones: https://api.avalanche.org/v2/public/products/map-layer
  - One center: `https://api.avalanche.org/v2/public/products/map-layer/{CENTER_ID}` (e.g., `SNFAC`)
- **Active alerts:** Zones where `warning.product` is not empty
- **Push delivery:** None
- **Polling and rate limits:** No limit published. Most centers publish once a day, so check mainly between 6 and 10 a.m. Mountain Time.
- **Archive depth:** Current ratings only
- **Licence:** **No licence stated**
- **Redistribution conditions:** Do not change the intent, meaning, or accuracy of the ratings, and remove each rating when it expires

---

## Scope note
The API is public and documented, but no licence is stated. Individual centers have their own website terms: Colorado's, for example, do not allow automated collection from its site. Use this API rather than collecting data from the centers' websites.

---

## Notes
- **Seasonal.** Most centers publish from about December to April.
- **Dates have no time zone.** `start_date` and `end_date` are in local time; use the `timezone` field.
- **Aggregator overlap.** Avalanche warnings are also sent through the [NWS alerts feed](./nws-alerts.md) at the centers' request. When checked, the one warning here, from the Gallatin National Forest center in Montana, was there too.
- **Canada.** See [Avalanche Canada](../canada/avalanche-canada.md).
- **Checked against live data:** 22 December 2026 (94 zones from 29 centers).

---

## Official documentation
- API guide: https://github.com/NationalAvalancheCenter/Avalanche.org-Public-API-Docs
- Danger scale: https://avalanche.org/avalanche-encyclopedia/danger-scale/
- National map: https://avalanche.org/
