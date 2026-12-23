# GEUS Earthquakes (Denmark and Greenland)

## What this is
The Geological Survey of Denmark and Greenland (GEUS) records earthquakes in both countries. Its whole earthquake database is open as one GeoJSON file, which is updated automatically.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Geological Survey of Denmark and Greenland (De Nationale Geologiske Undersøgelser for Danmark og Grønland)
- **Country / region:** Denmark, Greenland, and nearby areas, plus some larger earthquakes elsewhere
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes
- **Alert types:** Event reports, marked "Confirmed earthquake" or "Presumed earthquake"
- **Level or colour system:** None. Only the magnitude is given.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, and tsunami or landslide alerts

---

## Alert content and format
- **Format(s):** GeoJSON; also WFS (GeoJSON, CSV, KML, GML, and shapefile), WMS, and web tables
- **CAP version and profile:** Not CAP
- **Languages:** English field names and event types
- **How areas are given:** A point, with depth
- **Key fields:** `id`, `timeofevent` (UTC), `mag`, `magType`, `depth` (km), `nstat` (number of stations), and `event_type`
- **Updates and cancellations:** The file is replaced with a new version. Times, positions, and magnitudes can change, and events found not to be earthquakes are removed. Changes are not marked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** https://seismologi.geus.dk/geojson/GeoJSON-eqs.json
- **WFS, Greenland:** https://data.geus.dk/geusmap/ows/32624.jsp?mapname=earthquakes_greenland&service=WFS&version=1.0.0&request=GetFeature&typename=earthquakes_greenland&outputformat=geojson
- **WFS, Denmark:** https://data.geus.dk/geusmap/ows/25832.jsp?mapname=earthquakes_denmark&service=WFS&version=1.0.0&request=GetFeature&typename=earthquakes_denmark&outputformat=geojson
- **Reviewed earthquakes only (tables, in Danish):**
  - Greenland: https://seismologi.geus.dk/quakes/gl.eqlist.html
  - Denmark: https://seismologi.geus.dk/quakes/eqlist.html
- **Push delivery:** None
- **Update frequency:** Daily
- **Polling and rate limits:** None found for the GeoJSON file. It is about 12 MB and is not compressed, so send `If-Modified-Since` to skip the download when nothing has changed. For WFS, GEUS asks users to add `&whoami=` with their email address, and may refuse requests without it.
- **Archive depth:** From 1930
- **Licence:** CC BY 4.0, as listed in GEUS's data catalogue
- **Redistribution conditions:** Credit GEUS, link to the licence, and note any changes

---

## Notes
- **Use the GeoJSON file for Greenland.** It has latitude and longitude for every event. The WFS layer for Greenland uses map coordinates in metres (EPSG:32624). A version in latitude and longitude also exists (`4326.jsp`), but it stopped at about 63° N when checked, so it leaves out most of Greenland.
- **Most events are only "presumed".** That was the case for 9,356 of the 9,409 events in and around Greenland. Use `event_type`, or the reviewed tables, if you need confirmed earthquakes.
- **Not every event may be an earthquake.** GEUS says that its Greenland data can include shaking from glaciers and landslides.
- **Filter by place.** The file also has earthquakes from as far away as the Mediterranean. GEUS does not review events in neighbouring countries.
- **Some IDs are repeated.** Combine `id` with `timeofevent` and the position if you need a unique key.
- **The file is not in date order.** Sort by `timeofevent`.
- **Delay.** The newest event was about 31 hours old when checked, so do not rely on this source for immediate alerts.
- **Data feed vs viewer.** The public maps are at https://data.geus.dk/geusmap/?mapname=earthquakes_greenland&lang=en and https://data.geus.dk/geusmap/?mapname=earthquakes_denmark&lang=en.
- **Checked against live data:** 23 December 2026 (18,495 events, the newest from 21 December in east Greenland).

---

## Official documentation
- Greenland: https://eng.geus.dk/nature-and-climate/earthquakes-and-seismology/registered-earthquakes-in-greenland
- Denmark: https://eng.geus.dk/nature-and-climate/earthquakes-and-seismology/registered-earthquakes-in-denmark
- WFS guide: https://data.geus.dk/geusmap/ows/help/?mapname=earthquakes_greenland&epsg=32624
