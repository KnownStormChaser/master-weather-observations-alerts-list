# DMI Weather Warnings (Denmark and Greenland)

## What this is
The Danish Meteorological Institute (DMI) issues the official weather warnings for Denmark and for Greenland. The two are published separately:

- **Denmark:** CAP messages through [MeteoAlarm](../eu/meteoalarm.md), and JSON on DMI's website
- **Greenland:** JSON on DMI's website only. **Greenland is not in MeteoAlarm.**

Both are the **issuer's own warnings**. MeteoAlarm passes on the Danish ones.

---

## Who issues it
- **Issuing authority:** Danish Meteorological Institute (Danmarks Meteorologiske Institut)
- **Country / region:** Denmark and its coastal waters, and 11 coastal areas of Greenland
- **Feed operator (if different):** MeteoAlarm, for the Danish CAP messages
- **Feed type:** Issuer's own feed (JSON) / official aggregator (CAP)

---

## Hazards and alert levels
- **Hazards covered:**
  - **Denmark:** wind, thunderstorms and cloudbursts, rain, snow, black ice, fog, high temperatures, high sea levels, and flooding from rivers and lakes
  - **Greenland:** wind, including the *piteraq* (a sudden, violent wind off the ice sheet), and black ice
- **Alert types:** Warnings, and early warnings for days 2 to 5 (Denmark only)
- **Level or colour system:** Three categories:
  - **1:** severe weather (yellow)
  - **2:** dangerous weather (orange)
  - **3:** very dangerous weather (red)
- **Typical lead time:**
  - **Denmark:** up to 36 hours for a warning, and up to five days for an early warning
  - **Greenland:** up to 24 hours for wind, and up to 12 hours for ice
- **Not included:** The Faroe Islands. Neither source had warnings for them.

---

## Alert content and format
- **Format(s):** CAP XML with an Atom index (Denmark), or JSON (Denmark and Greenland)
- **CAP version and profile:** CAP 1.2 with the MeteoAlarm profile. The JSON is not CAP.
- **Languages:** Danish and English. The Greenland JSON is also in Greenlandic.
- **How areas are given:**
  - **CAP:** `EMMA_ID` codes, with no polygons. See [MeteoAlarm](../eu/meteoalarm.md) for the boundary file.
  - **JSON:** the code and name of each area, with separate boundary files (below)
- **Key fields:**
  - **CAP:** `awareness_level`, `awareness_type`, `onset`, `expires`, `description`, and `impacts`
  - **JSON:** `warningActual` (next 48 hours) and `warning5days` (days 2 to 5). Each area has `id`, `name`, `maxWarningCategory`, and a `municipalityWarnings` list with `warningTitle`, `warningText`, `validFrom`, `validTo`, `warningCauseGroup`, and `formattedCategory`.
- **Updates and cancellations:**
  - **CAP:** a warning that ends early gets an `Update` message with `expires` set to the time it was sent
  - **JSON:** holds current warnings only, so an ended warning should simply disappear
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Greenland (JSON):**
  - English: https://www.dmi.dk/dmidk_byvejrWS/rest/json/Greenland/GB/WarningAreas
  - Danish: https://www.dmi.dk/dmidk_byvejrWS/rest/json/greenland/DK/WarningAreas
  - Greenlandic: https://www.dmi.dk/dmidk_byvejrWS/rest/json/kalaallitnunaat/GL/WarningAreas
- **Denmark (JSON):**
  - English: https://www.dmi.dk/dmidk_byvejrWS/rest/json/Denmark/GB/WarningAreas
  - Danish: https://www.dmi.dk/dmidk_byvejrWS/rest/json/Danmark/DK/WarningAreas
- **Denmark (CAP through MeteoAlarm):**
  - Atom index, as listed in the WMO Register: https://feeds.meteoalarm.org/feeds/meteoalarm-legacy-atom-denmark
  - All messages as JSON: https://feeds.meteoalarm.org/api/v1/warnings/feeds-denmark
- **Push delivery:** WebSub and MQTT through MeteoAlarm (Denmark only)
- **Polling and rate limits:** None found for the JSON. Its replies are set to be reused for 5 minutes, so there is no need to ask more often.
- **Archive depth:** None in the JSON. For Denmark, see [MeteoAlarm](../eu/meteoalarm.md).
- **Licence:**
  - **JSON:** **Not stated.** DMI's [open data terms](https://www.dmi.dk/friedata/dokumentation/terms-of-use) (CC BY 4.0) are for its APIs and bulk downloads, and do not mention warnings.
  - **CAP:** MeteoAlarm terms, equivalent to CC BY 4.0 with extra conditions
- **Redistribution conditions:** See [MeteoAlarm](../eu/meteoalarm.md) for the CAP messages. None stated for the JSON.

---

## Zone boundaries
The areas in the JSON match these GeoJSON files, by `komkode`:

- **Denmark:** https://www.dmi.dk/fileadmin/templates/warnings/municipalities2.json (119 municipalities and coastal areas)
- **Greenland:** https://www.dmi.dk/fileadmin/templates/warnings/municipalitiesGL.json (11 areas)

The Greenland areas are Qaanaaq, Upernavik, Uummannaq, Disko, Sisimiut, Maniitsoq, Nuuk, Paamiut, South Greenland, Tasiilaq, and Ittoqqortoormiit. No licence is stated for the files.

---

## Scope note
**The JSON is not a documented public data service.** It is the data behind the warning maps on DMI's website, and warnings are not part of DMI's [open data](https://www.dmi.dk/friedata/dokumentation/basics). It could change without notice. It is included because it is the only source found for Greenland's official warnings. Ask DMI (friedata_kontakt@dmi.dk) before building a service on it.

---

## Notes
- **The JSON fields still need to be checked against a real warning.** No warning was in force for Denmark or Greenland when checked, so both lists were empty. The field names above come from the code of DMI's website.
- **Capital letters matter.** `Greenland/GB` works, but `greenland/GB` gives an empty reply (HTTP 204).
- **An empty Atom index is normal.** MeteoAlarm's JSON for Denmark still held 56 green "no warnings" messages at the time. The Atom index leaves these out.
- **Ignore green messages.** DMI sends one for each hazard every morning when there are no warnings. Their identifiers end in `NOWARNING`.
- **The WMO Register can mislead.** Its map area for DMI includes Greenland, but the feed it lists is for Denmark only.
- **Data feed vs viewer.** The public maps are https://www.dmi.dk/varsler (Denmark) and https://www.dmi.dk/varsler-gronland (Greenland).
- **Checked against live data:** 23 December 2026 (no active warnings; six recent fog warnings for Denmark in MeteoAlarm).

---

## Recent version history
- **2025** — warnings for flooding from rivers and lakes added in Denmark
- **2023** — Greenland's warnings opened to the public on dmi.dk. Before that, they went only to the authorities.

---

## Official documentation
- No documentation of the JSON was found
- Warning criteria for Denmark (Danish): https://www.dmi.dk/varsler/varsler-om-farligt-vejr-i-danmark
- Warnings in Greenland (Danish): https://www.dmi.dk/nyheder/2023/dmi-udvider-varsling-i-gronland
- MeteoAlarm terms: https://meteoalarm.org/en/live/page/terms-and-conditions
