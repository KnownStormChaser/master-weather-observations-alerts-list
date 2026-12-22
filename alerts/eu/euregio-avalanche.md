# Euregio Avalanche Bulletin (Austria and Italy)

## What this is
Avalanche.report is the joint avalanche bulletin of Tyrol and Carinthia in Austria, and South Tyrol and Trentino in Italy. It is published every day in winter as open data, in the CAAML format used by European avalanche services.

This is an **official feed shared by several authorities**. For the other Italian regions, see [AINEVA](../italy/aineva-avalanche.md).

---

## Who issues it
- **Issuing authorities:** The avalanche warning services of Tyrol, Carinthia, Bolzano (South Tyrol), and Trento
- **Country / region:** Western and southern Austria; northern Italy
- **Feed operator:** Avalanche.report (Euregio)
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches
- **Alert types:** Daily avalanche bulletin with danger levels
- **Level or colour system:** European Avalanche Danger Scale: `low`, `moderate`, `considerable`, `high`, `very_high`
- **Typical lead time:** Published at about 17:00 local time, valid for the next 24 hours
- **Not included:** The other Austrian states (see [Austrian avalanche bulletins](../austria/avalanche-bulletins.md))

---

## Alert content and format
- **Format(s):** CAAML v6, as JSON or XML
- **CAP version and profile:** Not CAP. CAAML is the standard format for avalanche bulletins.
- **Languages:** German, Italian, English, French, Spanish, Catalan, and Occitan, in separate files
- **How areas are given:** Region codes only. Boundaries must be downloaded separately from the [EAWS regions](https://gitlab.com/eaws/eaws-regions) project (CC0).
- **Key fields:** `validTime`, `publicationTime`, `dangerRatings` (which can differ above and below a height), `avalancheProblems`, `tendency`, and `regions`
- **Updates and cancellations:** Bulletins can be updated at any time, and the new one replaces the file
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** change `en` to `de`, `it`, `fr`, `es`, `ca`, or `oc` for other languages
  - **JSON:** https://static.avalanche.report/bulletins/latest/EUREGIO_en_CAAMLv6.json
  - **XML:** https://static.avalanche.report/bulletins/latest/EUREGIO_en_CAAMLv6.xml
- **Push delivery:** None
- **Polling and rate limits:** No fixed limit. Requests must be identified by a unique `User-Agent`, and large downloads should be made outside busy times.
- **Archive depth:** Latest bulletin only at these addresses
- **Licence:** CC BY 4.0, including commercial use
- **Redistribution conditions:** Credit the avalanche service of the region with a link to the original, mark any changes, keep your own text separate, and do not present a changed version as the official bulletin. Photos and icons have separate terms.

---

## Notes
- **Check for updates before each use.** The operators ask users not to rely on stored copies.
- **Data feed vs viewer.** https://avalanche.report/ is the public site.
- **Checked against live data:** 22 December 2026 (10 bulletins covering 101 small regions).

---

## Official documentation
- Open data, licence, and terms of use: https://avalanche.report/more/open-data
- CAAML format: http://caaml.org/
