# SLF Avalanche Bulletin (Switzerland)

## What this is
The WSL Institute for Snow and Avalanche Research SLF issues Switzerland's official avalanche bulletin. It is open through an API in the CAAML format used by European avalanche services, or as GeoJSON with region shapes included.

---

## Who issues it
- **Issuing authority:** WSL Institute for Snow and Avalanche Research SLF, on behalf of the federal government
- **Country / region:** Switzerland
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches
- **Alert types:** Avalanche bulletin with danger levels
- **Level or colour system:** European Avalanche Danger Scale: `low`, `moderate`, `considerable`, `high`, `very_high`. From `moderate` up, SLF also shows whether the danger is at the lower or upper end of the level (`minus`, `neutral`, or `plus`).
- **Typical lead time:** Published at 17:00 local time, valid for the next 24 hours. In winter it is also updated at 08:00.
- **Not included:** Other hazards

---

## Alert content and format
- **Format(s):** CAAML v6 JSON, and GeoJSON
- **CAP version and profile:** Not CAP. CAAML is the standard format for avalanche bulletins.
- **Languages:** English, German, French, and Italian
- **How areas are given:** Region codes (e.g., `CH-5221`). The GeoJSON version also has the shapes.
- **Key fields:** `validTime`, `nextUpdate`, `publicationTime`, `dangerRatings`, `avalancheProblems`, `snowpackStructure`, `weatherForecast`, `tendency`, and `regions`
- **Updates and cancellations:** `nextUpdate` gives the time of the next bulletin, and `unscheduled` marks extra ones
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** change `en` to `de`, `fr`, or `it` for other languages
  - **CAAML JSON:** https://aws.slf.ch/api/bulletin/caaml/en/json
  - **GeoJSON:** https://aws.slf.ch/api/bulletin/caaml/en/geojson
- **Earlier bulletins:** The API also has a list of released bulletins. This was not tested.
- **Push delivery:** None. A mailing list announces changes and outages; write to data@slf.ch to join.
- **Polling and rate limits:** No fixed limit, but use must not overload SLF's servers. SLF does not want apps to send each user's request straight to the API, so keep your own copy.
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Show a clear credit to the "WSL Institute for Snow and Avalanche Research SLF" with a link to https://www.slf.ch. Keep the bulletin correct and up to date.

---

## Notes
- **Do not use the preview addresses.** The API also has `bulletin-preview` addresses for bulletins that have not been released.
- **Addresses can include a version.** For example, `/api/bulletin/caaml/v5/en/json`. Addresses without a version return version 5 at the time of checking.
- **Texts contain HTML.** Some comments have HTML tags.
- **Data feed vs viewer.** https://whiterisk.ch/en/conditions is the public site.
- **Checked against live data:** 22 December 2026 (135 regions, low to considerable danger).

---

## Official documentation
- Data service, licence, and terms: https://www.slf.ch/en/services-and-products/slf-data-service/
- API documentation: https://aws.slf.ch/api/bulletin/caaml
