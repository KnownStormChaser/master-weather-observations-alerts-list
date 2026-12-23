# master-weather-observations-alerts-list

This repository is a **simple, human-readable catalog of publicly available weather radar, weather satellite, and natural hazard alert data**.

It lists official sources whose data can be **freely downloaded** by anyone, in a form that software can read. It is the companion to the [Master Weather Model List](https://github.com/KnownStormChaser/master-weather-model-list), which covers forecast models.

The goal is to make it easy to discover:
- which radar networks, weather satellites, and official alert feeds share their data openly
- who runs them
- what areas they cover
- where their data can be downloaded, and under what licence

No meteorology background is required to use this repository.

---

## Sections

| Section | What it covers | Status |
|---|---|---|
| [**Radar**](./radar/README.md) | Weather-radar networks and composites with downloadable gridded or single-site data | 17 entries |
| [**Satellites**](./satellites/README.md) | Operational weather satellites with downloadable Level 1 or Level 2 data | 6 entries |
| [**Alerts**](./alerts/README.md) | Official alerts for weather and other natural hazards (earthquakes, tsunamis, volcanoes, avalanches, space weather, and more), and all-hazards public alerting systems | 72 entries |

Each section has its own README with an index of its entries and its detailed scope rules.

---

## What this repository includes
- **Operational weather radar networks and composites** with openly distributed gridded or structured data (e.g., reflectivity mosaics, precipitation estimates, single-site volumes)
- **Operational weather satellites** with openly distributed raw data (Level 1 calibrated radiances, Level 2 retrievals)
- **Official alert feeds for weather and other natural hazards**, and all-hazards public alerting systems, in structured, machine-readable formats (e.g., CAP XML, GeoJSON)
- **Free and publicly downloadable data**, including:
  - Data with no account required (e.g., AWS Open Data buckets, open HTTP servers)
  - Data requiring free registration or a free API key (e.g., EUMETSAT Data Store, KNMI Data Platform)
  - Data distributed under free open licences (e.g., Creative Commons Attribution 4.0)

## What this repository does NOT include
- **Forecast models**, including radar-derived nowcasts, and reanalyses — these are in the [Master Weather Model List](https://github.com/KnownStormChaser/master-weather-model-list)
- Data behind paywalls, commercial licensing, or usage-fee structures
- Data that requires approval gates or vetted-user programs beyond simple registration
- Sources that only provide maps, images, or viewers without downloadable data (e.g., web radar loops, warning maps)
- Commercial weather satellites, and Earth observation missions outside the operational weather scope
- Alerts written or reissued by private companies (a company that runs the official national system on behalf of public authorities is not excluded)
- Alert feeds that cover only law enforcement, civil danger, hazardous materials, or similar non-natural hazards
- **Other observation types**, such as surface stations, lightning networks, and buoys, which are not covered at present

A note on free registration: some operators (notably EUMETSAT and KNMI) require a free account to download data. These are not paywalls — there is no fee, no approval gate, and no commercial-use restriction. Entries clearly note when registration is required so users know what to expect.

---

## Repository structure

```
radar/        — by country or organization
satellites/   — by orbit type, then country or organization
alerts/       — by country or organization
templates/    — starting points for new entries
```

- **Radar** — each entry covers a network or composite product (e.g., MRMS, OPERA) rather than individual radars.
- **Satellites** — each entry covers a constellation or series (e.g., GOES-R Series rather than separate GOES-16 and GOES-19 entries).
- **Alerts** — each entry covers one issuing authority's alert service, or one official multi-country feed.

---

## Which list should I look in?

| You are looking for | Go to |
|---|---|
| What radars or satellites are measuring now | This repository |
| Official weather and natural hazard alerts | This repository |
| Radar-based nowcasts (the next 0–6 hours) | [Nowcasting models](https://github.com/KnownStormChaser/master-weather-model-list/tree/main/models/nowcasting_models) |
| Weather, wave, ocean, or air quality forecasts | [Master Weather Model List](https://github.com/KnownStormChaser/master-weather-model-list) |
| Hurricane and typhoon forecast tracks and cones | [Tropical cyclone section](https://github.com/KnownStormChaser/master-weather-model-list/blob/main/models/tropical_cyclone_models/README.md) of the model list |
| Gridded records of past weather | [Reanalyses](https://github.com/KnownStormChaser/master-weather-model-list/tree/main/reanalyses) in the model list |

---

## Why this exists

Information about weather radar, satellite, and alert data is often:
- scattered across many websites
- written for experts only
- difficult to compare or discover

This repository aims to provide a **clear, neutral, and beginner-friendly index** of what is publicly available.

---

## Supporting this project

This repository is maintained as independent research. Everything stays free and openly accessible — no paywalls, accounts, ads, or affiliate links.

If you've found the catalog useful in your work or research, you can optionally support ongoing maintenance through any of the following:

- [GitHub Sponsors](https://github.com/sponsors/KnownStormChaser)
- [Ko-fi](https://ko-fi.com/knownstormchaser)
- [Buy Me a Coffee](https://buymeacoffee.com/sebastianpd)
- [Liberapay](https://liberapay.com/KnownStormChaser)

Even small contributions are meaningful and appreciated — but the catalog will always be free for everyone.

---

## Disclaimer

This repository is for **information and discovery only**. It does not issue or relay weather alerts.

**Do not rely on this repository, or on software built from the feeds listed here, as your only source of warnings.** For decisions about safety, follow your national weather service and local authorities.

Always consult the official provider's documentation for:
- data usage terms
- licensing
- operational or safety-critical use

---

## A note on accuracy

I try to document each entry as accurately as possible based on official technical documentation, agency publications, and checks of the live data. However, **information in this repository may be incomplete, out of date, or inaccurate.** This is particularly true for:

- Systems with limited English-language documentation
- Recent upgrades that may not yet be reflected in published documentation
- Data distribution details (access URLs, file formats, update schedules) that change without announcement
- Satellite role assignments, which rotate as new spacecraft enter service and older ones retire

If you spot an error or have an update, please see the [Contributions](#contributions) section — corrections are genuinely welcome.

---

## Contributions

Corrections, additions, and improvements are welcome.

If you add a radar, satellite, or alert entry, please ensure:
- the data is genuinely free and downloadable (free registration is acceptable; paywalls and approval gates are not)
- links point to official sources
- descriptions remain simple, factual, and non-promotional
- the entry uses one of the templates in [`templates/`](./templates/README.md) as a starting point
- the section's README is updated with the new entry
