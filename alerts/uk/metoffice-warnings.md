# Met Office Weather Warnings (UK)

## What this is
The Met Office issues the UK's official weather warnings through the National Severe Weather Warning Service (NSWWS). Full warning data, with map areas, comes from the **NSWWS API** on the Met Office's Weather DataHub. It is free, but needs an account and an API key.

This is the **issuer's own feed**. Without an account, there are two simpler options: the UK feed in [MeteoAlarm](../eu/meteoalarm.md), which is CAP, and the Met Office's own RSS feeds, which carry only a short text summary.

---

## Who issues it
- **Issuing authority:** Met Office
- **Country / region:** United Kingdom
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Rain, thunderstorm, wind, snow, lightning, ice, extreme heat, and fog. One warning can cover two of them.
- **Alert types:** Weather warnings
- **Level or colour system:** Yellow, amber, red. The colour combines the likely impact with how likely it is.
- **Typical lead time:** Up to seven days ahead
- **Not included:** Flood warnings, which come from separate agencies: see [England](./ea-floods.md) and [Wales](./nrw-floods.md)

---

## Alert content and format
- **Format(s):** Atom index with links to GeoJSON
- **CAP version and profile:** Not CAP. The same warnings are available as CAP through MeteoAlarm.
- **Languages:** English
- **How areas are given:** Polygons, plus lists of affected regions and local authorities
- **Key fields:** `warningLevel`, `warningStatus`, `warningImpact`, `warningLikelihood`, `validFromDate`, `validToDate`, `issuedDate`, `modifiedDate`, and text fields for the headline, what to expect, and what to do
- **Updates and cancellations:** The Atom feed changes whenever a warning is issued, updated, cancelled, or expires. `warningStatus` is `Issued`, `Cancelled`, or `Expired`.
- **Test messages:** Not documented on the public pages

---

## Data availability
- **Is the data free?** Yes (registration required)
- **Is the data downloadable?** Yes
- **Access tier:** Open with registration
- **Primary access:**
  - **Sign up:** https://datahub.metoffice.gov.uk/pricing/warnings
  - **API address (version 1.1):** `https://data.hub.api.metoffice.gov.uk/nswws/v1.1`
  - Send the key in an `apikey` header
- **Active alerts:** Start with the Atom feed at `/objects/feed`. It links to a file of all current warnings. Follow that link each time instead of saving it, because the address changes.
- **Without an account:**
  - **MeteoAlarm, UK (CAP):** https://feeds.meteoalarm.org/feeds/meteoalarm-legacy-atom-united-kingdom
  - **RSS, whole UK:** https://www.metoffice.gov.uk/public/data/PWSCache/WarningsRSS/Region/UK
  - **RSS by region:** links at https://weather.metoffice.gov.uk/guides/rss
- **Push delivery:** None
- **Polling and rate limits:** 20,000 requests per day and up to 200 per second. The Met Office suggests checking the Atom feed about once a minute.
- **Archive depth:** Current warnings, plus 24 hours of changes. No archive is offered.
- **Licence:** Met Office Weather DataHub terms (not a standard open licence)
- **Redistribution conditions:**
  - Always call them "Met Office Weather Warnings"
  - In the UK, credit "Met Office Weather Warning/s © Crown Copyright [year]"
  - Show updates, and remove expired or cancelled warnings, within 10 minutes
  - Do not pass the data feed on to other organisations without agreement

---

## Scope note
**The API was not tested for this entry**, because it needs an account. The details above come from the Met Office's public documentation, and the API address and header name from developers who use it. The MeteoAlarm and RSS feeds were tested.

---

## Notes
- **MeteoAlarm can list expired warnings.** When checked, its UK feed still held one ice warning that had ended more than a day earlier, while the Met Office RSS feed was correctly empty. Always check `expires`.
- **RSS terms.** The RSS feeds are meant for news readers. Their terms require a link to the full warning on the Met Office site.
- **Two API versions.** Older guides describe version 1.0, which had its own request form and an `x-api-key` header. Version 1.1 is the one on Weather DataHub.
- **Data feed vs viewer.** https://weather.metoffice.gov.uk/warnings-and-advice/uk-warnings is the public map.
- **Checked:** 22 December 2026 (no warnings were in force).

---

## Official documentation
- API overview: https://datahub.metoffice.gov.uk/docs/g/category/warnings/overview
- Common questions, including licence: https://datahub.metoffice.gov.uk/support/faqs
- Style guide, with display rules: https://www.metoffice.gov.uk/binaries/content/assets/metofficegovuk/pdf/about-us/what-we-do/nswws/nswws-style-guide-update-v1.3-final.pdf
- Guide to the warnings: https://weather.metoffice.gov.uk/guides/warnings
