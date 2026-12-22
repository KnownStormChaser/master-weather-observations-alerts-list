# Alert Ready / NAAD System (Canada)

## What this is
The **National Alert Aggregation and Dissemination (NAAD) System** is the technical backbone of Canada's national public alerting system, known to the public as **Alert Ready**. It collects alerts from authorized federal, provincial, territorial, and local authorities and passes them to broadcasters, wireless carriers, and anyone else who connects.

This is an **official aggregator run by a private company**. Pelmorex, the owner of The Weather Network, operates it under orders from the federal broadcasting regulator (CRTC). Pelmorex does not write the alerts: government authorities issue them, and the system passes them on unchanged apart from an added digital signature.

For weather alerts alone, the issuer's own feed is the better source. See [Environment Canada Weather Alerts](./eccc-alerts.md).

---

## Who issues it
- **Issuing authorities:** Government agencies authorized to use the system, including Environment and Climate Change Canada (ECCC), Natural Resources Canada, provincial and territorial emergency management organizations, police, and municipalities
- **Country / region:** Canada
- **Feed operator:** Pelmorex, under CRTC Broadcasting Orders 2009-340 and 2009-340-1, with advice from a Governance Council of public and private members
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** All hazards: weather, wildfire, flood, tsunami, earthquake, hazardous materials, drinking water, AMBER Alerts, and others. **Most messages are weather alerts from ECCC.**
- **Alert types:** Set by each issuer. There is no common warning / watch / advisory scheme.
- **Level or colour system:** None shared by all issuers. ECCC messages include their own colour. Alerts serious enough to interrupt TV, radio, and phones are marked with `Broadcast_Immediately` = `Yes` and `WirelessImmediate` = `Yes`.
- **Typical lead time:** Varies by issuer and hazard
- **Not included:** Local notices that an authority chooses not to send through the system

---

## Alert content and format
- **Format(s):** CAP XML, with an Atom index that includes GeoRSS polygons
- **CAP version and profile:** CAP 1.2 with the Canadian Profile (`profile:CAP-CP:0.4`)
- **Languages:** English and French where the issuer provides both. **Some alerts are in one language only.** The Atom index has a separate entry for each `info` block, so one alert often appears two or more times.
- **How areas are given:** Polygons, sometimes circles, and Statistics Canada geographic codes in the CAP message. The Atom index has the shapes but not the codes.
- **Key fields:** The index repeats `status`, `msgType`, `severity`, `urgency`, `certainty`, `language`, and `event` as Atom categories, which makes filtering easy
- **Updates and cancellations:** `Update` and `Cancel` messages that name the earlier messages in `references`
- **Test messages:** **Present in the live feed.** Discard anything where `status` is not `Actual`. That is not enough by itself: public awareness tests, normally held each May and November, are sent as `Actual` with the event code `testMessage`.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Atom index (new address):** https://rss.alertready.ca/
  - **CAP messages:** linked from each entry, on `https://cap.alertready.ca/`
  - **Older addresses:** https://rss.naad-adna.pelmorex.com/, with `rss1.` and `rss2.` variants, and CAP files on `capcp1.` and `capcp2.naad-adna.pelmorex.com`. These still worked on 22 December 2026 but **will be shut down** once distributors have moved. No date has been announced.
- **Active alerts:** There is no active-only list. The index covers alerts **issued in the last 48 hours**, so it includes expired and replaced messages, and it drops long-running alerts that are still in force but were not updated recently.
- **Push delivery:** TCP stream on port 8080 at `streaming1.naad-adna.pelmorex.com` and `streaming2.naad-adna.pelmorex.com`. It sends raw CAP XML, plus a heartbeat every minute that lists the last 10 alerts. Pelmorex recommends connecting to both. A more secure port was added in 2026; its details are **TBD**, as they are not in the current public user guide.
- **Polling and rate limits:** None published. The operator says that the Atom index is for viewing and checking alerts, and **should not feed an automated 24/7 system**. Use the TCP stream for that.
- **Archive depth:** 48 hours in the index and the CAP repository. Past messages are posted at https://alertsarchive.pelmorex.com/.
- **Licence:** **No open licence is stated.** The terms of use provide the feeds "as is" and limit liability. They neither grant nor forbid reuse. See the scope note.
- **Redistribution conditions:** None stated in the terms. Guidance for public display is in the Common Look and Feel document below.

