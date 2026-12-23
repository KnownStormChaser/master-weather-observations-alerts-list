# Royal Observatory Earthquakes (Belgium)

## What this is
The Royal Observatory of Belgium runs the national seismic network. It publishes the latest earthquakes in and around Belgium as an Atom feed, after a seismologist has reviewed them.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Royal Observatory of Belgium (ROB)
- **Country / region:** Belgium and nearby areas of Germany, the Netherlands, Luxembourg, and France
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Natural earthquakes, and those caused by human activity
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings

---

## Alert content and format
- **Format(s):** Atom with coordinates (GeoRSS)
- **CAP version and profile:** Not CAP
- **Languages:** English at the address below. The website is also in other languages.
- **How areas are given:** A point
- **Key fields:** `title` (magnitude and place), `published` (time of the earthquake, UTC), `updated`, `category` (type of event and country), `georss:point`, and `summary`
- **Updates and cancellations:** `updated` changes when an event is revised. How removed events are shown was not checked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes, for private, educational, or scientific use
- **Is the data downloadable?** Yes
- **Access tier:** Open with restrictions (no account, but no commercial use without permission)
- **Primary access:** https://seismologie.be/en/rss.xml
- **Push delivery:** None
- **Update frequency:** As events are reviewed
- **Polling and rate limits:** None found
- **Archive depth:** The latest 25 earthquakes. The [online database](https://seismologie.be/en/seismology/seismicity-in-belgium/online-database) has older events.
- **Licence:** Royal Observatory [data policy](https://seismologie.be/en/legal-notices/data-policy)
- **Redistribution conditions:** Commercial use needs written permission from the Observatory's director general

---

## Notes
- **The feed is Atom, not RSS,** even though the file is named `rss.xml`.
- **The magnitude is only in the text.** It has no field of its own, but the title uses a steady layout, such as "ML 1.4 · place".
- **Many events are in Germany.** Recent entries included small earthquakes linked to human activity near Insheim. Use `category` to filter by country or type.
- **Data feed vs viewer.** https://seismologie.be/en/seismology/earthquakes-in-belgium is the public page.
- **Checked against live data:** 23 December 2026 (25 events, the newest from 21 December).

---

## Official documentation
- Earthquake page with feed details: https://seismologie.be/en/seismology/earthquakes-in-belgium
- Data policy: https://seismologie.be/en/legal-notices/data-policy
