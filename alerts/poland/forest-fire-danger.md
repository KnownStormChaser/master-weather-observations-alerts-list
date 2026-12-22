# Forest Fire Danger (Poland)

## What this is
Poland's State Forests publish a daily fire danger level for forests during the fire season. The map service behind it can also be downloaded as GeoJSON.

---

## Who issues it
- **Issuing authority:** State Forests, through the Forest Data Bank (Bank Danych o Lasach). The method was developed by the Forest Research Institute (IBL).
- **Country / region:** Poland
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Forest fire danger
- **Alert types:** Danger level
- **Level or colour system:** 0 = none, 1 = low, 2 = medium, 3 = high. The code `-1` means an area with no forecast, and `-2` means no data.
- **Typical lead time:** Same day, plus a forecast for up to 24 hours ahead
- **Not included:** Fires that are burning, and local bans on entering forests

---

## Alert content and format
- **Format(s):** GeoJSON and JSON, plus a WMS map
- **CAP version and profile:** Not CAP
- **Languages:** Polish
- **How areas are given:** Forecast zones as shapes. The file has 60 zones, plus one shape for the area with no forecast.
- **Key fields:** `strefa` (zone), `kod` (level code), `opis` (level in words), and `czas` (date and time)
- **Updates and cancellations:** The layer held one time only, so new values appear to replace old ones
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Zones and levels, GeoJSON:** https://mapserver.bdl.lasy.gov.pl/ArcGIS/rest/services/WMS_zagrozenie_pozarowe_w_lasach/MapServer/0/query?where=1%3D1&outFields=*&maxAllowableOffset=0.001&outSR=4326&f=geojson
  - **Levels only, no shapes:** https://mapserver.bdl.lasy.gov.pl/ArcGIS/rest/services/WMS_zagrozenie_pozarowe_w_lasach/MapServer/0/query?where=1%3D1&outFields=*&returnGeometry=false&f=json
  - **WMS:** `https://mapserver.bdl.lasy.gov.pl/ArcGIS/services/WMS_zagrozenie_pozarowe_w_lasach/MapServer/WMSServer`
- **Push delivery:** None
- **Update frequency:** The level is set twice a day, at 9:00 and 13:00, during the fire season (1 March to 30 September)
- **Polling and rate limits:** None found
- **Archive depth:** None in this service
- **Licence:** CC BY 4.0, as listed on the national open data portal
- **Redistribution conditions:** Credit the Forest Data Bank, and give the date the data was made and downloaded. If you change the data, say so. The Forest Data Bank also asks to be told by email.

---

## Notes
- **Keep the simplified shapes.** Asking for all zones in full detail failed with a server error. The GeoJSON link above uses slightly simplified shapes and is about 0.8 MB.
- **Old values stay in the layer after the season.** Always check `czas`.
- **Only the WMS is officially listed.** The GeoJSON download uses the same map server's standard query function.
- **Data feed vs viewer.** https://www.bdl.lasy.gov.pl/portal/mapy is the public map.
- **Checked against live data:** 22 December 2026, outside the fire season. The newest data was from 22 October 2026, and almost every zone was marked "no data". The danger levels still need to be checked in spring.

---

## Official documentation
- Open data listing (Polish): https://dane.gov.pl/pl/dataset/629
- Terms of use (Polish): https://www.bdl.lasy.gov.pl/portal/regulamin
- Forecasting method (Polish, PDF): https://zagrozenie.ibles.pl/metoda_IBL_nowa.pdf
