# Spanish Pyrenees Avalanche Bulletins

## What this is
Three regional services publish avalanche bulletins for the Spanish Pyrenees, each with its own data files: the Val d'Aran avalanche centre, the Government of Aragon, and Catalonia's mapping and geology institute (ICGC).

---

## Who issues it
- **Issuing authority:**
  - **Val d'Aran:** Centre de Lauegi d'Aran (Conselh Generau d'Aran)
  - **Aragon:** Aludes Aragón (Civil Protection, Government of Aragon)
  - **Catalonia:** Institut Cartogràfic i Geològic de Catalunya (ICGC)
- **Country / region:** Pyrenees of Aragon and Catalonia, Spain
- **Feed type:** Issuers' own feeds

---

## Hazards and alert levels
- **Hazards covered:** Avalanches
- **Alert types:** Daily bulletins with a danger level
- **Level or colour system:** European avalanche danger scale: 1 low, 2 moderate, 3 considerable, 4 high, and 5 very high
- **Typical lead time:** About one day
- **Not included:** Navarre and mountains outside the Pyrenees. [AEMET](./aemet-warnings.md) includes avalanches in its weather warnings.

---

## Alert content and format
- **Format(s):** CAAML v6 (JSON and XML) for Val d'Aran and Aragon. ICGC uses its own JSON layout.
- **CAP version and profile:** Not CAP
- **Languages:** Several, including English and Spanish, for Val d'Aran and Aragon. ICGC has Catalan, Spanish, and English.
- **How areas are given:** Region names and codes, with no shapes
- **Key fields:**
  - **Val d'Aran and Aragon:** `validTime`, `regions`, `dangerRatings`, `avalancheProblems`, and `publicationTime`
  - **ICGC:** `nom_zona` (zone), `grau_perill_primari` and `grau_perill_secundari` (main and second danger level), `datavalidesabutlleti` (valid date), and `problems`
- **Updates and cancellations:** The `latest` files are replaced by each new bulletin
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Val d'Aran:** https://static.lauegi.report/albina_files/latest/ES-CT-L_en_CAAMLv6.json
  - **Aragon:** https://static-aludes.aragon.es/bulletins/latest/ES-AR_en_CAAMLv6.json
  - **Catalonia (ICGC), by date:** `https://bpa.icgc.cat/api/apiext/butlletiglobal?values={YYYY-MM-DD};{language}`, where the language is `1` (Catalan), `2` (Spanish), or `3` (English)
  - For Val d'Aran and Aragon, replace `en` with `es` for Spanish, and `.json` with `.xml` for XML
- **Push delivery:** None
- **Update frequency:** Daily in the winter season
- **Polling and rate limits:** None found
- **Archive depth:** TBD. Bulletins can be requested by date.
- **Licence:**
  - **Val d'Aran:** Not stated
  - **Aragon:** Its open data page says that all data is available for free, but names a licence only for its software
  - **ICGC:** CC BY 4.0 for its geographic information in general. The bulletin is not named.
- **Redistribution conditions:** Credit the service that issued the bulletin. Ask Val d'Aran and Aragon before republishing.

---

## Notes
- **These addresses are not fully documented.** They are used by the open-source [pyAvaCore](https://gitlab.com/albina-euregio/pyAvaCore) project. Aragon's open data page lists older addresses with the code for Val d'Aran (`ES-CT-L`).
- **Two services cover Val d'Aran.** ICGC's zone "Aran - Franja Nord Pallaresa" overlaps the Val d'Aran bulletin.
- **Data feed vs viewer.** https://lauegi.report/, https://aludes.aragon.es/, and https://bpa.icgc.cat/ are the public sites.
- **Checked against live data:** 22 December 2026 (all three had bulletins valid into 23 December, with danger levels from 1 to 3).

---

## Official documentation
- Aragon open data page (Spanish): https://aludes.aragon.es/en/more/open-data
- ICGC terms of use: https://icgc.cat/en/Web/Help/Re-use-of-the-information
- CAAML avalanche bulletin format: http://caaml.org/
