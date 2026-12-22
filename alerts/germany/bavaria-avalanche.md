# Avalanche Warning Service Bavaria

## What this is
The Lawinenwarndienst Bayern (Avalanche Warning Service Bavaria) publishes the daily avalanche bulletin for the Bavarian Alps, the main avalanche area in Germany. The bulletin is open as JSON and XML in the CAAML format used by European avalanche services.

This is the **issuer's own feed**.

---

## Who issues it
- **Issuing authority:** Lawinenwarndienst Bayern, at the Bavarian Environment Agency (LfU)
- **Country / region:** Bavarian Alps, Germany
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches
- **Alert types:** Daily avalanche bulletin with danger levels
- **Level or colour system:** European Avalanche Danger Scale: `low`, `moderate`, `considerable`, `high`, `very_high`
- **Typical lead time:** Published at about 17:00 local time, normally valid for the next 24 hours
- **Not included:** Other parts of Germany

---

## Alert content and format
- **Format(s):** CAAML v6, as JSON or XML
- **CAP version and profile:** Not CAP. CAAML is the standard format for avalanche bulletins.
- **Languages:** German and English, in separate files
- **How areas are given:** Region codes only (10 regions, e.g., `DE-BY-12`). Boundaries must be downloaded separately; see [EAWS regions](https://regions.avalanches.org/).
- **Key fields:** `validTime`, `publicationTime`, `dangerRatings` (which can differ above and below a height, such as the treeline), `avalancheProblems`, `tendency`, `avalancheActivity`, and `regions`
- **Updates and cancellations:** A new bulletin replaces the file. `unscheduled` marks an extra update.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** the latest bulletin
  - **JSON, English:** https://static.de-by.lawinen-warnung.eu/bulletins/latest/DE-BY_en_CAAMLv6.json
  - **JSON, German:** https://static.de-by.lawinen-warnung.eu/bulletins/latest/DE-BY_de_CAAMLv6.json
  - **XML, English:** https://static.de-by.lawinen-warnung.eu/bulletins/latest/DE-BY_en_CAAMLv6.xml
  - **XML, German:** https://static.de-by.lawinen-warnung.eu/bulletins/latest/DE-BY_de_CAAMLv6.xml
- **Push delivery:** None
- **Polling and rate limits:** No fixed limit. The service asks for reasonable intervals.
- **Archive depth:** Latest bulletin only at these addresses
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit "Lawinenwarndienst Bayern" with a link to the current bulletin, show the publication and validity times, mark any changes or translations, keep your own advice separate, and never show an expired bulletin as current

---

## Notes
- **Seasonal.** The bulletin is published daily in winter when there is enough snow.
- **Photos have separate credits.** The JSON file can link to photos that name their own copyright holder.
- **Data feed vs viewer.** https://lawinenwarndienst.bayern.de/ is the public site.
- **Checked against live data:** 22 December 2026 (2 bulletins covering 10 regions, low to moderate danger).

---

## Official documentation
- Data and reuse terms: https://lawinenwarndienst.bayern.de/presse/
- CAAML format: http://caaml.org/
