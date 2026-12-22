# Polish Avalanche Bulletins

## What this is
Two mountain rescue services publish avalanche bulletins in Poland: TOPR for the Tatras, and GOPR for the other mountains. Both have JSON files based on CAAML, the standard format for avalanche bulletins.

---

## Who issues it
- **Issuing authority:** Tatra Volunteer Search and Rescue (TOPR) and Mountain Volunteer Search and Rescue (GOPR)
- **Country / region:** Poland
  - **TOPR:** High Tatras and Western Tatras
  - **GOPR:** Karkonosze, Babia Góra, and Bieszczady. Śnieżnik Kłodzki, Pilsko, and Pieniny are also listed, but had no current bulletin when checked.
- **Feed type:** Issuers' own feeds

---

## Hazards and alert levels
- **Hazards covered:** Avalanches
- **Alert types:** Bulletins with a danger level
- **Level or colour system:** European avalanche danger scale: low, moderate, considerable, high, and very high
- **Typical lead time:** About one day. The TOPR bulletin checked ran from the evening of 22 December to the evening of 23 December.
- **Not included:** Slovak and Czech sides of the mountains

---

## Alert content and format
- **Format(s):** JSON based on CAAML v6
- **CAP version and profile:** Not CAP
- **Languages:** Polish and English. TOPR marks its English text as an automatic translation. GOPR's English version leaves out most of the text.
- **How areas are given:** Region names and codes, with no shapes
- **Key fields:** `bulletinId`, `publicationTime`, `validTime`, `regions`, `dangerRatings` (`mainValue` and `elevation`), `avalancheProblems`, and `tendency`
- **Updates and cancellations:** How a revised bulletin is shown was not checked
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **TOPR, by date:** `https://lawiny.topr.pl/wp-content/uploads/caaml/caaml_{language}_{YYYY-MM-DD}.json`, with `pl` or `en`
  - Example: https://lawiny.topr.pl/wp-content/uploads/caaml/caaml_en_2026-12-22.json
  - **GOPR, all regions:** https://lawiny.gopr.pl/api/bulletins
- **Push delivery:** None
- **Update frequency:** The TOPR files for 21 and 22 December were both available. No schedule was found for either service.
- **Polling and rate limits:** None found
- **Archive depth:** TBD
- **Licence:** Not stated. The TOPR website says "All rights reserved".
- **Redistribution conditions:** Not stated. Ask TOPR or GOPR before republishing.

---

## Notes
- **These addresses are not documented.** They are used by the open-source [pyAvaCore](https://gitlab.com/albina-euregio/pyAvaCore) project, and could change without notice.
- **Check the date in the GOPR file.** It keeps old records for regions with no current bulletin. Three of them were from November 2024 and had no danger level.
- **The files do not follow the standard exactly.** Date formats differ, and TOPR's times have no time zone. GOPR also adds embedded images, which make the file larger.
- **Data feed vs viewer.** https://lawiny.topr.pl/ and https://lawiny.gopr.pl/ are the public sites.
- **Checked against live data:** 22 December 2026 (TOPR and three GOPR regions had bulletins from the same day).

---

## Official documentation
- No official data documentation was found
- CAAML avalanche bulletin format: http://caaml.org/
- European avalanche danger scale: https://www.avalanches.org/standards/avalanche-danger-scale/
