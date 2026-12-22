# Météo des forêts (French Forest Fire Danger)

## What this is
Météo des forêts is Météo-France's daily summer forecast of forest fire danger. It gives each department in mainland France a level for the next two days, based on the weather and how dry the vegetation is.

---

## Who issues it
- **Issuing authority:** Météo-France
- **Country / region:** Mainland France and Corsica
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Forest fire danger
- **Alert types:** Daily danger level
- **Level or colour system:** 1 = low (green), 2 = moderate (yellow), 3 = high (orange), 4 = very high (red)
- **Typical lead time:** Tomorrow and the day after
- **Not included:** Fires that are burning, and local bans on entering forests

---

## Alert content and format
- **Format(s):** CSV and JSON, plus PNG maps
- **CAP version and profile:** Not CAP
- **Languages:** French
- **How areas are given:** Department numbers
- **Key fields:** `dep_code` (department), `niveau_j1` (level for tomorrow), and `niveau_j2` (level for the day after), as used in the archive files
- **Updates and cancellations:** Each new issue replaces the last one
- **Test messages:** TBD

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open with registration
- **Primary access:** sign up at https://portail-api.meteofrance.fr/web/fr/api/DonneesPubliquesMeteoForets
  - `/carte/encours` returns the levels for all departments (CSV)
  - `/carte/departement/encours` returns the levels for one or all departments
- **Push delivery:** None
- **Update frequency:** Daily at 17:00 Paris time, June to September, with extra issues when needed
- **Polling and rate limits:** TBD
- **Archive depth:** Yearly files since 2024, on a [separate page](https://www.data.gouv.fr/datasets/archives-de-la-meteo-des-forets)
- **Licence:** Licence Ouverte 2.0 (similar to CC BY)
- **Redistribution conditions:** Credit "Source : Météo-France" and give the date of the last update

---

## Notes
- **Seasonal.** Outside June to September the API can return an error or an empty list.
- **Data feed vs viewer.** https://meteofrance.com/meteo-des-forets is the public map.
- **Not checked against live data.** It was out of season on 22 December 2026, and the API needs an account. This entry is based on the official documentation.

---

## Official documentation
- API guide (French): https://confluence-meteofrance.atlassian.net/wiki/spaces/OpenDataMeteoFrance/pages/853934302/API+M+teo+des+for+ts+FR
