# Azores Civil Protection Alerts (Portugal)

## What this is
The Azores regional civil protection service publishes its alerts through a documented JSON service. It carries weather warnings from IPMA, notices about earthquakes that people felt, and other information notes, along with safety advice.

---

## Who issues it
- **Issuing authority:** Serviço Regional de Proteção Civil e Bombeiros dos Açores (SRPCBA). Weather warnings come from [IPMA](./ipma-warnings.md), and earthquake notices from CIVISA, the Azores volcano and earthquake monitoring centre.
- **Country / region:** Azores, Portugal
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Rain, wind, thunderstorms, rough seas, and felt earthquakes. Information notes can cover other topics.
- **Alert types:** Weather warnings, earthquake notices, and information notes
- **Level or colour system:** Yellow, orange, and red for weather. Earthquake notices have no level.
- **Typical lead time:** About one day for the weather warning checked. Earthquake notices come after the event.
- **Not included:** Volcano alert levels as a separate field

---

## Alert content and format
- **Format(s):** JSON, with some fields holding HTML text
- **CAP version and profile:** The service gives a CAP link for each alert, but the links did not work when checked
- **Languages:** Portuguese and English. Descriptions often stay in Portuguese in the English version.
- **How areas are given:** Three island groups: eastern, central, and western
- **Key fields:** `idalerta` (number), `tipo` (type), `titulo_aviso` (title), `aviso` (text), `g_oriental`, `g_central`, and `g_ocidental` (warnings for each island group, with hazard, colour, start, and end), `data` (issue date), and `correcao` (correction)
- **Updates and cancellations:** `correcao` marks corrections and updates to an earlier alert
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Latest 10 alerts, English:** https://www.prociv.azores.gov.pt/alertas/api/?lang=en&limit_last_alerts=10
  - **Latest 10 alerts, Portuguese:** https://www.prociv.azores.gov.pt/alertas/api/?lang=pt&limit_last_alerts=10
- **Push delivery:** None
- **Update frequency:** As alerts are issued
- **Polling and rate limits:** None found
- **Archive depth:** Since December 2015
- **Licence:** Not stated
- **Redistribution conditions:** Not stated. The weather warnings are IPMA's, whose terms allow only non-profit use.

---

## Notes
- **Always set `limit_last_alerts`.** Without it, the service returns the whole archive, which was about 18 MB.
- **The list is not a list of active alerts.** Old alerts stay in it, so check the start and end times.
- **Earthquake details are in the text.** The magnitude and place are not in separate fields. [IPMA's earthquake file](./ipma-earthquakes.md) has them as data.
- **Data feed vs viewer.** https://www.prociv.azores.gov.pt/alertas/ is the public site.
- **Checked against live data:** 23 December 2026 (3,142 alerts in the archive, the newest a rain warning from 22 December).

---

## Official documentation
- Service description (Portuguese): https://www.prociv.azores.gov.pt/developer/
