# MeteoGalicia Weather Warnings (Spain)

## What this is
MeteoGalicia is the Galician government's own weather service. It issues warnings for Galicia, in north-western Spain, separately from the national service, [AEMET](./aemet-warnings.md). They are published as an RSS feed with extra fields for each zone and period.

---

## Who issues it
- **Issuing authority:** MeteoGalicia (Xunta de Galicia)
- **Country / region:** Galicia, Spain, and its coastal waters
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** High and low temperatures, rain over 1 hour and 12 hours, fog, snow, thunderstorms, wind gusts, wind at sea, and waves
- **Alert types:** Warnings
- **Level or colour system:** 1 = yellow, 2 = orange, 3 = red
- **Typical lead time:** About one to two days in the warnings checked
- **Not included:** Floods, forest fires, and avalanches

---

## Alert content and format
- **Format(s):** RSS with structured fields
- **CAP version and profile:** Not CAP
- **Languages:** Galician and Spanish
- **How areas are given:** Zone names and numbers. The zones are described in a separate document.
- **Key fields:** `adversos:TipoAlerta` (hazard and highest level), `zona` (zone), and for each period `dataIni` (start), `dataFin` (end), `nivel` (level), and `comentario` (comment)
- **Updates and cancellations:** The feed shows the current warnings. How a cancelled warning is shown was not seen.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Spanish:** https://servizos.meteogalicia.gal/mgrss/predicion/rssAdversos.action?request_locale=es
  - **Galician:** https://servizos.meteogalicia.gal/mgrss/predicion/rssAdversos.action?request_locale=gl
- **Push delivery:** None
- **Update frequency:** Listed as daily on the Galician open data portal
- **Polling and rate limits:** None found
- **Archive depth:** None in this feed
- **Licence:** CC BY-SA 4.0
- **Redistribution conditions:** Credit MeteoGalicia. Adapted versions must use the same licence.

---

## Notes
- **Do not mix the two services by level.** MeteoGalicia and AEMET each issue their own warnings and use their own zones, so they can differ for the same place.
- **One item can hold several warnings.** Each item covers one hazard, with every zone and period inside it.
- **Dates are in day/month/year order,** with no time zone.
- **Data feed vs viewer.** https://www.meteogalicia.gal/web/predicion/avisos/0 is the public map.
- **Checked against live data:** 22 December 2026 (yellow and orange wave warnings for 23 and 24 December).

---

## Official documentation
- Feed description (Spanish, PDF): https://www.meteogalicia.gal/datosred/infoweb/meteo/docs/rss/RSS_Adversos_es.pdf
- Warning zones (Spanish, PDF): https://www.meteogalicia.gal/datosred/infoweb/meteo/docs/adversos/DefinicionZonasAdversos_es.pdf
- Open data listing and licence (Galician): https://abertos.xunta.gal/catalogo/medio-abiente/-/dataset/0109/predicion-avisos-meteoroloxicos
