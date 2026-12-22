# Météo-France Avalanche Bulletins

## What this is
Météo-France publishes a daily avalanche bulletin (Bulletin d'estimation du risque d'avalanche, or BRA) for each mountain area in the French Alps, Pyrenees, and Corsica. Current bulletins are open through a free API that needs an account. Earlier bulletins can be downloaded without one.

---

## Who issues it
- **Issuing authority:** Météo-France
- **Country / region:** French Alps, Pyrenees, and Corsica
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Snow avalanches
- **Alert types:** Daily avalanche bulletin with danger levels
- **Level or colour system:** European Avalanche Danger Scale, as numbers from 1 (low) to 5 (very high)
- **Typical lead time:** Published at about 16:00 Paris time, for the following day, with an outlook for the day after
- **Not included:** Other hazards

---

## Alert content and format
- **Format(s):** XML in Météo-France's own layout, or PDF, plus PNG images
- **CAP version and profile:** Not CAP, and not the CAAML format that most other Alpine countries use
- **Languages:** French
- **How areas are given:** The name and number of the mountain area (massif). Boundaries are in a GeoJSON file on the archive page.
- **Key fields:** `MASSIF`, `DATEBULLETIN`, `DATEVALIDITE`, `AMENDEMENT` (whether it is a correction), `RISQUE1` and `RISQUE2` (danger below and above `ALTITUDE`), `RISQUEMAXI` (highest level), and `RISQUEMAXIJ2` (outlook)
- **Updates and cancellations:** A corrected bulletin has `AMENDEMENT="true"`
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open with registration for current bulletins; open (no account) for the archive
- **Primary access:**
  - **Current bulletins (API):** sign up at https://portail-api.meteofrance.fr/web/fr/api/DonneesPubliquesBRA
  - `/liste-massifs` lists the mountain areas, and `/massif/BRA` returns the bulletin for one of them
- **Archive, no account:** https://files.data.gouv.fr/meteofrance/data/BULLETIN/BRA/
- **Push delivery:** None
- **Season:** Early November to early June
- **Polling and rate limits:** 100 API requests per minute
- **Archive depth:** Since March 2016
- **Licence:** Licence Ouverte 2.0 (similar to CC BY)
- **Redistribution conditions:** Credit "Source : Météo-France" and give the date of the last update

---

## Notes
- **The archive is too late for current use.** The bulletin checked was posted about a day after it was issued, close to the end of its validity.
- **Vigilance also covers avalanches.** It gives a colour for each department when the danger is unusual. See [Météo-France Vigilance](./meteofrance-vigilance.md).
- **Data feed vs viewer.** https://meteofrance.com/meteo-montagne is the public site.
- **Checked against live data:** 22 December 2026 (archive only: 35 bulletins for 21 December). The API was not tested because it needs an account.

---

## Official documentation
- API page (French): https://www.data.gouv.fr/dataservices/api-bulletin-avalanche
- Archive, format guide, and boundaries (French): https://www.data.gouv.fr/datasets/archive-des-bulletins-avalanches
