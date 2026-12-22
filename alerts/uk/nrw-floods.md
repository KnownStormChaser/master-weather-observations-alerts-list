# Natural Resources Wales Flood Warnings

## What this is
Natural Resources Wales (NRW) issues flood alerts and warnings for Wales. They are available through its open data API, which is free but needs an account and a key.

This is the **issuer's own feed**.

---

## Who issues it
- **Issuing authority:** Natural Resources Wales (Cyfoeth Naturiol Cymru)
- **Country / region:** Wales
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Flooding from rivers and the sea
- **Alert types and levels:**
  - **Severe flood warning:** severe flooding
  - **Flood warning:** flooding is expected, act now
  - **Flood alert:** flooding is possible
  - **Warning no longer in force:** ended in the last 24 hours
- **Typical lead time:** Not stated
- **Not included:** [England](./ea-floods.md), Scotland, and Northern Ireland

---

## Alert content and format
- **Format(s):** JSON (**TBD:** whether other formats are offered)
- **CAP version and profile:** Not CAP
- **Languages:** English and Welsh
- **How areas are given:** Flood area codes; see [Zone boundaries](#zone-boundaries)
- **Key fields:** **TBD** (needs an account)
- **Updates and cancellations:** Ended warnings stay listed for 24 hours
- **Test messages:** **TBD**

---

## Data availability
- **Is the data free?** Yes (registration required)
- **Is the data downloadable?** Yes
- **Access tier:** Open with registration
- **Primary access:**
  - **Sign up:** https://api-portal.naturalresources.wales/ (choose "Live Flood Warnings & Alerts")
  - **API address (version 3):** `https://api.naturalresources.wales/floodwarnings/v3/all`
  - Send the key in an `Ocp-Apim-Subscription-Key` header
- **Push delivery:** None found
- **Update frequency:** Within minutes of a warning being issued, according to the API portal. Another NRW page says every 15 minutes.
- **Polling and rate limits:** **TBD**
- **Archive depth:** Current warnings, plus 24 hours of ended ones
- **Licence:** Open Government Licence. Commercial use is allowed. Attribution: "Contains Natural Resources Wales information © Natural Resources Wales and Database Right. All rights Reserved."
- **Redistribution conditions:** None stated beyond credit

---

## Zone boundaries
The flood warning areas are published as open data on DataMapWales: https://datamap.gov.wales/layers/inspire-nrw:NRW_FLOOD_WARNING

---

## Scope note
**The API was not tested for this entry**, because it needs an account. A request without a key confirmed that the address exists and asks for one. The other details come from NRW's public pages.

---

## Notes
- **Not for safety-critical use.** NRW says that the API has no guaranteed level of service.
- **Other APIs.** The same portal offers a 5-day flood risk forecast, and river, rainfall, and sea level data.
- **Checked:** 22 December 2026.

---

## Official documentation
- API portal: https://api-portal.naturalresources.wales/
- Dataset record: https://metadata.naturalresources.wales/geonetwork/srv/api/records/NRW_DS116251?language=eng
