# Environment Agency Flood Warnings (England)

## What this is
The Environment Agency issues flood alerts and warnings for rivers, the sea, and groundwater in England. They are open in two forms: a **CAP feed**, and a **JSON API** that also covers river levels.

This is the **issuer's own feed**.

---

## Who issues it
- **Issuing authority:** Environment Agency
- **Country / region:** England
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Flooding from rivers, the sea, and groundwater
- **Alert types and levels:** `severityLevel` in the JSON API:

| Level | Name | Meaning |
|---|---|---|
| 1 | Severe flood warning | Severe flooding, danger to life |
| 2 | Flood warning | Flooding is expected, act now |
| 3 | Flood alert | Flooding is possible, be prepared |
| 4 | Warning no longer in force | Ended within about the last 24 hours |

- **Typical lead time:** Not stated in the data
- **Not included:** [Wales](./nrw-floods.md), Scotland, and Northern Ireland

---

## Alert content and format
- **Format(s):** CAP XML with an Atom index; JSON, CSV, RDF, and Turtle from the API
- **CAP version and profile:** CAP 1.2, no profile named
- **Languages:** English
- **How areas are given:** Polygons and a flood area code (`TargetAreaCode`) in CAP. The JSON gives the code and a link to the polygon as GeoJSON.
- **Key fields:**
  - **CAP:** `msgType`, `severity`, `expires`, `description`, `instruction`, `areaDesc`
  - **JSON:** `severity`, `severityLevel`, `description`, `message`, `floodAreaID`, `isTidal`, `timeRaised`, `timeMessageChanged`, `timeSeverityChanged`
- **Updates and cancellations:** In CAP, `Update` messages name the earlier ones in `references`, and ended warnings are sent as `Cancel` with `responseType` = `AllClear`. In JSON, ended warnings have level 4.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **CAP (Atom index):** https://environment.data.gov.uk/cap/flood-alerts.atom
  - **JSON, all:** https://environment.data.gov.uk/flood-monitoring/id/floods
  - **Flood areas:** https://environment.data.gov.uk/flood-monitoring/id/floodAreas
- **Active alerts:** https://environment.data.gov.uk/flood-monitoring/id/floods?min-severity=3 (leaves out ended warnings)
- **Push delivery:** None
- **Polling and rate limits:** No limit found. The API suggests one request every 15 minutes for river levels.
- **Archive depth:** Current warnings, plus those that ended recently
- **Licence:** The JSON API uses the Open Government Licence v3.0. Attribution: "this uses Environment Agency flood and river level data from the real-time data API (Beta)". The CAP feed names Creative Commons BY 4.0.
- **Redistribution conditions:** None stated beyond credit

---

## Notes
- **Which one to use?** Both listed the same 24 areas when checked. CAP has full text, advice, and shapes in one message. JSON has clearer levels and is easier to filter.
- **The CAP feed does not name the level.** It has no headline, and `event` only says `Issue`, `Update`, or `Remove`. Flood alerts and ended warnings were both marked `Minor`. Match `TargetAreaCode` with the JSON API to get the exact level.
- **Most entries can be ended warnings.** Only 2 of the 24 were in force when checked.
- **CAP links use another address.** The Atom index points to messages at `cap-xml.prd.defra.cloud`.
- **Still marked beta.** The JSON API describes itself as a beta service.
- **Data feed vs viewer.** https://check-for-flooding.service.gov.uk/ is the public service.
- **Checked against live data:** 22 December 2026 (2 flood alerts and 22 ended warnings). Levels 1 and 2 were not seen live.

---

## Official documentation
- JSON API reference: https://environment.data.gov.uk/flood-monitoring/doc/reference
- CAP feed on data.gov.uk: https://www.data.gov.uk/dataset/cd279011-2f2c-4337-a86d-52e96b63b593/live-flood-warnings1
