# IMGW-PIB Weather and Hydrological Warnings (Poland)

## What this is
IMGW-PIB is Poland's national weather and water institute. Its public data service has two small JSON files with the warnings in force: one for weather, and one for rivers and drought. The weather warnings are also sent to [MeteoAlarm](../eu/meteoalarm.md), which carries them as CAP.

---

## Who issues it
- **Issuing authority:** Institute of Meteorology and Water Management – National Research Institute (IMGW-PIB)
- **Country / region:** Poland
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:**
  - **Weather:** strong wind, ice on roads, spring frost, thaw, heat, severe cold, heavy rain, heavy snow, freezing rain, blowing snow, dense fog, and thunderstorms
  - **Hydrological:** rapid rises in water level, rivers above their warning or alarm levels, and hydrological drought
- **Alert types:** Warnings
- **Level or colour system:** 1 (yellow), 2 (orange), and 3 (red). Not every hazard uses all three. Drought warnings have no level and show `-1`.
- **Typical lead time:** Not stated in the data service. The weather warnings checked were for the coming night.
- **Not included:** Avalanches, air quality, forest fires, and groundwater

---

## Alert content and format
- **Format(s):** JSON. The weather file was also checked as XML.
- **CAP version and profile:** Not CAP. Use [MeteoAlarm](../eu/meteoalarm.md) for CAP versions of the weather warnings.
- **Languages:** Polish
- **How areas are given:** Codes only, with no shapes
  - **Weather:** four-digit county codes (TERYT)
  - **Hydrological:** province, a text description, and catchment codes
- **Key fields:**
  - **Weather:** `nazwa_zdarzenia` (event), `stopien` (level), `prawdopodobienstwo` (probability in %), `obowiazuje_od` and `obowiazuje_do` (valid from and to), `opublikowano` (published), `tresc` (text), and `teryt` (counties)
  - **Hydrological:** `numer` (number), `zdarzenie` (event), `stopień` (level), `data_od` and `data_do` (valid from and to), `prawdopodobienstwo` (probability in %), `przebieg` (text), and `obszary` (areas)
- **Updates and cancellations:** The files list current warnings. How a changed or cancelled warning is shown was not seen.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Weather warnings:** https://danepubliczne.imgw.pl/api/data/warningsmeteo
  - **Weather warnings, XML:** https://danepubliczne.imgw.pl/api/data/warningsmeteo/format/xml
  - **Hydrological warnings:** https://danepubliczne.imgw.pl/api/data/warningshydro
- **Push delivery:** None
- **Update frequency:** Not stated
- **Polling and rate limits:** None found
- **Archive depth:** Monthly ZIP files since 2017, for [weather](https://danepubliczne.imgw.pl/data/arch/ost_meteo/) (PDF files) and [hydrological](https://danepubliczne.imgw.pl/data/arch/ost_hydro/) warnings (text files)
- **Licence:** IMGW-PIB's own [data regulations](https://danepubliczne.imgw.pl/pl/regulations), in Polish
- **Redistribution conditions:**
  - Credit the source with this text: "Źródłem pochodzenia danych jest Instytut Meteorologii i Gospodarki Wodnej – Państwowy Instytut Badawczy"
  - If you change the data, add: "Dane Instytutu Meteorologii i Gospodarki Wodnej – Państwowego Instytutu Badawczego zostały przetworzone"
  - Private use is free. "High-value data" under EU rules is free for any purpose. Other business use needs an agreement.

---

## Notes
- **Check before commercial use.** The regulations do not say whether the warnings count as high-value data. An older listing on the national open data portal, [dane.gov.pl](https://dane.gov.pl/pl/dataset/919), gives a stricter licence (CC BY-NC-ND 4.0) for a "Warnings" dataset.
- **Times have no time zone.** The weather times matched Polish local time when checked.
- **Watch the field names.** The level is `stopien` in the weather file but `stopień`, with an accent, in the hydrological file.
- **Drought warnings have no real end date.** They show the year 9999.
- **Maps need a boundary file.** Join the county codes to a separate map of Polish counties. No matching file for the catchment codes was found.
- **CSV did not work.** The CSV version of the weather file was empty when checked.
- **Data feed vs viewer.** https://meteo.imgw.pl/ is the public site.
- **Checked against live data:** 22 December 2026 (2 weather warnings for fog, and 13 hydrological warnings, 10 of them for drought).

---

## Official documentation
- API page (Polish): https://danepubliczne.imgw.pl/pl/apiinfo
- Data regulations (Polish): https://danepubliczne.imgw.pl/pl/regulations
- Warning types and levels (Polish, PDF): https://imgw.pl/wp-content/uploads/2024/10/slownik-dla-mediow_cmok_0.pdf
