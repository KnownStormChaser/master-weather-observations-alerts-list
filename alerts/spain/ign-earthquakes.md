# IGN Earthquakes (Spain)

## What this is
Spain's National Geographic Institute (IGN) runs the national seismic network. It publishes recent earthquakes in and around Spain, including the Canary Islands, as an RSS feed and through a map service that can return GeoJSON.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Instituto Geográfico Nacional (IGN)
- **Country / region:** Spain and nearby areas, including Portugal and northern Morocco
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes of magnitude 1.5 or higher, and smaller ones that people felt
- **Alert types:** Event reports
- **Level or colour system:** None. The feeds give the magnitude.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, tsunami alerts, and volcano alert levels

---

## Alert content and format
- **Format(s):** RSS with coordinates (GeoRSS), GeoJSON, and GML
- **CAP version and profile:** Not CAP
- **Languages:** Spanish
- **How areas are given:** A point, with depth in the map service
- **Key fields:** `fecha` (date and time), `magnitud`, `profundidad` (depth), `localización` (place), and `info` (link to details). In the RSS feed, the magnitude and place are in the description text.
- **Updates and cancellations:** Values can change as events are reviewed. How removed events are shown was not checked.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **RSS, last 10 days:** https://www.ign.es/ign/RssTools/sismologia.xml
  - **GeoJSON, last 10 days:** https://www.ign.es/wms-inspire/geofisica?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&LAYERS=Ultimos10dias&STYLES=&CRS=EPSG:4326&BBOX=26,-20,46,6&WIDTH=1000&HEIGHT=800&FORMAT=application/json;type=geojson
  - **Longer periods:** use the layer `Ultimos30dias` or `Ultimos365dias` in the same address
- **Push delivery:** None
- **Update frequency:** TBD
- **Polling and rate limits:** None found
- **Archive depth:** The [online catalogue](https://www.ign.es/web/ign/portal/sis-catalogo-terremotos) holds older events
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit IGN, for example "CC BY 4.0 ign.es"

---

## Notes
- **The GeoJSON comes from a map service.** Set the area with `BBOX`. Positions are rounded to four decimal places.
- **The RSS feed is shorter.** It held only 20 events when checked, while the GeoJSON held more for the same period.
- **Dates are in day/month/year order.** IGN's website lists event times in UTC.
- **No event search service.** IGN has the standard FDSN services for waveforms and stations, but not for events.
- **Canary Islands volcanoes.** IGN also monitors these, and its earthquake data is useful during unrest. The volcano alert level is set by the Canary Islands government, and no data feed was found for it.
- **Data feed vs viewer.** https://www.ign.es/web/ultimos-terremotos is the public list.
- **Checked against live data:** 22 December 2026 (newest event from the same evening).

---

## Official documentation
- Map service description (XML): https://www.ign.es/wms-inspire/geofisica?SERVICE=WMS&REQUEST=GetCapabilities&VERSION=1.3.0
- Licence (Spanish, PDF): https://www.ign.es/resources/licencia/Condiciones_licenciaUso_IGN.pdf