---

## Scope note
- **Private operator.** This catalog leaves out alerts written or reissued by private companies. This system is included because the federal regulator ordered it, only authorized governments can issue alerts through it, and Canada's entry in the WMO Register of Alerting Authorities points to it.
- **Open access, unclear licence.** Anyone can connect at no charge, but there is no open-data licence. To republish weather alerts, take them from [ECCC](./eccc-alerts.md), whose licence allows it.
- **Non-weather hazards.** The feed carries every kind of public alert. To keep only weather, start with the CAP category `Met`. ECCC also uses `Env` for some alerts.

---

## Provincial feeds
Two provinces also publish CAP feeds of their own. They are listed here rather than as separate entries because they carry few weather alerts beyond ECCC's own, and because their data has no confirmed open licence.

| Province | Feed | What was found (December 2026) |
|---|---|---|
| **Alberta** (Alberta Emergency Alert) | https://www.alberta.ca/data/aea/rss/feed-full.atom | Atom with links to CAP 1.2 files. One entry when checked, a municipal water supply alert that was also in the national feed. Past files show that some ECCC warnings are carried too. |
| **Saskatchewan** (SaskAlert) | https://emergencyalert.saskatchewan.ca/sapublic/feed.atom | Atom with links to CAP 1.2 files. Three current entries: two ECCC orange warnings and one municipal drinking water advisory. |

- **Alberta's older address.** The WMO Register still lists `emergencyalert.alberta.ca/aeapublic/feed.atom`. Alberta's own alert page now links to the feed in the table instead.
- **Licence.** The general website terms of both provinces allow non-commercial copying, and require written permission for commercial use. Whether those terms cover the alert feeds is **TBD**.

### British Columbia: evacuation orders and alerts
BC has no CAP feed of its own that we could find, but it does publish its current evacuation orders and alerts as open data.

