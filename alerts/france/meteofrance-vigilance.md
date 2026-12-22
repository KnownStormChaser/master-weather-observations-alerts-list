# Météo-France Vigilance

## What this is
Vigilance is France's official weather warning system. Météo-France gives each department a colour from green to red for nine hazards, for today and tomorrow. The data is open through a free API that needs an account, and also as files that need no account.

Météo-France also sends these warnings to [MeteoAlarm](../eu/meteoalarm.md) in CAP format.

---

## Who issues it
- **Issuing authority:** Météo-France. River flood levels come from [Vigicrues](./vigicrues.md).
- **Country / region:** Mainland France and Corsica, New Caledonia, and French Polynesia. Other overseas territories are available only as PDF files.
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered** (`phenomenon_id` in the data):

| Code | Hazard |
|---|---|
| 1 | Strong wind |
| 2 | Rain and flooding |
| 3 | Thunderstorms |
| 4 | River floods |
| 5 | Snow and ice |
| 6 | Heatwave |
| 7 | Extreme cold |
| 8 | Avalanches |
| 9 | Large waves and coastal flooding |

- **Alert types:** Colour level for each department and hazard, with a timeline
- **Level or colour system** (`color_id`): 1 = green, 2 = yellow, 3 = orange, 4 = red
- **Typical lead time:** Today and tomorrow
- **Not included:** Marine warnings at sea

---

## Alert content and format
- **Format(s):** JSON, plus PDF and PNG maps
- **CAP version and profile:** Not CAP. CAP versions are available through MeteoAlarm.
- **Languages:** French
- **How areas are given:** Department numbers (e.g., `14`). A department number followed by `10` is its coast (e.g., `1410`). The JSON has no shapes; coastal boundaries are on the dataset page.
- **Key fields:** `update_time`, `periods` (`J` = today, `J1` = tomorrow), `domain_id`, `max_color_id`, `phenomenon_id`, and `timelaps_items` with `begin_time`, `end_time`, and `color_id`
- **Updates and cancellations:** Each new issue replaces the last one
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account) for the files; open with registration for the API

**Files, no account needed**
- **Mainland France and Corsica:** https://files.data.gouv.fr/meteofrance/data/vigilance/metropole/
- **New Caledonia:** https://files.data.gouv.fr/meteofrance/data/vigilance/dirnc/
- **French Polynesia:** https://files.data.gouv.fr/meteofrance/data/vigilance/dirpf/
- **Folder pattern:** `{year}/{month}/{day}/{time}/`, with the time in UTC. The levels are in `CDP_CARTE_EXTERNE.json` (mainland), e.g., https://files.data.gouv.fr/meteofrance/data/vigilance/metropole/2026/12/22/150017/CDP_CARTE_EXTERNE.json

**API, free account needed**
- **Sign up:** https://portail-api.meteofrance.fr/web/fr/api/DonneesPubliquesVigilance
- **Levels:** `https://public-api.meteofrance.fr/public/DPVigilance/v1/cartevigilance/encours`
- **Bulletin texts:** `https://public-api.meteofrance.fr/public/DPVigilance/v1/textesvigilance/encours`

**Both**
- **Push delivery:** None
- **Update frequency:** At least twice a day, at 06:00 and 16:00 Paris time, and when the situation changes
- **Polling and rate limits:** 60 API requests per minute
- **Archive depth:** Since 28 November 2022, in the same folders
- **Licence:** Licence Ouverte 2.0 (similar to CC BY)
- **Redistribution conditions:** Credit "Source : Météo-France" and give the date of the last update

---

## Notes
- **The files are described as an archive, but were current when checked.** The five issues checked were posted less than a minute after they were produced. There is no promise that this will continue, so use the API where reliability matters.
- **The mainland files have no bulletin text.** The API has it.
- **List the folder to find the newest issue.** The time in the folder name changes each time.
- **Other overseas territories.** Guadeloupe, Martinique, French Guiana, Réunion, Mayotte, and Saint Pierre and Miquelon are in the API as one ZIP file of PDFs.
- **Data feed vs viewer.** https://vigilance.meteofrance.fr/ is the public map.
- **Checked against live data:** 22 December 2026 (files only: 15 departments at yellow for that day). The API was not tested because it needs an account.

---

## Official documentation
- Dataset page and format guides (French): https://www.data.gouv.fr/datasets/vigilance-meteorologique
- Product descriptions (French): https://confluence-meteofrance.atlassian.net/wiki/spaces/OpenDataMeteoFrance/pages/874741792/Donn+es+expertis+es
