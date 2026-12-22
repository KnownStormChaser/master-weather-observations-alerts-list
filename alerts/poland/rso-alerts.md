# Regional Warning System – RSO (Poland)

## What this is
RSO (Regionalny System Ostrzegania) is Poland's public warning system for all hazards. Province crisis centres and other authorities use it to send messages to television, a phone app, and a website. The same messages are available as XML and JSON.

---

## Who issues it
- **Issuing authority:** Province crisis management centres and national bodies. The system is run by the Ministry of the Interior and Administration with the public broadcaster TVP.
- **Country / region:** Poland, by province
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Six categories: general, weather, hydrological, water levels, road information, and air attack
- **Alert types:** Warnings and public information messages
- **Level or colour system:** None shared by all messages. Weather messages often give the IMGW-PIB level in the title or text.
- **Typical lead time:** Varies by message
- **Not included:** No separate categories for avalanches, earthquakes, or forest fires

---

## Alert content and format
- **Format(s):** XML and JSON
- **CAP version and profile:** The open feed is not CAP. A CAP version exists, but it needs an access token from the system's administrator.
- **Languages:** Polish
- **How areas are given:** Province. Smaller areas are named only in the text. Water level stations have coordinates.
- **Key fields:** `id`, `title`, `shortcut` (short text), `content` (full text), `valid_from`, `valid_to`, `created_at`, `updated_at`, `rso_alarm`, and `provinces`. River stations add `river_name`, `location_name`, `water_level_value`, and the station's warning and alarm levels.
- **Updates and cancellations:** `updated_at` shows changes. How cancelled messages are shown was not seen.
- **Test messages:** TBD

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account). The CAP version needs a token.
- **Primary access:**
  - **All messages, XML:** https://komunikaty.tvp.pl/komunikatyxml/wszystkie/wszystkie/0?_format=xml
  - **Hydrological messages, XML:** https://komunikaty.tvp.pl/komunikatyxml/wszystkie/hydrologiczne/0?_format=xml
  - **Address pattern:** `https://komunikaty.tvp.pl/komunikatyxml/{province}/{category}/{page}?_format=xml`
  - Use `wszystkie` for all provinces or categories, page `0` for every result at once, and `_format=json` for JSON
  - **Lists of values:** [provinces](https://komunikaty.tvp.pl/wojewodztwa?_format=xml) and [categories](https://komunikaty.tvp.pl/kategorie?_format=xml)
- **Push delivery:** None found
- **Update frequency:** As messages are issued
- **Polling and rate limits:** None found
- **Archive depth:** TBD. The website's search accepts dates.
- **Licence:** Not stated on the RSO website. It says only that the XML data is publicly available.
- **Redistribution conditions:** Not stated

---

## Notes
- **Many messages are not urgent.** The feed mixes storm warnings with roadworks, water quality, fraud warnings, and air quality notices. Some stay valid until the end of the year. Filter by category and by `created_at`.
- **Water levels are not in the "all" list.** Request the `stany-wod` category for these. It had 307 stations when checked.
- **For weather and flood warnings, use the source.** [IMGW-PIB](./imgw-warnings.md) has levels, probabilities, and county codes in separate fields.
- **Phone alerts.** The Government Centre for Security (RCB) also sends text message alerts. No separate data feed for them was found.
- **Data feed vs viewer.** https://komunikaty.tvp.pl/ is the public site.
- **Checked against live data:** 22 December 2026 (72 messages, the newest from the same evening). The air attack category was empty.

---

## Official documentation
- Integration guide (Polish): https://komunikaty.tvp.pl/Info/Integration
- About RSO (Polish): https://www.gov.pl/web/mswia/regionalny-system-ostrzegania
