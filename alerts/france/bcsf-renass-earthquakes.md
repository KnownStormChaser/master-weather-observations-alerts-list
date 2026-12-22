# BCSF-Rénass Earthquakes (France)

## What this is
BCSF-Rénass is France's national earthquake information service, based in Strasbourg. It publishes earthquakes in France, its overseas territories, and larger ones worldwide through a standard earthquake search service.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** BCSF-Rénass (University of Strasbourg and CNRS), with the volcano observatories of the Institut de Physique du Globe de Paris and the Mayotte monitoring network (REVOSIMA) for overseas areas
- **Country / region:** France, including the Antilles, Réunion, and Mayotte, plus larger earthquakes worldwide
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes. Quarry blasts, explosions, and events caused by human activity are also listed.
- **Alert types:** Event reports, first automatic and then checked by an analyst
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, tsunami alerts, and volcano alert levels

---

## Alert content and format
- **Format(s):** GeoJSON, pipe-separated text, and QuakeML
- **CAP version and profile:** Not CAP. The service follows the international FDSN standard.
- **Languages:** French and English descriptions in GeoJSON
- **How areas are given:** A point, with depth
- **Key fields:** `time` (UTC), `mag`, `magType`, `depth`, `type`, `automatic` (true until checked), `description`, and `url`
- **Updates and cancellations:** How revised or removed events are shown was not checked
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Search service:** `https://api.franceseisme.fr/fdsnws/event/1/query`
  - Example, GeoJSON: https://api.franceseisme.fr/fdsnws/event/1/query?starttime=2026-12-15T00:00:00&format=json
  - Example, text: https://api.franceseisme.fr/fdsnws/event/1/query?starttime=2026-12-15T00:00:00&format=text
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** TBD
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit BCSF-Rénass

---

## Notes
- **Filter by event type.** Only 222 of the 441 events in the week checked were marked as earthquakes. Another 76 were quarry blasts, and 125 had no type yet.
- **Use the full time format.** Write `starttime` with the time included, as in the examples. Requests with only a date failed with a server error when checked.
- **Data feed vs viewer.** https://renass.unistra.fr/en/zones/ is the public site.
- **Checked against live data:** 22 December 2026 (newest event about 5 hours old).

---

## Official documentation
- Data access (French): https://docs.franceseisme.fr/fr/data/acces-donnees/
- Licence: https://renass.unistra.fr/en/legale-notice/
- FDSN web service standard: https://www.fdsn.org/webservices/
