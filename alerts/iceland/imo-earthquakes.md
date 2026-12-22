# Icelandic Met Office Earthquakes

## What this is
The Icelandic Meteorological Office (IMO) publishes its earthquake catalogue through an open API, as GeoJSON or CSV. It covers Iceland and the surrounding sea in near real time, including very small earthquakes near volcanoes.

These are **reports of earthquakes that have already happened, not warnings**.

---

## Who issues it
- **Issuing authority:** Icelandic Meteorological Office (Veðurstofa Íslands)
- **Country / region:** Iceland and nearby seas
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Earthquakes. Explosions and other events can appear, labelled by type.
- **Alert types:** Event reports, which are revised after review
- **Level or colour system:** None. Only the magnitude is given, with no estimate of impact.
- **Typical lead time:** None. Reports come after the event.
- **Not included:** Early warnings, and volcano alert levels; see [volcanoes](./imo-volcanoes.md)

---

## Alert content and format
- **Format(s):** GeoJSON and CSV
- **CAP version and profile:** Not CAP
- **Languages:** English field names, with Icelandic region names
- **How areas are given:** A point. Depth is a separate field.
- **Key fields:** `event_id`, `time` (UTC), `magnitude`, `depth`, `region`, `type`, `evaluation_mode`, and `updated_time`. CSV adds `magnitude_type` and `status`.
- **Updates and cancellations:** Events change from `automatic` to `manual` once reviewed, and `updated_time` shows the last change. Reviewed events can be marked `not existing` or `not locatable`.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Last 7 days (GeoJSON):** https://api.vedur.is/quakes/events
  - **Last 7 days (CSV):** https://api.vedur.is/quakes/events?format=csv
  - Example, magnitude 3 and up since a given date: https://api.vedur.is/quakes/events?start_time=2026-12-15T00:00:00&size_min=3
- **Filters:** `start_time`, `end_time`, `size_min`, `size_max`, `depth_min`, `depth_max`, `polygon`, `type`, and `evaluation_mode`
- **Push delivery:** None
- **Polling and rate limits:** None found
- **Archive depth:** Back to January 1991 with `system=sil`, the older system, which IMO plans to phase out. The default system had events for January 2020, but none for January 2015.
- **Licence:** CC BY 4.0
- **Redistribution conditions:** IMO asks users to name the Icelandic Meteorological Office and the date the data was downloaded, and to describe any changes

---

## Notes
- **Automatic results can be wrong.** Use `evaluation_mode=manual` for reviewed events only.
- **Most events are tiny, and magnitudes can be below zero.** Filter with `size_min` for alerting.
- **Order.** Results were listed oldest first when checked.
- **Checked against live data:** 22 December 2026 (417 events in 7 days, the newest about 30 minutes old; 391 reviewed and 26 automatic).

---

## Official documentation
- API documentation (choose "Quakes"): https://api.vedur.is/
- Public earthquake viewer: https://skjalftalisa.vedur.is/
- Terms of use: https://en.vedur.is/about-imo/the-web/conditions
