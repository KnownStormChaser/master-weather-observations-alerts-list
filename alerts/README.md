# Alerts

This section catalogues **official alert feeds for weather and other natural hazards with freely downloadable, machine-readable data** — the warnings, watches, advisories, and event notifications issued by weather services, geological surveys, and other responsible authorities. All-hazards public alerting systems are included too.

> **Safety note:** this is a list of data sources, not a warning service. Feeds can be delayed, change, or fail. For decisions about safety, follow your national weather service and local authorities.

This section is new. Entries are added once each feed has been checked against its live data.

---

## What this section includes

- **Issuers' own feeds** — alerts published directly by the responsible national or regional authority
- **Official aggregators** — feeds that collect alerts from several authorities on their behalf. The operator can be a private company if a government or regulator has given it that role, as in Canada.
- **Weather and weather-related hazards** — such as wind, rain, snow, ice, thunderstorms, heat, cold, flooding, coastal and marine hazards, fire weather, and avalanches
- **Other natural hazards** — such as earthquakes, tsunamis, volcanoes, landslides, and wildfires. Rapid official reports of an event, such as earthquake feeds, count even though they are not warnings.
- **All-hazards public alerting systems** — national or regional systems that carry every kind of public alert, such as Alert Ready in Canada
- **Structured formats** — CAP XML, GeoJSON, JSON, or another documented schema

## What this section does NOT include

- Alerts written or reissued by private companies acting on their own
- Warning maps, web pages, images, or apps with no downloadable feed
- Feeds that carry only a headline or free text, with no separate fields for the event, area, and times
- Feeds that need payment, a contract, or approval beyond simple registration
- Feeds that cover **only** non-natural hazards, such as law enforcement, civil danger, missing persons, or hazardous materials. These alerts can still appear inside an all-hazards system.
- **Forecast products used to prepare warnings**, and hurricane or typhoon forecast tracks and cones — see the [tropical cyclone section](https://github.com/KnownStormChaser/master-weather-model-list/blob/main/models/tropical_cyclone_models/README.md) of the Master Weather Model List

---

## Access tiers

- **Open (no account)** — direct download, with no account or registration. A required `User-Agent` header does not change the tier.
- **Open with registration** — free account or API key required, no approval gate.
- **Open with restrictions** — free, but with conditions on use, geographic limits, or similar. The entry explains them.

---

## Quick reference — all alert feeds

| Feed | Issuer | Coverage | Format | Access | Licence |
|---|---|---|---|---|---|
| [Environment Canada](./canada/eccc-alerts.md) | ECCC | Canada (weather) | CAP 1.2 XML / GeoJSON | Open (no account) | ECCC Data Services End-use Licence |
| [Alert Ready (NAAD System)](./canada/alert-ready.md) | Federal, provincial, territorial, and local authorities; run by Pelmorex | Canada (all hazards) | CAP 1.2 XML + Atom index | Open (no account) | None stated |
| [National Weather Service](./usa/nws-alerts.md) | NOAA / NWS | USA (weather, plus some other hazards) | GeoJSON / CAP 1.2 XML / Atom | Open (no account) | Public domain |
| [NOAA Tsunami Warning Centers](./usa/noaa-tsunami.md) | NOAA / NWS | USA, Canada, Pacific, and Caribbean (tsunamis) | CAP 1.2 XML + Atom index | Open (no account) | Public domain |
| [USGS Earthquake Feeds](./usa/usgs-earthquakes.md) | USGS | Global (earthquakes) | GeoJSON / Atom / CSV / KML / QuakeML | Open (no account) | Public domain |
| [USGS Volcano Notices](./usa/usgs-volcanoes.md) | USGS | USA (volcanoes) | JSON / CAP 1.2 XML + RSS index | Open (no account) | Public domain |
| [Avalanche.org](./usa/avalanche-org.md) | Regional avalanche centers | USA (avalanches) | GeoJSON | Open (no account) | None stated |

---

## About CAP

Many official feeds use the **Common Alerting Protocol (CAP)**, an open XML standard for emergency alerts. The current version is [CAP 1.2](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html), published by OASIS in 2010.

Points that matter when using any CAP feed:

- **Check `status`.** Only `Actual` messages are real alerts. Feeds can also carry `Test` and `Exercise` messages.
- **Check `msgType`.** An `Update` or `Cancel` message replaces or ends the earlier messages named in its `references` field.
- **Check `expires`.** An alert can remain in a feed after it has expired.
- **Expect several `info` blocks.** One message can repeat the alert in more than one language, or carry different details for different areas.
- **Area can be a shape or a code.** When only codes are given, a separate boundary file is needed to draw the alert on a map.
- **Severity is not the same everywhere.** Countries set their own thresholds, so equal severity values are not directly comparable.

Many countries also use a **profile**: extra rules and code lists on top of CAP.

---

## Folder structure

Entries are organized by the issuing country or organization:

```
alerts/
  <country>/        — a country's official feeds
    canada/         — ECCC (weather), Alert Ready (all hazards)
    usa/            — NWS (weather), NOAA (tsunamis), USGS (earthquakes, volcanoes),
                      Avalanche.org (avalanches)
  eu/               — official multi-country European feeds
```

Each entry covers one authority's alert service. Where one country has separate authorities for different hazards (for example, weather and earthquakes), each one with its own feed gets its own entry.

---

## What's intentionally missing (for now)

These were checked but do not have entries:

- **FEMA IPAWS (USA)** — the US national all-hazards alerting system. Its live All-Hazards Information Feed is free but **approval-gated**: users must register and be granted access. FEMA also publishes an open [archive of IPAWS alerts](https://www.fema.gov/openfema-data-page/ipaws-archived-alerts-v1) from June 2012 onward, but with a 24-hour delay, so it is useful for research and not for current alerts.
- **ShakeAlert (USA)** — the USGS earthquake early warning system for the West Coast. Its data stream needs a signed licence agreement with USGS.
- **NOAA space weather alerts (USA)** — the Space Weather Prediction Center publishes its geomagnetic storm and solar alerts as [open JSON](https://services.swpc.noaa.gov/products/alerts.json). Only the product code and issue time are separate fields; the level and valid times are inside free text.

---

## Finding official sources

The World Meteorological Organization keeps the [Register of Alerting Authorities](https://alertingauthority.wmo.int/), which lists official issuers by country and the CAP feeds they have registered. A listing there does not mean that the feed is openly licensed, so each entry's licence is checked separately.

---

## Related sections

- [`../radar/README.md`](../radar/README.md) — weather-radar networks and composites
- [`../satellites/README.md`](../satellites/README.md) — operational weather satellites
- [Master Weather Model List](https://github.com/KnownStormChaser/master-weather-model-list) — forecast models

---

## Contributing

1. Confirm that the alerts come from the responsible official authority, or from an aggregator working on its behalf
2. Verify that the feed is free and downloadable, and check its licence separately
3. Download live messages and check the format, area information, and handling of updates and cancellations
4. Use the alerts template ([`templates/alerts.template.md`](../templates/alerts.template.md)) as a starting point
5. Place new entries in the appropriate `alerts/<country-or-organization>/` directory
6. Update this README's quick-reference table and the entry count in the main [README](../README.md)
