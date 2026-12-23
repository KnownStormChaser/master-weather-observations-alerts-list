# MeteoAlarm (Europe)

## What this is
MeteoAlarm brings together the official weather warnings of Europe's national weather services in one common format. It is run for EUMETNET, the network of European weather services, by GeoSphere Austria.

This is an **official aggregator**: each warning is written by the national service of the country concerned. It is the simplest single source for most of Europe, because every country uses the same colours, hazard types, and CAP profile.

---

## Who issues it
- **Issuing authorities:** The national weather services of the participating countries
- **Country / region:** 39 countries, mostly in Europe
- **Feed operator:** GeoSphere Austria, on behalf of EUMETNET
- **Feed type:** Official aggregator
- **Contributing authorities:** Countries with a feed in December 2026:

> Andorra, Austria, Belgium, Bosnia and Herzegovina, Bulgaria, Croatia, Cyprus, Czechia, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Iceland, Ireland, Israel, Italy, Latvia, Lithuania, Luxembourg, Malta, Moldova, Montenegro, Netherlands, North Macedonia, Norway, Poland, Portugal, Romania, Serbia, Slovakia, Slovenia, Spain, Sweden, Switzerland, Ukraine, United Kingdom

---

## Hazards and alert levels
- **Hazards covered:** Wind, snow and ice, thunderstorms, fog, high and low temperatures, coastal events, forest fire, avalanches, rain, river flooding, rain flooding, marine hazards, and drought. Not every country reports every hazard.
- **Alert types:** Warnings only, graded by colour
- **Level or colour system:** Four awareness levels, given in the `awareness_level` parameter:

| Value | Meaning |
|---|---|
| `1; green; Minor` | No significant risk |
| `2; yellow; Moderate` | Potentially dangerous. Be attentive. |
| `3; orange; Severe` | Dangerous. Damage and casualties are likely. |
| `4; red; Extreme` | Very dangerous. Major damage and a threat to life are likely. |

- **Typical lead time:** Set by each country
- **Not included:** Non-weather alerts, such as earthquakes, and warnings that a national service does not share with MeteoAlarm

---

## Alert content and format
- **Format(s):** Atom index with links to CAP XML; GeoJSON through the MeteoGate API, with links to CAP in XML and JSON
- **CAP version and profile:** CAP 1.2 with the MeteoAlarm CAP Profile (version 2.0, September 2025)
- **Languages:** The national language or languages, plus English in most countries, as separate `info` blocks
- **How areas are given:** **It varies by country.** Some give polygons; others give only codes, mostly MeteoAlarm's own `EMMA_ID`, or `NUTS2` / `NUTS3` regions. When checked, Germany, Italy, Poland, and Spain used codes, while Norway, Switzerland, Ukraine, and the United Kingdom used polygons.
- **Key fields:** `awareness_level` and `awareness_type` (parameters in the CAP file), plus the usual CAP fields. The Atom index repeats the event, severity, times, area name, and code.
- **Updates and cancellations:** `Update` messages name the earlier message in `references`. **`Cancel` messages do not appear in the Atom feeds.** The cancelled warning is removed instead, so a warning that disappears may have been cancelled.
- **Test messages:** Kept on a separate test system, so none should appear in the live feeds

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account) for the Atom feeds, the MeteoGate API, and the WIS2 stream. The direct MeteoAlarm APIs need an approved token.

| Route | Best for | Account | Address |
|---|---|---|---|
| **Atom feeds** | Current warnings for one country | None | `https://feeds.meteoalarm.org/feeds/meteoalarm-legacy-atom-{country}` |
| **MeteoGate API** | Searching by country and time, or all of Europe | None; free API key for higher limits | `https://api.meteogate.eu/warnings/collections/warnings/locations/{CODE}` |
| **WIS2 stream (MQTT)** | Real-time push | None | WIS2 Global Brokers (see below) |
| **MeteoAlarm direct APIs** | Organizations that redistribute warnings to large audiences | Token, on approval | https://api.meteoalarm.org/ |

**Atom feeds**
- Country names are in lowercase English, e.g., `united-kingdom`, `czechia`, `bosnia-herzegovina`, and `republic-of-north-macedonia`. The full list is at https://feeds.meteoalarm.org/.
- Example: https://feeds.meteoalarm.org/feeds/meteoalarm-legacy-atom-ireland
- Push notification through WebSub is available for each feed.

**MeteoGate API**
- `{CODE}` is the two-letter country code (`UK` for the United Kingdom), or `ALL`.
- A `datetime` range is required, must be **less than 24 hours**, and selects by the time the warning was sent.
- Example: `https://api.meteogate.eu/warnings/collections/warnings/locations/IE?datetime=2026-12-21T12:00:00Z/2026-12-22T06:00:00Z`
- To find warnings in force, add an `active` time range, e.g., `&active=2026-12-22T05:00:00Z/2026-12-22T06:00:00Z`. Warnings sent before the `datetime` range are still missed, so repeat the request for earlier days. `&language=en` limits the results to English.
- Results come in pages of 100. The shape in each result is only a bounding box; follow the `geometry` link for the exact area. An empty answer (code 204) means that nothing was found.

**WIS2 stream**
- Topic: `origin/a/wis2/eu-eumetnet-warnings/data/core/weather/advisories-warnings`
- Public login: user `everyone`, password `everyone`

