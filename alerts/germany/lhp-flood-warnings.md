# LHP Flood Warnings (Germany)

## What this is
The Länderübergreifendes Hochwasserportal (LHP) is the joint flood portal of Germany's 16 federal states. Its public API gives their current flood warnings, and the flood status of about 1,200 river gauges, as GeoJSON, JSON, or XML.

This is an **official aggregator**: each state writes and is responsible for its own warnings.

---

## Who issues it
- **Issuing authorities:** The flood warning centres of the 16 federal states
- **Country / region:** Germany
- **Feed operator:** The states of Bavaria (LfU) and Baden-Württemberg (LUBW), on behalf of all states
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** River floods
- **Alert types:** Warnings for regions and river sections, and all-clear messages
- **Level or colour system:** `lhpClass`, one scale for all states:

| `lhpClass` | Meaning | Colour |
|---|---|---|
| 1 | All-clear | Green |
| 2 | Early warning | Red and grey stripes |
| 4 | Flood warning | Orange |
| 5 | Severe flood warning | Red |
| 6 | Extreme flood warning | Violet |

- **Typical lead time:** Not stated
- **Not included:** Weather warnings, coastal storm surges, and measured water levels or flows

---

## Alert content and format
- **Format(s):** GeoJSON (default), JSON, or XML, chosen with the `Accept` header
- **CAP version and profile:** Not CAP files, but `cap=true` adds a block with CAP fields to each warning
- **Languages:** German. `Accept-Language: en` translates the level names, but the warning text stays in German.
- **How areas are given:** Polygons for regions and lines for river sections
- **Key fields:** `areaDesc`, `areaType` (`Region` or `River`), `alertHeadline`, `lhpClass`, and `lhpClassName`. The `cap` block adds `identifier`, `msgType`, `references`, `severity`, `onset`, `expires`, `description`, and `instruction`.
- **Updates and cancellations:** The feed lists only current warnings. An all-clear appears as class 1.
- **Test messages:** Fixed test data has its own address (below)

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Active warnings:** https://api.hochwasserzentralen.de/public/v1/data/alerts
  - **With CAP fields:** https://api.hochwasserzentralen.de/public/v1/data/alerts?cap=true
  - **Selected states:** https://api.hochwasserzentralen.de/public/v1/data/alerts?states=BY,SN
  - **Status of river gauges:** https://api.hochwasserzentralen.de/public/v1/data/stations
  - **Test data (40 sample warnings):** https://api.hochwasserzentralen.de/public/v1/test/data/alerts?cap=true
- **Push delivery:** None
- **Update frequency:** Every minute
- **Polling and rate limits:** No limit found. LHP asks users to send the `ETag` back in `If-None-Match`, and sites that republish the data should refresh it at least every 10 minutes.
- **Archive depth:** Current warnings only
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Clearly show the source, with a link (e.g., "Datenquelle: www.hochwasserzentralen.de"), and the time from the `updated` field. Use LHP's colours where possible.

---

## Notes
- **An empty list is normal.** No warnings were active when checked, so the fields described here come from the official test data.
- **`cap=true` must be exact.** Other values, such as `cap=1`, were ignored.
- **Times in the `cap` block have no time zone.** They appear to be German local time. In the samples, `expires` can also be empty.
- **Still marked beta.** The API reports its version as "1.0 beta".
- **Raw data.** LHP describes the data as unchecked, with no guarantee.
- **The RSS feed is not enough.** The WMO Register lists https://www.hochwasserzentralen.de/rss, but that feed is a general status summary for each state. Use the API instead.
- **Checked:** 22 December 2026.

---

## Official documentation
- For developers, with terms of use: https://www.hochwasserzentralen.de/developers/
- API documentation: https://www.hochwasserzentralen.de/developers/api-docs
- Public portal: https://www.hochwasserzentralen.de/
