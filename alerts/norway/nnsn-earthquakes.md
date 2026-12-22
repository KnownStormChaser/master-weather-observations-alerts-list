# Norwegian National Seismic Network (NNSN) Earthquakes

## What this is
The Norwegian National Seismic Network (NNSN), run by the University of Bergen, publishes its earthquake catalogue through a standard earthquake search service. It covers Norway, Svalbard, Jan Mayen, and the surrounding seas, with some larger earthquakes from the rest of the world.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** University of Bergen (Norwegian National Seismic Network), with contributions from NORSAR
- **Country / region:** Norway and nearby Arctic and North Atlantic areas
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes. The catalogue also lists explosions, landslides, ice quakes, and other events, labelled by type.
- **Alert types:** Event reports
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings and tsunami alerts

---

## Alert content and format
- **Format(s):** Pipe-separated text, QuakeML, and Nordic format
- **CAP version and profile:** Not CAP. The search service follows the international FDSN standard.
- **Languages:** English
- **How areas are given:** A point, with depth
- **Key fields:** Text output gives event ID, time (UTC), latitude, longitude, depth, magnitude type, magnitude, location name (often empty), and event type
- **Updates and cancellations:** Not documented
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Search service:** `https://nnsn.geo.uib.no/nnsn_eqcat/fdsnws/event/1/query`
  - Example, events since a given date: https://nnsn.geo.uib.no/nnsn_eqcat/fdsnws/event/1/query?starttime=2026-12-15T00:00:00&endtime=2027-01-01T00:00:00&format=text&orderby=time
- **Push delivery:** None
- **Polling and rate limits:** None found. The text format is the fastest and QuakeML the slowest.
- **Archive depth:** Mostly 1970 to today, with some historical events back to 1060
- **Licence:** **Not stated.** The network's reports say that its data is available to the public, but no licence was found for the catalogue.
- **Redistribution conditions:** None stated

---

## Scope note
This service reports events rather than issuing warnings, like the [USGS](../usa/usgs-earthquakes.md) and [Earthquakes Canada](../canada/nrcan-earthquakes.md) feeds. **Contact the network (seismo@geo.uib.no) before any commercial use**, because no licence is stated.

---

## Notes
- **Delay.** How quickly events appear is not documented. The newest event was about 14 hours old when checked, so do not rely on this source for immediate alerts.
- **Filter by type and magnitude.** From 1 to 22 December 2026 the catalogue held 147 earthquakes and 4 explosions, many of them very small.
- **Foreign events.** Entries with an author such as `PDE` come from other agencies. Limit the search area if you need only Norway.
- **GeoJSON is not offered.** A request for `format=json` returned no data.
- **Checked against live data:** 22 December 2026.

---

## Official documentation
- Catalogue and search page: https://nnsn.geo.uib.no/nnsn_eqcat/
- Network website: https://nnsn.geo.uib.no/nnsn/#/
- FDSN web service standard: https://www.fdsn.org/webservices/
