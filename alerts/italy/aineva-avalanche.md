# AINEVA Avalanche Bulletins (Italy)

## What this is
AINEVA is the association of the avalanche warning services of Italy's Alpine regions. Its site publishes the daily avalanche bulletins of six regions as open data, in the CAAML format used by European avalanche services.

This is an **official aggregator**: each region writes its own bulletin. South Tyrol and Trentino publish theirs with Austria's Tyrol; see [Euregio](../eu/euregio-avalanche.md).

---

## Who issues it
- **Issuing authorities:** The avalanche services of Piedmont, Aosta Valley, Lombardy, Veneto, Friuli Venezia Giulia, and Marche
- **Country / region:** Northern Italy, and part of the central Apennines
- **Feed operator:** AINEVA
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches
- **Alert types:** Daily avalanche bulletin with danger levels
- **Level or colour system:** European Avalanche Danger Scale: `low`, `moderate`, `considerable`, `high`, `very_high`
- **Typical lead time:** Published at about 17:00 local time, for the following day
- **Not included:** South Tyrol and Trentino (see above), and the rest of the Apennines

---

## Alert content and format
- **Format(s):** CAAML v6, as JSON or XML
- **CAP version and profile:** Not CAP. CAAML is the standard format for avalanche bulletins.
- **Languages:** Italian, German, English, and French, in separate files
- **How areas are given:** Region codes only (e.g., `IT-34-BL-04`). Boundaries must be downloaded separately from the [EAWS regions](https://gitlab.com/eaws/eaws-regions) project.
- **Key fields:** `validTime`, `publicationTime`, `dangerRatings` (which can differ above and below a height, such as the treeline), `avalancheProblems`, `tendency`, and `regions`
- **Updates and cancellations:** A new bulletin replaces the file
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** one file for each region and language, `https://bollettini.aineva.it/albina_files/latest/{region}_{language}_CAAMLv6.json` (or `.xml`)

| Region | Code | Example (English) |
|---|---|---|
| Piedmont | `IT-21` | https://bollettini.aineva.it/albina_files/latest/IT-21_en_CAAMLv6.json |
| Aosta Valley | `IT-23` | https://bollettini.aineva.it/albina_files/latest/IT-23_en_CAAMLv6.json |
| Lombardy | `IT-25` | https://bollettini.aineva.it/albina_files/latest/IT-25_en_CAAMLv6.json |
| Veneto | `IT-34` | https://bollettini.aineva.it/albina_files/latest/IT-34_en_CAAMLv6.json |
| Friuli Venezia Giulia | `IT-36` | https://bollettini.aineva.it/albina_files/latest/IT-36_en_CAAMLv6.json |
| Marche | `IT-57` | https://bollettini.aineva.it/albina_files/latest/IT-57_en_CAAMLv6.json |

- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** Latest bulletin only at these addresses
- **Licence:** CC BY 4.0
- **Redistribution conditions:** The data belongs to the region that wrote it, so credit that region's service

---

## Notes
- **The open data page shows only the Veneto links.** The other regions use the same pattern, and all six worked when checked.
- **Some networks are refused.** The files opened in a web browser, but direct downloads from a cloud server were cut off. Test from your own system.
- **Text can contain errors.** The Lombardy file held a leftover "Error: Incomplete joker sentence" message when checked.
- **Seasonal.** Daily bulletins are published in winter.
- **Data feed vs viewer.** https://bollettini.aineva.it/ is the public site.
- **Checked against live data:** 22 December 2026 (all six regions, low to considerable danger).

---

## Official documentation
- Open data and licence (Italian): https://bollettini.aineva.it/more/open-data
- CAAML format: http://caaml.org/
