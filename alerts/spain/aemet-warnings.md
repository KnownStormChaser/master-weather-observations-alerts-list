# AEMET Weather Warnings (Spain)

## What this is
AEMET is Spain's national weather service. It publishes its severe weather warnings, known as Meteoalerta, as CAP files with RSS and Atom indexes for the whole country and for each region. The same warnings are sent to [MeteoAlarm](../eu/meteoalarm.md).

---

## Who issues it
- **Issuing authority:** Agencia Estatal de Meteorología (AEMET)
- **Country / region:** Spain, including the Balearic Islands, Canary Islands, Ceuta, and Melilla
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Rain, snow, wind, thunderstorms, high and low temperatures, coastal hazards, airborne dust, fog, thaw, avalanches, sudden coastal gales (*galernas*), and sudden sea level changes in harbours (*rissagas*)
- **Alert types:** Warnings
- **Level or colour system:** Yellow, orange, and red. Green means no warning.
- **Typical lead time:** Up to 72 hours
- **Not included:** River floods, forest fires, earthquakes, and volcanoes

---

## Alert content and format
- **Format(s):** CAP 1.2 XML, with RSS and Atom indexes
- **CAP version and profile:** CAP 1.2, with AEMET's own codes described in Annex 3 of the Meteoalerta plan
- **Languages:** Spanish and English. Forecaster comments can appear in Spanish inside the English text.
- **How areas are given:** Polygons and AEMET zone codes
- **Key fields:** `event`, `severity`, `onset`, `expires`, `headline`, `description`, and `polygon`. AEMET's own fields give the colour level, the measured value (such as 40 mm in 12 hours), and the probability.
- **Updates and cancellations:** `Update` messages name the earlier message in `references`. The plan also allows `Cancel`, but none were seen.
- **Test messages:** The plan describes a `Test` status. None were seen.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account) for the feeds. The AEMET OpenData API needs a free key.
- **Primary access:**
  - **All of Spain, Atom:** https://www.aemet.es/documentos_d/eltiempo/prediccion/avisos/rss/CAP_AFAE_ATOM.xml
  - **All of Spain, RSS:** https://www.aemet.es/documentos_d/eltiempo/prediccion/avisos/rss/CAP_AFAE_RSS.xml
  - **By region:** `https://www.aemet.es/documentos_d/eltiempo/prediccion/avisos/rss/CAP_AFAC{61–79}_ATOM.xml` (for example, 69 is Catalonia)
  - **Smaller areas:** provinces, islands, and zones are linked from the [feed list](https://www.aemet.es/en/rss_info/avisos/esp)
  - **API:** [AEMET OpenData](https://opendata.aemet.es/), for the latest warnings and the archive
- **Push delivery:** None
- **Update frequency:** Whenever the warnings change
- **Polling and rate limits:** None found for the feeds
- **Archive depth:** Since 18 June 2018, through the API
- **Licence:** AEMET's own [legal notice](https://www.aemet.es/es/nota_legal), which allows commercial and non-commercial reuse
- **Redistribution conditions:** Credit AEMET ("© AEMET" or "Información elaborada por la Agencia Estatal de Meteorología"), give the date of the last update, and do not suggest that AEMET supports your use. Products that add to the data must also name AEMET as the source.

---

## Notes
- **One file has everything.** The first item in the main feeds links to a `tar.gz` file with every active CAP message. Its name changes with each update, so read the feed to find it.
- **The "wah" feeds leave that file out.** `CAP_AFAE_wah_RSS.xml`, the address listed by the WMO, has the same warnings but no link to the full file.
- **Filter out green messages.** The full file also has CAP messages that say there is no warning. They have severity `Minor`, and made up 177 of the 268 messages when checked.
- **API keys expire.** New AEMET OpenData keys last three months. The API was not tested, because it needs a key.
- **Data feed vs viewer.** https://www.aemet.es/en/eltiempo/prediccion/avisos is the public map.
- **Checked against live data:** 22 December 2026 (91 yellow and orange warnings, updated the same evening).

---

## Official documentation
- Feed list and description: https://www.aemet.es/en/rss_info/avisos/esp
- CAP format, Meteoalerta Annex 3 (Spanish, PDF): https://www.aemet.es/documentos/es/eltiempo/prediccion/avisos/plan_meteoalerta/METEOALERTA_ANX3_CAP.pdf
- Warning levels and thresholds: https://www.aemet.es/en/eltiempo/prediccion/avisos/ayuda
- Legal notice (Spanish): https://www.aemet.es/es/nota_legal
