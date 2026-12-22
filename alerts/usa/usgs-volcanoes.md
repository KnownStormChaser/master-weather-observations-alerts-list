# USGS Volcano Notices (HANS)

## What this is
The US Geological Survey (USGS) monitors volcanoes in the United States and its territories through its volcano observatories. Its Hazard Notification System (HANS) publishes the current alert level of each volcano, along with the written notices, through an open JSON API and a CAP feed. This is **the issuer's own feed**.

---

## Who issues it
- **Issuing authority:** US Geological Survey, Volcano Hazards Program (Alaska, California, Cascades, Hawaiian, and Yellowstone observatories)
- **Country / region:** United States, including the Northern Mariana Islands
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Volcanic unrest, eruptions, and ash
- **Alert types:** Notices when a level changes, notices for aviation (VONA), and daily, weekly, or other status updates
- **Level or colour system:** Two scales, one for the ground and one for aviation. They usually match but can differ.

| Ground alert level | Usual aviation colour | Meaning |
|---|---|---|
| Normal | Green | Typical background activity |
| Advisory | Yellow | Unrest above the normal level |
| Watch | Orange | Heightened unrest, or an eruption with limited hazards |
| Warning | Red | Hazardous eruption imminent, under way, or suspected |

- **Typical lead time:** Varies from none to weeks
- **Not included:** Ash cloud advisories for aviation, which come from the Volcanic Ash Advisory Centers

---

## Alert content and format
- **Format(s):** JSON API; CAP XML with an RSS index
- **CAP version and profile:** CAP 1.2 with the IPAWS profile (`IPAWSv1.0`)
- **Languages:** English
- **How areas are given:** A point for the volcano, as a circle with a 1 km radius in CAP. **It does not show the area at risk.**
- **Key fields:** `alert_level`, `color_code`, `volcano_name`, `vnum` (the volcano's Smithsonian number), `synopsis`, and `notice_url`
- **Updates and cancellations:** In CAP, `Cancel` means that the volcano has dropped below Watch / Orange. **It does not mean that activity has ended:** when checked, Kīlauea was listed as `Cancel` while still at Advisory / Yellow.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Volcanoes above normal (JSON):** https://volcanoes.usgs.gov/hans-public/api/volcano/getElevatedVolcanoes
  - **All monitored volcanoes (JSON):** https://volcanoes.usgs.gov/hans-public/api/volcano/getMonitoredVolcanoes
  - **Recent notices (JSON):** https://volcanoes.usgs.gov/hans-public/api/notice/getRecentNotices
  - **CAP index (RSS):** https://volcanoes.usgs.gov/hans-public/rss/cap/
  - **One volcano (CAP):** `https://volcanoes.usgs.gov/hans-public/rss/cap/volcano/{vnum}`
- **Active alerts:** Use `getElevatedVolcanoes`. The CAP feed has only volcanoes now, or just before, at Watch / Orange or higher, so it leaves out most Advisory-level volcanoes.
- **Push delivery:** None for data. Email is available through the Volcano Notification Service.
- **Polling and rate limits:** None published
- **Archive depth:** About a month of recent notices; older ones through the search page
- **Licence:** Public domain (US government work). USGS asks for credit, e.g., "Credit: U.S. Geological Survey".
- **Redistribution conditions:** None beyond the requested credit

---

## Notes
- **May change without notice.** USGS welcomes outside use of the API, but says that its documentation is limited and that links can change without warning.
- **Aggregator overlap.** The [NWS alerts feed](./nws-alerts.md) has separate ashfall advisories and warnings, which cover the areas where ash is expected.
- **Occasional errors.** One CAP request failed with a gateway error during the check and worked on a later try.
- **Checked against live data:** 22 December 2026. Three volcanoes were above normal: Great Sitkin (Watch), Kīlauea, and Ahyi Seamount (both Advisory). The CAP feed had only the first two.

---

## Official documentation
- API documentation: https://volcanoes.usgs.gov/hans-public/api/volcano/
- Data and feed links: https://volcanoes.usgs.gov/hans-public/resources
- Alert levels: https://www.usgs.gov/programs/VHP/volcanic-alert-levels-characterize-conditions-us-volcanoes
- Copyright and credit: https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits
