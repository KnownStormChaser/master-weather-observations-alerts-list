# Institute of Seismology Earthquakes (Finland)

## What this is
The Institute of Seismology at the University of Helsinki monitors earthquakes in Finland and nearby areas. It publishes a reviewed list of recent earthquakes, and an automatic list of all seismic events in the last 72 hours. Both are simple web pages with the data in text columns that software can read.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Institute of Seismology, University of Helsinki
- **Country / region:** Finland and nearby areas, including northern Sweden, northern Norway, and north-western Russia
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes. The automatic list also has explosions, rock bursts, and unidentified events.
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings

---

## Alert content and format
- **Format(s):** Text columns inside an HTML page. The search tool can export CSV.
- **CAP version and profile:** Not CAP
- **Languages:** English for the reviewed list; Finnish and English for the automatic list
- **How areas are given:** A point (latitude and longitude)
- **Key fields:**
  - **Reviewed list:** date, time (UTC), latitude, longitude, depth, magnitude, and place name
  - **Automatic list:** date, time (UTC), latitude, longitude, magnitude, and event type. It has no depth or place name.
- **Updates and cancellations:** The lists are replaced with new versions. Changed or removed events are not marked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes, but see the licence
- **Is the data downloadable?** Yes
- **Access tier:** Open with restrictions (no account, but the institute asks to be consulted before research or commercial use)
- **Primary access:**
  - **Reviewed earthquakes:** https://www.seismo.helsinki.fi/bulletin/list/catalog/earthquakes.html
  - **Automatic list, last 72 hours, all events:** https://www.seismo.helsinki.fi/bulletin/list/alert/current_map.html
- **Other data:**
  - **Reviewed daily lists, all events:** https://www.seismo.helsinki.fi/bulletin/list/norBull.html
  - **Search tool with CSV export:** https://www.seismo.helsinki.fi/EQ-search/query.php
- **Push delivery:** None
- **Update frequency:** Within 5 working days of an earthquake for the reviewed list. The automatic list is near real-time.
- **Polling and rate limits:** None found
- **Archive depth:** The reviewed list went back to January 2024 when checked. Older events move to the [final monthly bulletins](https://www.seismo.helsinki.fi/bulletin/list/pdfbul.html). The [catalogue of Northern Europe](https://www.seismo.helsinki.fi/bulletin/list/catalog/Scandia_updated.html) covers 1467 to 2021.
- **Licence:** **Not stated.** The [search tool's manual](https://www.seismo.helsinki.fi/EQ-search/help/query_help.html) asks users to consult the institute before using the data for research or commercial purposes.
- **Redistribution conditions:** None stated beyond that request

---

## Scope note
There is no feed in a standard format such as QuakeML or GeoJSON. The entry is included because both lists use a steady layout that a program can read. A change to the web pages could break your software.

---

## Notes
- **Most events in the automatic list are not earthquakes.** The institute says that most unidentified events are explosions, for example at mines. When checked, 53 of the 163 events were marked `EX` (explosion or rock burst), and the other 110 were unidentified (`-`). None was marked as an earthquake.
- **The automatic list is not checked by people.** The institute warns that places, magnitudes, and event types can be very wrong, or that an event may not be real.
- **Earthquakes here are small.** The largest of the 957 in the reviewed list was magnitude 4.4, in the Norwegian Sea in August 2026. Some values are below zero, which is normal for very small earthquakes.
- **Reviewed does not mean final.** The institute calls the reviewed list preliminary. Values can still change in the final monthly bulletin.
- **The reviewed list mixes spaces and tabs** between columns. An `F` after the depth means that the depth was fixed, not measured.
- **Place names are typed by hand,** so spelling varies. Use the coordinates to filter by area.
- **Larger earthquakes** are also in the [GEOFON](../germany/geofon-earthquakes.md) and [USGS](../usa/usgs-earthquakes.md) feeds, which use standard formats.
- **Data feed vs viewer.** https://www.helsinki.fi/en/institute-seismology/earthquakes/earthquakes-finland-and-adjacent-areas is the public page.
- **Checked against live data:** 23 December 2026 (reviewed list: 957 earthquakes, the newest from 21 December; automatic list: 163 events, the newest about 1.5 hours old).

---

## Official documentation
- Seismic bulletins: https://www.helsinki.fi/en/institute-seismology/earthquakes/seismic-bulletins
- Search tool manual: https://www.seismo.helsinki.fi/EQ-search/help/query_help.html
- Contact: https://www.helsinki.fi/en/institute-seismology/contact-information
