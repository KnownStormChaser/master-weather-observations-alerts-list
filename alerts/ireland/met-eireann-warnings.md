# Met Éireann Weather Warnings (Ireland)

## What this is
Met Éireann is Ireland's national weather service. It publishes its land and marine warnings as CAP files with an RSS index, and as simpler JSON files. Its warnings are also sent to [MeteoAlarm](../eu/meteoalarm.md).

---

## Who issues it
- **Issuing authority:** Met Éireann
- **Country / region:** Ireland and its coastal waters. Northern Ireland's land warnings come from the UK [Met Office](../uk/metoffice-warnings.md).
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Wind, rain, snow, ice, thunderstorms, fog, high and low temperatures, gales at sea, and small craft warnings. Potato blight advisories and general weather advisories use the same feeds.
- **Alert types:** Warnings and advisories
- **Level or colour system:** Yellow (CAP `Moderate`), orange (`Severe`), and red (`Extreme`)
- **Typical lead time:** About one to two days in the warnings checked
- **Not included:** River flood forecasts, forest fire notices, and earthquakes

---

## Alert content and format
- **Format(s):** CAP 1.2 XML with an RSS index, and JSON
- **CAP version and profile:** CAP 1.2, with MeteoAlarm's `awareness_type` and `awareness_level` fields
- **Languages:** English
- **How areas are given:** Codes only, with no shapes. Counties use FIPS codes (such as `EI10`), and sea areas use MeteoAlarm's EMMA codes (such as `EI811`).
- **Key fields:**
  - **CAP:** `event`, `severity`, `onset`, `expires`, `headline`, `description`, and `areaDesc`
  - **JSON:** `capId`, `type`, `level`, `issued`, `updated`, `onset`, `expiry`, `headline`, `description`, and `regions`
- **Updates and cancellations:** CAP `Update` messages name the earlier one in `references`. If a warning has not expired but is no longer in the RSS feed, it has been cancelled.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **RSS index to CAP files:** https://www.met.ie/warningsxml/rss.xml
  - **All warnings, JSON:** https://www.met.ie/Open_Data/json/warning_ALL.json
  - **Land warnings only, JSON:** https://www.met.ie/Open_Data/json/warning_IRELAND.json
  - **One sea area, JSON:** `https://www.met.ie/Open_Data/json/warning_{code}.json`, with codes from `EI805` to `EI822`
- **Push delivery:** None
- **Update frequency:** Listed as continuous
- **Polling and rate limits:** None found
- **Archive depth:** Since April 2012, as [yearly files](https://opendata2.met.ie/opendata2/warnings/archivedwarnings/)
- **Licence:** [Met Éireann Custom Open Data Licence](https://data.gov.ie/dataset/weather-warnings), which is CC BY 4.0 with extra conditions. The archive is listed as plain CC BY 4.0.
- **Redistribution conditions:** Credit Met Éireann. Do not change a warning's times, area, description, severity, certainty, event, or headline. Keep warnings up to date and remove expired ones.

---

## Notes
- **`warning_IRELAND.json` leaves out marine warnings.** It was empty when checked, while `warning_ALL.json` had three. An empty list (`[]`) means that there are no warnings of that kind.
- **The warning system changed in autumn 2026.** Snow and ice are now separate, warnings can be linked to a named storm, and one warning can cover two hazards. A warning for two hazards is sent as two CAP files. The new layout was live when checked, but no two-hazard warning was active.
- **Matching the two CAP files of a pair.** In Met Éireann's sample files, the first part of the `identifier` is the same for both files, and only the ending is different. Use the full `identifier` when removing duplicates.
- **Descriptions contain HTML.** Remove tags such as `<p>` before showing the text.
- **The older guide is out of date.** The PDF from 2020 says that marine warnings are not in the feeds, but they are now.
- **Data feed vs viewer.** https://www.met.ie/warnings is the public map.
- **Checked against live data:** 23 December 2026 (three marine warnings: one gale and two small craft).

---

## Official documentation
- Dataset page and licence: https://data.gov.ie/dataset/weather-warnings
- Changes to the warning system, 2026 (Word file): https://opendata2.met.ie/opendata2/warningsAnnouncement/WarningSystemUpgrade_KeyBenefits.docx
- Sample files for the new layout: https://opendata2.met.ie/opendata2/warningsAnnouncement/
- Feed description, 2020 (PDF): https://www.met.ie/Open_Data/Warnings/Met_Eireann_Warning_description_June2020.pdf
