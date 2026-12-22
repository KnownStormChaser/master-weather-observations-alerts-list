# Avalanche Canada Forecasts

## What this is
Avalanche Canada is the national public avalanche safety organization. Its public API gives the daily avalanche danger ratings and full forecasts for Canada's forecast regions as JSON, with the region boundaries as GeoJSON.

It carries its own forecasts and those of other agencies, so it is both an **issuer's own feed and an official aggregator**. Avalanche Canada is a non-profit organization, not a government agency, but it is supported by governments and Parks Canada publishes its forecasts here too.

---

## Who issues it
- **Issuing authorities:** Avalanche Canada, Parks Canada, Kananaskis Country (Alberta), and Avalanche Québec
- **Country / region:** Mountain areas of British Columbia, Alberta, Yukon, Quebec (Chic-Chocs), and Newfoundland
- **Feed operator:** Avalanche Canada
- **Feed type:** Issuer's own feed and official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches in the backcountry
- **Alert types:** Avalanche forecasts with danger ratings
- **Level or colour system:** North American Avalanche Danger Scale: 1 Low, 2 Moderate, 3 Considerable, 4 High, 5 Extreme. `norating` and `earlyseason` are also used.
- **Typical lead time:** Ratings cover up to three days
- **Not included:** Ski areas and highway avalanche control
- **TBD:** how Special Public Avalanche Warnings appear in the API. None was active when checked.

---

## Alert content and format
- **Format(s):** JSON (forecasts); GeoJSON (regions)
- **CAP version and profile:** Not CAP
- **Languages:** English and French, at separate addresses. `isFullTranslation` shows whether a forecast is fully translated.
- **How areas are given:** Region polygons in a separate file, matched by area ID
- **Key fields:** `dateIssued`, `validUntil`, `dangerRatings` (by day, for alpine, treeline, and below treeline), `problems`, `confidence`, `highlights`, and `owner`
- **Updates and cancellations:** Replaced by each new forecast
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** use `en` or `fr` for the language
  - **Full forecasts:** https://avcan-services-api.prod.avalanche.ca/forecasts/en/products
  - **Region boundaries:** https://avcan-services-api.prod.avalanche.ca/forecasts/en/areas
  - **Summary for maps:** https://avcan-services-api.prod.avalanche.ca/forecasts/en/metadata (includes `highestDanger` and its colour)
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** Current forecasts only at these addresses
- **Licence:** **No open licence.** The data sharing policy offers the data for public safety, education, and research. Commercial use is not addressed.
- **Redistribution conditions:** Credit Avalanche Canada with a link to avalanche.ca, and also credit the agency that wrote the forecast, if different

---

## Scope note
The API is public and Avalanche Canada points users to it, but the terms are not fully clear. The general website terms do not allow copying without written consent, while the data sharing policy encourages use of the API. Separate developer terms exist at https://avalanche.ca/developers/terms, but their text could not be read for this entry (**TBD**). Parks Canada's own website also limits its forecasts to personal and recreational use. **Ask Avalanche Canada before any commercial use.**

---

## Notes
- **Regions change.** Avalanche Canada groups its small areas into new regions as conditions change, so download the boundaries together with the forecasts.
- **Expiry matters.** Do not show a rating after `validUntil`.
- **Seasonal.** Regular forecasts are published in winter and spring.
- **Data feed vs viewer.** The map at https://avalanche.ca/ is a viewer built on this API.
- **United States.** See [Avalanche.org](../usa/avalanche-org.md).
- **Checked against live data:** 22 December 2026 (24 forecasts: 18 from Avalanche Canada, 4 from Parks Canada, and 1 each from Kananaskis and Avalanche Québec).

---

## Official documentation
- API documentation: https://avalanche.ca/api-docs
- Data sharing policy: https://avalanche.ca/data-sharing-policy
- Website terms of use: https://avalanche.ca/terms-of-use
