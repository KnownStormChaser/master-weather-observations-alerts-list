# Austrian Avalanche Bulletins

## What this is
Each Austrian state in the Alps has its own avalanche warning service (Lawinenwarndienst), which publishes a daily bulletin in winter. This entry covers the files of five states: Lower Austria, Upper Austria, Salzburg, Styria, and Vorarlberg. They use the CAAML format of European avalanche services.

Tyrol and Carinthia publish through the [Euregio bulletin](../eu/euregio-avalanche.md), which has clear licence terms.

---

## Who issues it
- **Issuing authorities:** The avalanche warning services of the five states
- **Country / region:** Austria
- **Feed type:** Issuers' own feeds

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches
- **Alert types:** Daily avalanche bulletin with danger levels
- **Level or colour system:** European Avalanche Danger Scale: `low`, `moderate`, `considerable`, `high`, `very_high`
- **Typical lead time:** Published at about 17:00 local time, valid for the next 24 hours
- **Not included:** Tyrol and Carinthia (see above)

---

## Alert content and format
- **Format(s):** CAAML v6, as JSON or XML
- **CAP version and profile:** Not CAP. CAAML is the standard format for avalanche bulletins.
- **Languages:** German and English, in separate files
- **How areas are given:** Region codes only (e.g., `AT-05-01`). Boundaries must be downloaded separately from the [EAWS regions](https://gitlab.com/eaws/eaws-regions) project.
- **Key fields:** `validTime`, `publicationTime`, `dangerRatings` (which can differ above and below a height), `avalancheProblems`, `tendency`, and `regions`
- **Updates and cancellations:** A new bulletin replaces the "latest" file
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** latest bulletin in English. Change `_en_` to `_de_` for German, or `.json` to `.xml`.

| State | File |
|---|---|
| Lower Austria | https://static.at-03.lawinen-warnung.eu/bulletins/latest/AT-03_en_CAAMLv6.json |
| Upper Austria | https://static.at-04.lawinen-warnung.eu/bulletins/latest/AT-04_en_CAAMLv6.json |
| Salzburg | https://static.at-05.lawinen-warnung.eu/bulletins/latest/AT-05_en_CAAMLv6.json |
| Styria | https://static.at-06.lawinen-warnung.eu/bulletins/latest/AT-06_en_CAAMLv6.json |
| Vorarlberg | https://static.at-08.lawinen-warnung.eu/bulletins/latest/AT-08_en_CAAMLv6.json |

- **Earlier bulletins:** by date, e.g., https://static.at-05.lawinen-warnung.eu/bulletins/2026-12-22/2026-12-22_AT-05_en_CAAMLv6.json. How far back they go was not checked.
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Licence:** Not stated for these five states
- **Redistribution conditions:** TBD. Ask the state's service before republishing.

---

## Notes
- **The licence is unclear.** The [open data page](https://at-05.lawinen-warnung.eu/more/open-data) on the same platform offers CC BY 4.0, but it names only Tyrol, Carinthia, South Tyrol, and Trentino. It also says that other services' bulletins are not covered.
- **These addresses are not officially documented.** They are listed in [pyAvaCore](https://gitlab.com/albina-euregio/pyAvaCore), an open-source tool for reading European avalanche bulletins, and could change.
- **Data feed vs viewer.** Public sites: [Lower Austria](https://www.lawinenwarndienst-niederoesterreich.at), [Upper Austria](https://oberoesterreich.avalanche-warnings.eu), [Salzburg](https://lawine.salzburg.at), [Styria](https://www.lawine-steiermark.at), and [Vorarlberg](https://warnung.vorarlberg.at).
- **Checked against live data:** 22 December 2026 (all five files current, low to considerable danger).

---

## Official documentation
- No data documentation from the five states was found.
- CAAML format: http://caaml.org/
