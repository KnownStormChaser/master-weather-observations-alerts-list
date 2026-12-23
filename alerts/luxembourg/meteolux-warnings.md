# MeteoLux Weather Warnings (Luxembourg)

## What this is
MeteoLux is Luxembourg's national weather service. It publishes its current weather warnings through an open API and as CSV files. The same service sends warnings to [LU-Alert](./lu-alert.md) and [MeteoAlarm](../eu/meteoalarm.md), which use CAP.

---

## Who issues it
- **Issuing authority:** MeteoLux, part of the Air Navigation Administration (ANA)
- **Country / region:** Luxembourg
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Wind, rain, thunderstorms, snow, freezing rain, cold, and heat. Floods, ozone, and fine particles can also be shown, but other agencies issue those.
- **Alert types:** Warnings
- **Level or colour system:** Yellow (potential danger), orange (danger), and red (major danger). Green means no warning.
- **Typical lead time:** Not stated
- **Not included:** Earthquakes and fires

---

## Alert content and format
- **Format(s):** JSON (API) or CSV
- **CAP version and profile:** Not CAP. Use LU-Alert or MeteoAlarm for CAP.
- **Languages:** French, German, and English. The API also offers Luxembourgish.
- **How areas are given:** North, south, or the whole country
- **Key fields:**
  - **API:** `datetimeStart`, `datetimeEnd`, `level`, `type`, `region`, and `description`
  - **CSV:** `NORTH`, `SOUTH`, `DESCRIPTION`, `COLOR`, `ICON` (type of hazard), `START_VALIDITY_DATE`, and `END_VALIDITY_DATE`
- **Updates and cancellations:** Only current warnings are listed. There are no cancellation messages.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **API:** https://metapi.ana.lu/api/v1/metweb/warnings?lang=en&lat=49.61&long=6.13
  - **CSV, English:** https://data.public.lu/fr/datasets/r/5e41bef8-338b-4ec1-97d8-cad6e08b3421
  - **CSV, French:** https://data.public.lu/fr/datasets/r/878bae1b-8324-429c-bbe0-6e3a11ee9f62
  - **CSV, German:** https://data.public.lu/fr/datasets/r/c13e4827-2ad3-48ae-9d60-83583829102c
- **Push delivery:** None found
- **Update frequency:** Listed as continuous
- **Polling and rate limits:** None found
- **Archive depth:** Current warnings only. LU-Alert has past MeteoLux alerts since July 2025.
- **Licence:** CC0 1.0 (public domain)
- **Redistribution conditions:** None

---

## Notes
- **The API needs a location.** Give `lat` and `long`, or a `city` number. To cover the whole country, ask for one place in the north and one in the south.
- **API levels are 2, 3, and 4.** These should match yellow, orange, and red, but the API guide does not say so.
- **An empty result means no warnings.** The API returns `[]`, and the CSV has only its header.
- **The CSV files are split by semicolons,** and the first two lines are not data. The dataset page still describes an older layout.
- **CSV hazard numbers:** 02 wind, 03 rain, 04 snow, 05 freezing rain, 06 thunderstorm, 09 heat, 10 frost, 11 flooding, 13 ozone, and 14 fine particles.
- **There is also a [JSON file](https://data.public.lu/en/datasets/hvd-annex-3-meteorological-weather-warnings-for-the-grand-duchy-of-luxembourg/)** with the same fields as the CSV. When checked, it was a day older than the CSV.
- **Data feed vs viewer.** https://meteolux.public.lu/fr/vigilances/aujourdhui-demain.html is the public page.
- **Checked against live data:** 23 December 2026. No warnings were active, so the details of a live warning were not checked.

---

## Official documentation
- API guide: https://metapi.ana.lu/api/v1/docs
- CSV dataset page: https://data.public.lu/en/datasets/meteolux-weather-warnings-for-the-grand-duchy-of-luxembourg-1/
- Warning levels (French): https://meteolux.public.lu/fr/vigilances/definition-vigilances.html