**Other details**
- **Polling and rate limits:** The MeteoGate API reported a limit of 50 requests per hour without a key. No limit is published for the Atom feeds.
- **Archive depth:** The Atom feeds hold current and recently expired warnings only. The API documentation gives a start date of 2019, but the public MeteoGate route returned nothing for the dates tested before June 2025. It did return warnings for June 2025.
- **Licence:** Terms equivalent to **CC BY 4.0, with extra conditions** (below)

---

## Redistribution conditions
MeteoAlarm's terms (last updated 15 March 2024) add these rules for anyone who shows the warnings to others:

1. **Source:** show "EUMETNET – MeteoAlarm" for warnings from more than one country, or the name of the national weather service for a single country
2. **Issue time:** always show when the warning was issued
3. **Link:** include a link to www.meteoalarm.org in internet applications
4. **Delay:** in operational use, stay less than 5 minutes behind MeteoAlarm on average, and never more than 10 minutes
5. **Changes:** if you modify a warning, also provide the unmodified version
6. **Disclaimer:** publish MeteoAlarm's fixed notice about possible time delays. Copy the exact wording from section 5 of the [terms](https://meteoalarm.org/en/live/page/terms-and-conditions).

---

## Zone boundaries
Warnings that use codes need a separate boundary file. MeteoAlarm publishes the `EMMA_ID` boundaries as GeoJSON, plus a table that matches them to NUTS and other codes, at https://gitlab.com/meteoalarm-pm-group/documents. The latest version when checked was dated 13 November 2026.

The files can be downloaded without an account, but **no licence is stated with them**. The CC BY 4.0 terms cover the warnings themselves, and the terms treat other downloadable data separately. Ask MeteoAlarm before republishing the boundaries.

---

## Notes
- **Check `expires` yourself.** The feeds are described as holding only active warnings, but many expired ones were present when checked. All 22 entries in the Belgian feed had expired the day before, for example.
- **One warning, many entries.** The Atom index lists each area and code separately, so a single German warning can fill many entries. Use the CAP identifier to group them.
- **Read the level from the CAP file.** `awareness_level` is not in the Atom index. The colour is usually in the entry title.
- **Spelling varies.** Values such as `10; Rain` and `10; rain` both occur. Match on the number.
- **Colours are not directly comparable.** Each country sets its own thresholds.
- **An empty Atom feed does not always mean no warnings.** Several countries had none when checked. However, the Austrian Atom feed was empty on 22 December 2026 while MeteoAlarm's [JSON feed for Austria](https://feeds.meteoalarm.org/api/v1/warnings/feeds-austria) held upcoming snow and rain warnings.
- **Retired feed.** The Europe-wide RSS feed is now only a notice. It points to an Atom version for all of Europe, but that address returned "not found". Use the MeteoGate API with `ALL` instead.
- **Data feed vs viewer.** The map at https://meteoalarm.org/ is a viewer, not the data feed.
- **National feeds.** Some national services publish more detail, or more hazards, in their own feeds. Those get their own entries as they are added, such as [GeoSphere Austria](../austria/geosphere-warnings.md), [RMI](../belgium/rmi-warnings.md), [DMI](../denmark/dmi-warnings.md) (adds Greenland), [FMI](../finland/fmi-warnings.md), [Météo-France](../france/meteofrance-vigilance.md), [DWD](../germany/dwd-warnings.md), [the Icelandic Met Office](../iceland/imo-alerts.md), [Met Éireann](../ireland/met-eireann-warnings.md), [Italy's Civil Protection Department](../italy/dpc-alerts.md), [Switzerland's environment office](../switzerland/foen-warnings.md) (floods, forest fires, and drought), [the Met Office](../uk/metoffice-warnings.md), [MeteoLux](../luxembourg/meteolux-warnings.md), [KNMI](../netherlands/knmi-warnings.md), [MET Norway](../norway/met-alerts.md), [NVE](../norway/nve-warnings.md), [Poland's IMGW-PIB](../poland/imgw-warnings.md) (floods and drought), [IPMA](../portugal/ipma-warnings.md), and [AEMET](../spain/aemet-warnings.md).
- **Checked against live data:** 22 December 2026 (all 39 Atom feeds and the MeteoGate API). The MQTT streams were not tested.

---

## Recent version history
- **September 2025** — MeteoAlarm CAP Profile version 2.0 published. It encourages countries to use polygons instead of codes, and adds an optional parameter for expected impacts.

---

## Official documentation
- Redistribution Hub: https://meteoalarm.org/en/live/page/redistribution-hub
- Terms and conditions: https://meteoalarm.org/en/live/page/terms-and-conditions
- Atom feed list: https://feeds.meteoalarm.org/
- API portal: https://api.meteoalarm.org/
- MQTT and WIS2 details: https://api.meteoalarm.org/mqtt
- MeteoGate API keys: https://devportal.meteogate.eu/
- MeteoGate documentation: https://eumetnet.github.io/meteogate-documentation/2-discovering-and-accessing-data/
- CAP profile: https://gitlab.com/meteoalarm-pm-group/documents/-/raw/master/MeteoAlarm_CAP_Profile_v2.0.pdf
- Service status: https://status.meteoalarm.org/
