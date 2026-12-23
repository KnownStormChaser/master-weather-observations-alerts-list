# Syke Flood Warnings (Finland)

## What this is
The Finnish Environment Institute (Syke) issues Finland's flood warnings for rivers, streams, and urban areas, through the national Flood Centre. The Flood Centre is a joint service of Syke and the Finnish Meteorological Institute (FMI). The warnings are published as CAP messages in one Atom feed, which also holds past warnings back to 2019.

This is the **issuer's own feed**. For weather and sea level warnings, see [FMI](./fmi-warnings.md).

---

## Who issues it
- **Issuing authority:** Finnish Environment Institute (Suomen ympäristökeskus, Syke), Flood Centre (Tulvakeskus)
- **Country / region:** Finland
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Flooding of rivers and streams, and urban flooding from rain or melting snow
- **Alert types:** Warnings, with a colour level
- **Level or colour system** (`awareness_level` parameter):
  - `1; green; Minor`: warning removed, or minor flooding
  - `2; yellow; Moderate`
  - `3; orange; Severe`
  - `4; red; Extreme`: listed in the feed's notes, but never used so far
- **Typical lead time:** From the same day up to about five days ahead
- **Not included:** High sea levels and heavy rain, which are in the FMI feed

---

## Alert content and format
- **Format(s):** Atom, with the full CAP messages inside
- **CAP version and profile:** CAP 1.2, with MeteoAlarm-style `awareness_level` and `awareness_type` parameters
- **Languages:** Finnish, Swedish, and English, as separate `info` blocks in the same message. The codes used are `fi-FI`, `sv-SV`, and `en-US`.
- **How areas are given:** Polygons with a region name, and no area codes
- **Key fields:** `sent`, `msgType`, `references`, `severity`, `onset`, `expires`, `description`, `awareness_level`, and `areaDesc`
- **Updates and cancellations:** A removed warning gets an `Update` message with the green level and the text "The flood warning has been removed." `Cancel` was used only twice, in 2019.
- **Test messages:** None seen

> **The old warning stays in the feed after it is removed,** with its original level and `expires` time. If you check only `expires`, you can show a warning that has already ended. Use `references` to drop any warning that a newer message replaces, and ignore the green level.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** https://wwwi2.ymparisto.fi/i2/CAP/SYKE_CAP_current.atom
- **Active alerts:** No separate address. Filter the feed as described above.
- **Push delivery:** None found
- **Update frequency:** As warnings are sent
- **Polling and rate limits:** None found. The feed is about 5 MB, or 0.2 MB compressed, so ask for a compressed copy and send `If-Modified-Since`.
- **Archive depth:** From March 2019, in the same feed
- **Licence:** Not stated in the feed. Syke's [general terms](https://www.syke.fi/en/environmental-data/use-license-and-responsibilities) put its open data under CC BY 4.0.
- **Redistribution conditions:** Name Syke and the dataset as the source

---

## Notes
- **This address is not documented by Syke.** It was found in the open source code of [FMI's warning map](https://github.com/fmidev/smartmet-alert-client). The WMO Register lists Syke as an official alerting authority, but gives no feed for it. The address could change without notice.
- **"Current" in the file name is misleading.** The feed held 596 messages when checked, and none was active.
- **Weeks without a new message are normal.** There were 18 messages in all of 2025, and 185 in 2024.
- **Orange is rare.** 30 of the 596 messages were orange, and the rest were yellow or green.
- **Aggregator overlap.** Whether these warnings also reach [MeteoAlarm](../eu/meteoalarm.md) is **TBD**. None was active when checked.
- **Data feed vs viewer.** https://www.vesi.fi/en/tulvakeskus/ is the Flood Centre's public page. The warnings are also shown on [FMI's warning map](https://en.ilmatieteenlaitos.fi/warnings), but they are not in FMI's CAP feed.
- **Checked against live data:** 23 December 2026 (596 messages, the newest from 17 December, and none active).

---

## Official documentation
- No official documentation of the feed was found
- About the Flood Centre: https://www.vesi.fi/en/water-topics/the-flood-centre/
- Licence: https://www.syke.fi/en/environmental-data/use-license-and-responsibilities
