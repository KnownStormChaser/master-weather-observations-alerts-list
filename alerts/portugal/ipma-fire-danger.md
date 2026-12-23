# IPMA Forest Fire Danger (Portugal)

## What this is
IPMA publishes a daily forest fire danger level, known as RCM, for every municipality in mainland Portugal. The files cover today and the next two days.

---

## Who issues it
- **Issuing authority:** Instituto Português do Mar e da Atmosfera (IPMA)
- **Country / region:** Mainland Portugal
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Forest fire danger
- **Alert types:** Daily danger level
- **Level or colour system:** 1 = low, 2 = moderate, 3 = high, 4 = very high, 5 = maximum
- **Typical lead time:** Today and the next two days
- **Not included:** Fires that are burning (see [active incidents](./anepc-incidents.md)), Madeira, and the Azores

---

## Alert content and format
- **Format(s):** JSON
- **CAP version and profile:** Not CAP
- **Languages:** Not applicable. The files hold only codes and numbers.
- **How areas are given:** Four-digit municipality codes (DICO), each with a point
- **Key fields:** `dataPrev` (forecast date), `dataRun` (model run date), `fileDate` (file time), `dico` (municipality), and `rcm` (level)
- **Updates and cancellations:** Each new file replaces the last one
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes, for non-profit use
- **Is the data downloadable?** Yes
- **Access tier:** Open with restrictions (no account, but non-profit use only)
- **Primary access:**
  - **Today:** https://api.ipma.pt/open-data/forecast/meteorology/rcm/rcm-d0.json
  - **Tomorrow:** https://api.ipma.pt/open-data/forecast/meteorology/rcm/rcm-d1.json
  - **Day after tomorrow:** https://api.ipma.pt/open-data/forecast/meteorology/rcm/rcm-d2.json
- **Push delivery:** None
- **Update frequency:** Files are listed as refreshed hourly. The levels are daily.
- **Polling and rate limits:** None found
- **Archive depth:** None in this service
- **Licence:** IPMA's own [terms of use](https://api.ipma.pt/)
- **Redistribution conditions:** Free for personal or public use that is not for profit. Credit IPMA, and use its logo with a link when showing its data on a web page. IPMA also asks users to email webmaster@ipma.pt and say what they use the data for.

---

## Notes
- **Available all year.** The files were current in December, when every municipality was at level 1.
- **Maps need a boundary file.** Join the municipality codes to Portugal's official administrative map (CAOP).
- **Data feed vs viewer.** https://www.ipma.pt/pt/riscoincendio/rcm.pt/ is the public map.
- **Checked against live data:** 23 December 2026 (278 municipalities).

---

## Official documentation
- Open data service and terms (Portuguese): https://api.ipma.pt/