| Field | Details |
|---|---|
| **Data** | https://services6.arcgis.com/ubm4tcTYICKBpist/arcgis/rest/services/Evacuation_Orders_and_Alerts/FeatureServer/0 (ArcGIS REST; JSON, GeoJSON or PBF) |
| **Current records as GeoJSON** | https://services6.arcgis.com/ubm4tcTYICKBpist/arcgis/rest/services/Evacuation_Orders_and_Alerts/FeatureServer/0/query?where=1%3D1&outFields=*&f=geojson |
| **Dataset page** | https://catalogue.data.gov.bc.ca/dataset/evacuation-orders-and-alerts (also WMS and KML) |
| **Contents** | Polygons with event name, event type, order or alert status, issuing agency, homes and population affected, and dates |
| **Licence** | Open Government Licence - British Columbia |
| **Past records** | [Historical Orders and Alerts](https://catalogue.data.gov.bc.ca/dataset/historical-orders-and-alerts), from summer 2017 |

- On 22 December 2026 it held 12 records: 5 flood, 4 landslide and 3 fire.
- Rescinded orders are moved to the historical dataset. Long-running ones stay: some current records were last modified in 2022 and 2023, so check `DATE_MODIFIED`.
- There is no expiry time, severity or instruction text.
- BC also publishes a [yearly archive](https://catalogue.data.gov.bc.ca/dataset/bc-emergency-alert-archive) of the BC Emergency Alerts it has sent since 2021. It is not live.

### Provinces and territories without a public feed
Checked in December 2026. "None found" means no feed was documented or linked, not that none exists.

| Province or territory | Alert page | What was found |
|---|---|---|
| **Manitoba** | [MB Ready](https://mbready.manitoba.ca/) | None found. The site runs on an internal API with no public documentation. It includes Alert Ready alerts. |
| **Newfoundland and Labrador** | [NL Alert](https://www.gov.nl.ca/beprepared/alerts-and-monitoring/) | None found. The site's RSS feed holds only a 2019 placeholder post. |
| **Northwest Territories** | [NWT Alert](https://www.nwtalert.ca/#/) | None found. Runs on Alertable, a commercial platform, and shows Alert Ready and ECCC alerts alongside the territory's own. |
| **Nova Scotia** | [NS Alert](https://emergencyinfo.novascotia.ca/) | No alert feed found. Alerts are an embedded Alertable page. The site's RSS feed carries news and safety tips, not alerts. |
| **Prince Edward Island** | [Alerts and Advisories](https://www.princeedwardisland.ca/en/alerts) | None found, but the site refuses automated requests, so this is not fully checked. The page also covers road work and service notices. |
| **Quebec** | [Québec En Alerte](https://alerte.gouv.qc.ca/en) | None found. Its WMO Register entry points to the national feed. The open [civil security events dataset](https://www.donneesquebec.ca/recherche/dataset/evenements-de-securite-civile) covers only events that have ended. |
| **Yukon** | [Emergency updates](https://yukon.ca/en/emergencies-and-safety/emergency-updates/get-emergency-updates) | None found, but the site refuses automated requests, so this is not fully checked. Its [RSS page](https://yukon.ca/en/rss) offers news releases only. |

- **New Brunswick, Nunavut and Ontario:** not yet checked in detail.
- **EmergencyInfoBC** has an RSS feed, but its newest post was from March 2024 when checked. Use the dataset above instead.

---

## Notes
- **Aggregator overlap.** ECCC's messages keep the same identifiers here as on the MSC Datamart, so duplicates are easy to remove if you use both.
- **The two addresses differ in depth.** On 22 December 2026 the new address listed 409 messages covering 48 hours, while the older one listed 100 messages covering about 9 hours. Nothing in the older feed was missing from the new one in that check. Independent developers reported alerts missing from the new address earlier in 2026, so test it before relying on it.
- **Digital signatures.** Every alert has a NAAD System signature, and trusted feeds such as ECCC's also keep the issuer's own.
- **Data feed vs viewer.** https://www.alertready.ca/ is the public information site, not the data feed.
- **Checked against live data:** 22 December 2026 (Atom indexes and a sample CAP message). The TCP stream was not tested.

---

## Recent version history
- **October 7, 2026** — Broadcast Immediate event list updated to version 3.0. It adds aircraft crash, dangerous person, flood, and hazardous road conditions, and removes magnetic storm.
- **2026** — New feed address on `alertready.ca` introduced, along with a more secure TCP port. The older addresses run in parallel for now.

---

## Official documentation
- NAAD System site: https://alerts.pelmorex.com/
- User guide for distributors (NAADS 2.0): https://alerts.pelmorex.com/wp-content/uploads/2026/01/NAADS-2.0-LMD-User-Guide.pdf
- Feed address change (Governance Council summary, October 2026): https://alerts.pelmorex.com/wp-content/uploads/2026/11/NAAD-System-Governance-Council_October-22-2026-Meeting_Public-Summary_EN.pdf
- Terms of use: https://alerts.pelmorex.com/terms-and-conditions-of-use/
- Common Look and Feel Guidance: https://www.publicsafety.gc.ca/cnt/mrgnc-mngmnt/mrgnc-prprdnss/npas/clf-lng-20-en.aspx
- Canadian Profile of CAP: https://www.publicsafety.gc.ca/cnt/rsrcs/pblctns/capcp-ntro-rl-st/index-en.aspx
- Alberta Emergency Alert: https://www.alberta.ca/alberta-emergency-alert
- SaskAlert: https://emergencyalert.saskatchewan.ca/
