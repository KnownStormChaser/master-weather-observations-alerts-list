# Catalonia Civil Protection Plans (Spain)

## What this is
When a serious hazard threatens Catalonia, the regional government activates an emergency plan for it, such as one for wind, floods, or forest fires. This open dataset lists the plans that are active now, and at which phase.

---

## Who issues it
- **Issuing authority:** Directorate General for Civil Protection, Government of Catalonia, through its emergency centre (CECAT)
- **Country / region:** Catalonia, Spain
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** All hazards with a plan, both natural (such as wind, waves, floods, snow, and forest fires) and other (such as chemical accidents)
- **Alert types:** Status of each emergency plan
- **Level or colour system:** Three phases: pre-alert (`PREALERTA`), alert (`ALERTA`), and emergency (`EMERGÈNCIA`). A pre-alert does not activate the plan.
- **Typical lead time:** Varies. A pre-alert or alert can come before the event.
- **Not included:** Phone alerts (ES-Alert), and the details of individual incidents

---

## Alert content and format
- **Format(s):** JSON and CSV
- **CAP version and profile:** Not CAP
- **Languages:** Catalan
- **How areas are given:** None in the data. The linked PDF notice can name the areas affected.
- **Key fields:** `plaacronim` (short name), `planom` (plan name), `plafase` (phase), `plaactivat` (whether the plan is active), `fasedatahora` (when the phase began), `descripcio` (description), and `comunicatpdf` (link to the notice)
- **Updates and cancellations:** The list shows only the current state. Ended plans are removed.
- **Test messages:** TBD

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **JSON:** https://analisi.transparenciacatalunya.cat/resource/wj9c-j6vf.json
  - **CSV:** https://analisi.transparenciacatalunya.cat/resource/wj9c-j6vf.csv
- **Push delivery:** None
- **Update frequency:** When a plan's status changes
- **Polling and rate limits:** None stated for this dataset
- **Archive depth:** None here. A separate dataset has [counts of past activations](https://analisi.transparenciacatalunya.cat/d/wfei-fjk5).
- **Licence:** The Government of Catalonia's [open data terms](https://web.gencat.cat/ca/generalitat/dades-indicadors/dades-obertes/llicencies)
- **Redistribution conditions:** Credit the Government of Catalonia, give the date of the last update, and do not distort the information

---

## Notes
- **An empty list is normal.** It means that no plan is active or in pre-alert.
- **There is no end time or map area.** For exact areas and times, use the hazard's own feed, such as [AEMET](./aemet-warnings.md) for weather.
- **Times are in day/month/year order,** with no time zone.
- **Data feed vs viewer.** The [dataset page](https://analisi.transparenciacatalunya.cat/Seguretat/Plans-de-protecci-civil-en-fase-de-prealerta-alert/wj9c-j6vf/about_data) explains the phases and fields.
- **Checked against live data:** 22 December 2026 (two plans in the alert phase, for wind and for waves).

---

## Official documentation
- Dataset page (Catalan): https://analisi.transparenciacatalunya.cat/Seguretat/Plans-de-protecci-civil-en-fase-de-prealerta-alert/wj9c-j6vf/about_data
- Open data terms (Catalan): https://web.gencat.cat/ca/generalitat/dades-indicadors/dades-obertes/llicencies
