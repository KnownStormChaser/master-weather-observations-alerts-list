# Italian Civil Protection Weather and Flood Alerts

## What this is
Italy's Civil Protection Department (Dipartimento della Protezione Civile, DPC) publishes the national alert bulletin (Bollettino di criticità) every day. It gives a green, yellow, orange, or red alert level for floods, landslides, and thunderstorms in each alert zone, for today and tomorrow. The files are open on GitHub as GeoJSON, CAP, shapefile, and other formats.

This is an **official aggregator**: the levels come from the regions and autonomous provinces, and DPC combines them.

**These are Italy's official alerts.** The Italian feed in [MeteoAlarm](../eu/meteoalarm.md) is different: it comes from the Air Force weather service and covers only how strong the weather will be. Its messages say that they do not assess impacts and are not the official alerts.

---

## Who issues it
- **Issuing authorities:** The regional alert centres (Centri Funzionali Decentrati) of Italy's regions and autonomous provinces
- **Country / region:** Italy
- **Feed operator:** Dipartimento della Protezione Civile
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Three risks, each with its own level:
  - **Idraulico:** flooding from larger rivers
  - **Idrogeologico:** landslides, and flooding from small streams
  - **Temporali:** thunderstorms
- **Alert types:** Daily bulletin of alert levels
- **Level or colour system:**

| Level in the data | Colour | Meaning |
|---|---|---|
| `NESSUNA ALLERTA` | Green | No significant events expected |
| `Ordinaria / ALLERTA GIALLA` | Yellow | Ordinary |
| `Moderata / ALLERTA ARANCIONE` | Orange | Moderate |
| `Elevata / ALLERTA ROSSA` | Red | High. Not used for thunderstorms. |

- **Typical lead time:** Today and tomorrow
- **Not included:** Wind, snow, heat, and sea conditions as separate alerts

---

## Alert content and format
- **Format(s):** GeoJSON, TopoJSON, CAP XML (in a ZIP file), shapefile, and PDF
- **CAP version and profile:** CAP 1.2, no profile named
- **Languages:** Italian
- **How areas are given:** Polygons in GeoJSON, with the zone name and its municipalities. **The CAP file has no shapes**, only zone names and codes (e.g., `Camp-2`).
- **Key fields:**
  - **GeoJSON:** `Nome zona`, `Comuni`, `Per rischio idraulico`, `Per rischio temporali`, `Per rischio idrogeologico`, and `Rappresentata nella mappa` (the highest level)
  - **CAP:** `event` (risk and level together), `severity`, `onset`, `expires`, and area codes. One message holds the whole bulletin, with a separate `info` block for each risk, level, and day.
- **Updates and cancellations:** A changed bulletin is published as a new set of files with a later time in the name
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Latest bulletin, with CAP, shapefile, and PDF (ZIP):** https://raw.githubusercontent.com/pcm-dpc/DPC-Bollettini-Criticita-Idrogeologica-Idraulica/master/files/all/latest_all.zip
  - **All files:** https://github.com/pcm-dpc/DPC-Bollettini-Criticita-Idrogeologica-Idraulica/tree/master/files
- **File names:** `{date}_{time}`, e.g., for 22 December 2026 at 14:22:
  - https://raw.githubusercontent.com/pcm-dpc/DPC-Bollettini-Criticita-Idrogeologica-Idraulica/master/files/geojson/20261222_1422_today.json
  - https://raw.githubusercontent.com/pcm-dpc/DPC-Bollettini-Criticita-Idrogeologica-Idraulica/master/files/geojson/20261222_1422_tomorrow.json
  - https://raw.githubusercontent.com/pcm-dpc/DPC-Bollettini-Criticita-Idrogeologica-Idraulica/master/files/xml/20261222_1422.zip (CAP)
- **Push delivery:** None
- **Update frequency:** Daily, normally by 16:00 local time, with extra bulletins when needed
- **Polling and rate limits:** None stated. GitHub's general limits apply.
- **Archive depth:** CAP from February 2018; GeoJSON from January 2020
- **Licence:** CC BY 4.0, according to the repository. **Note:** the metadata file inside the ZIP names CC BY-SA 4.0 instead.
- **Redistribution conditions:** Credit the Dipartimento della Protezione Civile

---

## Notes
- **The issue time varies.** The time in the file name was between 13:40 and 15:18 over the two weeks checked, so list the folder, or read `latest_all.zip`, instead of guessing the name. The ZIP file does not include the GeoJSON files.
- **The full repository is very large.** Download single files instead of cloning it.
- **Severity in CAP.** Yellow alerts were marked `Moderate`. Orange and red were not seen.
- **Weather outlook bulletin.** DPC also publishes the [Bollettino di vigilanza](https://github.com/pcm-dpc/DPC-Bollettini-Vigilanza-Meteorologica), a three-day outlook of significant weather. It is a forecast used to prepare alerts, not an alert. Its XML looks like CAP but is not valid CAP.
- **Regional services.** Some regions publish their own alerts too. Emilia-Romagna, for example, [documents its web services](https://allertameteo.regione.emilia-romagna.it/en/sviluppatori). These were not checked in detail.
- **Data feed vs viewer.** https://mappe.protezionecivile.gov.it/it/mappe-rischi/bollettino-di-criticita/ is the public map.
- **Checked against live data:** 22 December 2026 (187 zones; 8 at yellow for that day and 10 for the next).

---

## Official documentation
- Repository and description (Italian): https://github.com/pcm-dpc/DPC-Bollettini-Criticita-Idrogeologica-Idraulica
- Alert zones (Italian): https://www.protezionecivile.gov.it/it/approfondimento/rischio-meteo-idro--le-zone-di-allerta/
