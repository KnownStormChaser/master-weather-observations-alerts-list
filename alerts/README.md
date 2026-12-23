# Alerts

This section catalogues **official alert feeds for weather and other natural hazards with freely downloadable, machine-readable data** — the warnings, watches, advisories, and event notifications issued by weather services, geological surveys, and other responsible authorities. All-hazards public alerting systems are included too.

> **Safety note:** this is a list of data sources, not a warning service. Feeds can be delayed, change, or fail. For decisions about safety, follow your national weather service and local authorities.

This section is new. Entries are added once each feed has been checked against its live data.

---

## What this section includes

- **Issuers' own feeds** — alerts published directly by the responsible national or regional authority
- **Official aggregators** — feeds that collect alerts from several authorities on their behalf. The operator can be a private company if a government or regulator has given it that role, as in Canada.
- **Weather and weather-related hazards** — such as wind, rain, snow, ice, thunderstorms, heat, cold, flooding, coastal and marine hazards, fire weather, and avalanches
- **Other natural hazards** — such as earthquakes, tsunamis, volcanoes, landslides, wildfires, and space weather (solar and geomagnetic storms). Rapid official reports of an event, such as earthquake feeds, count even though they are not warnings.
- **Official evacuation orders and alerts** — where they are published as structured data and cover natural hazards
- **All-hazards public alerting systems** — national or regional systems that carry every kind of public alert, such as Alert Ready in Canada
- **Structured formats** — CAP XML, GeoJSON, JSON, or another documented schema

## What this section does NOT include

- Alerts written or reissued by private companies acting on their own
- Warning maps, web pages, images, or apps with no downloadable feed
- Feeds that carry only a headline or free text, with no separate fields for the event, area, and times. Official feeds that put these details in the text, but in a consistent layout that software can read, can still be included. Space weather alerts are the main example.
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
| [MeteoAlarm](./eu/meteoalarm.md) | National weather services; run by EUMETNET / GeoSphere Austria | Europe, 39 countries (weather) | CAP 1.2 XML + Atom index / GeoJSON | Open (no account) | Equivalent to CC BY 4.0, with extra redistribution conditions |
| [Euregio Avalanche Bulletin](./eu/euregio-avalanche.md) | Avalanche services of Tyrol, Carinthia, South Tyrol, and Trentino | Western and southern Austria, northern Italy (avalanches) | CAAML v6 (JSON / XML) | Open (no account) | CC BY 4.0 |
| [GeoSphere Austria Weather Warnings](./austria/geosphere-warnings.md) | GeoSphere Austria | Austria (weather) | GeoJSON | Open (no account) | CC BY 4.0 |
| [eHYD River Levels](./austria/ehyd-river-levels.md) | Federal states; run by the federal ministry (BMLUK) | Austria (flood stages) | GeoJSON / GML | Open (no account) | CC BY 4.0 |
| [Austrian Avalanche Bulletins](./austria/avalanche-bulletins.md) | Avalanche services of five states | Austria, except Tyrol and Carinthia (avalanches) | CAAML v6 (JSON / XML) | Open (no account) | Not stated |
| [RMI Weather Warnings](./belgium/rmi-warnings.md) | RMI | Belgium (weather) | CAP 1.2 XML | Open (no account) | CC BY 4.0 |
| [BE-Alert](./belgium/be-alert.md) | Local, provincial, and federal authorities; run by the National Crisis Center | Belgium (all hazards) | CAP 1.2 XML + RSS / Atom / JSON index | Open (no account; may be limited by country) | Not stated |
| [Royal Observatory Earthquakes](./belgium/rob-earthquakes.md) | Royal Observatory of Belgium | Belgium and nearby (earthquakes) | Atom with coordinates | Open with restrictions (no commercial use) | Royal Observatory data policy |
| [Environment Canada](./canada/eccc-alerts.md) | ECCC | Canada (weather) | CAP 1.2 XML / GeoJSON | Open (no account) | ECCC Data Services End-use Licence |
| [Alert Ready (NAAD System)](./canada/alert-ready.md) | Federal, provincial, territorial, and local authorities; run by Pelmorex | Canada (all hazards) | CAP 1.2 XML + Atom index | Open (no account) | None stated |
| [BC Evacuation Orders and Alerts](./canada/bc-evacuations.md) | Local governments and First Nations; run by the Government of British Columbia | British Columbia, Canada (evacuations) | GeoJSON / JSON / GML / KML | Open (no account) | Open Government Licence - British Columbia |
| [Earthquakes Canada](./canada/nrcan-earthquakes.md) | NRCan | Canada and nearby (earthquakes) | Atom / text / QuakeML | Open (no account) | Not stated |
| [Avalanche Canada](./canada/avalanche-canada.md) | Avalanche Canada, Parks Canada, Kananaskis, Avalanche Québec | Canada (avalanches) | JSON / GeoJSON | Open (no account) | No open licence; public safety, education, and research use |
| [Space Weather Canada](./canada/nrcan-space-weather.md) | NRCan | Canada (space weather) | Atom | Open (no account) | Not stated |
| [DMI Weather Warnings](./denmark/dmi-warnings.md) | DMI | Denmark and Greenland (weather; floods in Denmark) | JSON / CAP 1.2 XML + Atom index (Denmark only) | Open (no account) | Not stated for JSON; MeteoAlarm terms for CAP |
| [GEUS Earthquakes](./denmark/geus-earthquakes.md) | GEUS | Denmark, Greenland, and nearby (earthquakes) | GeoJSON / WFS | Open (no account) | CC BY 4.0 |
| [FMI Weather Warnings](./finland/fmi-warnings.md) | FMI | Finland and nearby seas (weather, marine) | CAP 1.2 XML + Atom / RSS index | Open (no account) | CC BY 4.0 |
| [Syke Flood Warnings](./finland/syke-floods.md) | Syke (Flood Centre) | Finland (floods) | CAP 1.2 XML in Atom | Open (no account) | Not stated in the feed; CC BY 4.0 for Syke open data in general |
| [Institute of Seismology Earthquakes](./finland/helsinki-earthquakes.md) | University of Helsinki | Finland and nearby (earthquakes) | Text columns in HTML / CSV export | Open with restrictions (consult before research or commercial use) | Not stated |
| [Météo-France Vigilance](./france/meteofrance-vigilance.md) | Météo-France | France, New Caledonia, and French Polynesia (weather, floods, avalanches) | JSON | Open (no account) for files; registration for the API | Licence Ouverte 2.0 |
| [Météo-France Avalanche Bulletins](./france/meteofrance-avalanche.md) | Météo-France | French Alps, Pyrenees, and Corsica (avalanches) | XML / PDF | Open with registration | Licence Ouverte 2.0 |
| [Météo des forêts](./france/meteofrance-forest-fire.md) | Météo-France | France (forest fire danger, summer) | CSV / JSON | Open with registration | Licence Ouverte 2.0 |
| [Vigicrues Flood Warnings](./france/vigicrues.md) | Vigicrues network | France (river floods) | GeoJSON / JSON / RSS | Open (no account) | Licence Ouverte 2.0 |
| [BCSF-Rénass Earthquakes](./france/bcsf-renass-earthquakes.md) | BCSF-Rénass | France and its overseas territories, plus larger events worldwide (earthquakes) | GeoJSON / text / QuakeML | Open (no account) | CC BY 4.0 |
| [DWD Weather Warnings](./germany/dwd-warnings.md) | DWD | Germany (weather) | CAP 1.2 XML (ZIP) + RSS / Atom index | Open (no account) | GeoNutzV (effectively CC BY 4.0) |
| [LHP Flood Warnings](./germany/lhp-flood-warnings.md) | German federal states | Germany (river floods) | GeoJSON / JSON / XML | Open (no account) | CC BY 4.0 |
| [Avalanche Warning Service Bavaria](./germany/bavaria-avalanche.md) | Lawinenwarndienst Bayern | Bavarian Alps, Germany (avalanches) | CAAML v6 (JSON / XML) | Open (no account) | CC BY 4.0 |
| [BGR Earthquakes](./germany/bgr-earthquakes.md) | BGR | Germany and nearby (earthquakes) | Text / QuakeML | Open (no account) | Not stated for this service |
| [GEOFON Earthquakes](./germany/geofon-earthquakes.md) | GFZ | Global (earthquakes) | GeoJSON / RSS / text / QuakeML | Open (no account) | CC BY 4.0 |
| [Icelandic Met Office Alerts](./iceland/imo-alerts.md) | IMO | Iceland (weather, landslides) | CAP 1.2 XML + RSS index / JSON | Open (no account) | CC BY 4.0 |
| [Icelandic Volcano Alert Levels](./iceland/imo-volcanoes.md) | IMO | Iceland (volcanoes) | JSON | Open (no account) | CC BY 4.0 |
| [Icelandic Met Office Earthquakes](./iceland/imo-earthquakes.md) | IMO | Iceland and nearby (earthquakes) | GeoJSON / CSV | Open (no account) | CC BY 4.0 |
| [Met Éireann Weather Warnings](./ireland/met-eireann-warnings.md) | Met Éireann | Ireland and its coastal waters (weather, marine) | CAP 1.2 XML + RSS index / JSON | Open (no account) | Met Éireann Custom Open Data Licence (CC BY 4.0 with extra conditions) |
| [Italian Civil Protection Alerts](./italy/dpc-alerts.md) | Regional alert centres; run by the Dipartimento della Protezione Civile | Italy (floods, landslides, thunderstorms) | GeoJSON / CAP 1.2 XML (ZIP) / shapefile | Open (no account) | CC BY 4.0 |
| [INGV Earthquakes](./italy/ingv-earthquakes.md) | INGV | Italy and nearby, plus larger events worldwide (earthquakes) | GeoJSON / text / QuakeML | Open (no account) | CC BY 4.0 |
| [AINEVA Avalanche Bulletins](./italy/aineva-avalanche.md) | Regional avalanche services; run by AINEVA | Six regions of Italy (avalanches) | CAAML v6 (JSON / XML) | Open (no account) | CC BY 4.0 |
| [LU-Alert](./luxembourg/lu-alert.md) | Luxembourg public authorities | Luxembourg (all hazards, including weather and floods) | CAP-LU (CAP 1.2) XML / JSON | Open (no account) | CC BY (CAP files) |
| [MeteoLux Weather Warnings](./luxembourg/meteolux-warnings.md) | MeteoLux | Luxembourg (weather) | JSON / CSV | Open (no account) | CC0 1.0 |
| [KNMI Weather Warnings](./netherlands/knmi-warnings.md) | KNMI | Netherlands (weather) | JSON / CAP 1.2 XML | Open with registration; a shared key works without an account | CC BY 4.0 |
| [KNMI Earthquakes](./netherlands/knmi-earthquakes.md) | KNMI | Netherlands and nearby, plus the north-eastern Caribbean (earthquakes) | QuakeML / text / CSV / JSON | Open (no account) | CC BY 4.0 |
| [NL-Alert](./netherlands/nl-alert.md) | Dutch authorities; website made for the Ministry of Justice and Security | Netherlands (all hazards) | JSON | Open (no account) | Not stated |
| [MET Norway Weather Alerts](./norway/met-alerts.md) | MET Norway | Norway and nearby seas (weather) | CAP 1.2 XML + RSS index / GeoJSON | Open (no account) | NLOD 2.0 and CC BY 4.0 |
| [NVE Warnings](./norway/nve-warnings.md) | NVE | Norway (floods, landslides, avalanches) | CAP 1.2 XML + RSS index / JSON / XML | Open (no account) | NLOD |
| [Norwegian National Seismic Network](./norway/nnsn-earthquakes.md) | University of Bergen | Norway and nearby (earthquakes) | Text / QuakeML | Open (no account) | Not stated |
| [IMGW-PIB Warnings](./poland/imgw-warnings.md) | IMGW-PIB | Poland (weather, floods, drought) | JSON / XML | Open (no account) | IMGW-PIB data regulations |
| [Regional Warning System (RSO)](./poland/rso-alerts.md) | Province crisis centres and national bodies; run by the interior ministry with TVP | Poland (all hazards) | XML / JSON | Open (no account) | Not stated |
| [Polish Avalanche Bulletins](./poland/avalanche-bulletins.md) | TOPR and GOPR | Mountains of southern Poland (avalanches) | JSON (based on CAAML v6) | Open (no account) | Not stated |
| [Forest Fire Danger](./poland/forest-fire-danger.md) | State Forests | Poland (forest fire danger, March to September) | GeoJSON / JSON | Open (no account) | CC BY 4.0 |
| [IPMA Weather Warnings](./portugal/ipma-warnings.md) | IPMA | Portugal, including Madeira and the Azores (weather) | JSON | Open with restrictions (non-profit use) | IPMA terms of use |
| [IPMA Earthquakes](./portugal/ipma-earthquakes.md) | IPMA | Portugal and nearby (earthquakes) | JSON | Open with restrictions (non-profit use) | IPMA terms of use |
| [IPMA Forest Fire Danger](./portugal/ipma-fire-danger.md) | IPMA | Mainland Portugal (forest fire danger) | JSON | Open with restrictions (non-profit use) | IPMA terms of use |
| [Azores Civil Protection Alerts](./portugal/azores-alerts.md) | SRPCBA, with IPMA and CIVISA | Azores, Portugal (weather, felt earthquakes) | JSON | Open (no account) | Not stated |
| [ANEPC Active Incidents](./portugal/anepc-incidents.md) | ANEPC | Mainland Portugal (wildfires, floods, landslides, and other incidents) | GeoJSON / JSON | Open (no account) | Not stated on the layer; CC BY on the open data portal |
| [AEMET Weather Warnings](./spain/aemet-warnings.md) | AEMET | Spain (weather) | CAP 1.2 XML + RSS / Atom index | Open (no account) | AEMET legal notice (reuse allowed with credit) |
| [MeteoGalicia Weather Warnings](./spain/meteogalicia-warnings.md) | MeteoGalicia | Galicia, Spain (weather) | RSS with structured fields | Open (no account) | CC BY-SA 4.0 |
| [IGN Earthquakes](./spain/ign-earthquakes.md) | IGN | Spain and nearby (earthquakes) | GeoRSS / GeoJSON / GML | Open (no account) | CC BY 4.0 |
| [Spanish Pyrenees Avalanche Bulletins](./spain/avalanche-bulletins.md) | Val d'Aran, Aragon, and ICGC | Pyrenees of Aragon and Catalonia, Spain (avalanches) | CAAML v6 (JSON / XML) / JSON | Open (no account) | Not stated for Val d'Aran and Aragon; CC BY 4.0 for ICGC in general |
| [Catalonia Civil Protection Plans](./spain/catalonia-emergency-plans.md) | Government of Catalonia | Catalonia, Spain (all hazards) | JSON / CSV | Open (no account) | Government of Catalonia open data terms |
| [FOEN Warnings](./switzerland/foen-warnings.md) | FOEN | Switzerland (floods, forest fires, drought) | GeoJSON | Open (no account) | opendata.swiss "Open use" |
| [SLF Avalanche Bulletin](./switzerland/slf-avalanche.md) | WSL Institute for Snow and Avalanche Research SLF | Switzerland (avalanches) | CAAML v6 (JSON) / GeoJSON | Open (no account) | CC BY 4.0 |
| [Swiss Seismological Service Earthquakes](./switzerland/sed-earthquakes.md) | SED at ETH Zurich | Switzerland and nearby (earthquakes) | Text / QuakeML | Open (no account) | Not stated |
| [Met Office Weather Warnings](./uk/metoffice-warnings.md) | Met Office | UK (weather) | Atom index + GeoJSON | Open with registration | Met Office Weather DataHub terms |
| [Environment Agency Flood Warnings](./uk/ea-floods.md) | Environment Agency | England (floods) | CAP 1.2 XML + Atom index / JSON / CSV | Open (no account) | OGL v3.0 (JSON) / CC BY 4.0 (CAP) |
| [Natural Resources Wales Flood Warnings](./uk/nrw-floods.md) | Natural Resources Wales | Wales (floods) | JSON | Open with registration | OGL |
| [UK Emergency Alerts](./uk/govuk-emergency-alerts.md) | UK government and other public bodies | UK (all hazards) | Atom | Open (no account) | OGL v3.0 |
| [BGS Earthquakes](./uk/bgs-earthquakes.md) | British Geological Survey | UK and nearby, plus large events worldwide (earthquakes) | RSS with coordinates / KML | Open (no account) | OGL |
| [National Weather Service](./usa/nws-alerts.md) | NOAA / NWS | USA (weather, plus some other hazards) | GeoJSON / CAP 1.2 XML / Atom | Open (no account) | Public domain |
| [NOAA Tsunami Warning Centers](./usa/noaa-tsunami.md) | NOAA / NWS | USA, Canada, Pacific, and Caribbean (tsunamis) | CAP 1.2 XML + Atom index | Open (no account) | Public domain |
| [USGS Earthquake Feeds](./usa/usgs-earthquakes.md) | USGS | Global (earthquakes) | GeoJSON / Atom / CSV / KML / QuakeML | Open (no account) | Public domain |
| [USGS Volcano Notices](./usa/usgs-volcanoes.md) | USGS | USA (volcanoes) | JSON / CAP 1.2 XML + RSS index | Open (no account) | Public domain |
| [Avalanche.org](./usa/avalanche-org.md) | Regional avalanche centers | USA (avalanches) | GeoJSON | Open (no account) | None stated |
| [NOAA Space Weather Alerts](./usa/noaa-space-weather.md) | NOAA / SWPC | Global (space weather) | JSON | Open (no account) | Public domain |

---

## About CAP

Many official feeds use the **Common Alerting Protocol (CAP)**, an open XML standard for emergency alerts. The current version is [CAP 1.2](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html), published by OASIS in 2010.

Points that matter when using any CAP feed:

- **Check `status`.** Only `Actual` messages are real alerts. Feeds can also carry `Test` and `Exercise` messages.
- **Check `msgType`.** An `Update` or `Cancel` message replaces or ends the earlier messages named in its `references` field. Some feeds never use `Cancel` and mark ended alerts in another way, so read the entry for each feed.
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
    austria/        — GeoSphere Austria (weather), eHYD (flood stages),
                      state avalanche services (avalanches)
    belgium/        — RMI (weather), BE-Alert (all hazards), Royal Observatory (earthquakes)
    canada/         — ECCC (weather), Alert Ready (all hazards), NRCan (earthquakes,
                      space weather), Avalanche Canada (avalanches), British Columbia (evacuations)
    denmark/        — DMI (weather) and GEUS (earthquakes), both including Greenland
    finland/        — FMI (weather and marine), Syke (floods),
                      University of Helsinki (earthquakes)
    france/         — Météo-France (weather, avalanches, forest fires), Vigicrues (floods),
                      BCSF-Rénass (earthquakes)
    germany/        — DWD (weather), LHP (river floods), Lawinenwarndienst Bayern (avalanches),
                      BGR and GFZ GEOFON (earthquakes)
    iceland/        — Icelandic Met Office (weather and landslides, volcanoes, earthquakes)
    ireland/        — Met Éireann (weather and marine)
    italy/          — Civil Protection Department (floods, landslides, thunderstorms),
                      INGV (earthquakes), AINEVA (avalanches)
    luxembourg/     — LU-Alert (all hazards), MeteoLux (weather)
    netherlands/    — KNMI (weather, earthquakes), NL-Alert (all hazards)
    norway/         — MET Norway (weather), NVE (floods, landslides, avalanches),
                      University of Bergen (earthquakes)
    poland/         — IMGW-PIB (weather, floods, drought), RSO (all hazards),
                      TOPR and GOPR (avalanches), State Forests (forest fires)
    portugal/       — IPMA (weather, earthquakes, forest fire danger),
                      ANEPC (active incidents), Azores civil protection (weather, earthquakes)
    spain/          — AEMET and MeteoGalicia (weather), IGN (earthquakes),
                      Pyrenees avalanche services (avalanches), Catalonia (all hazards)
    switzerland/    — FOEN (floods, forest fires, drought), SLF (avalanches), SED (earthquakes)
    uk/             — Met Office (weather), Environment Agency and Natural Resources Wales (floods),
                      GOV.UK (all hazards), BGS (earthquakes)
    usa/            — NWS (weather), NOAA (tsunamis, space weather), USGS (earthquakes, volcanoes),
                      Avalanche.org (avalanches)
  eu/               — official multi-country European feeds (MeteoAlarm, Euregio avalanche bulletin)
```

Each entry covers one authority's alert service. Where one country has separate authorities for different hazards (for example, weather and earthquakes), each one with its own feed gets its own entry.

---

## What's intentionally missing (for now)

These were checked but do not have entries:

- **FEMA IPAWS (USA)** — the US national all-hazards alerting system. Its live All-Hazards Information Feed is free but **approval-gated**: users must register and be granted access. FEMA also publishes an open [archive of IPAWS alerts](https://www.fema.gov/openfema-data-page/ipaws-archived-alerts-v1) from June 2012 onward, but with a 24-hour delay, so it is useful for research and not for current alerts.
- **ShakeAlert (USA)** — the USGS earthquake early warning system for the West Coast. Its data stream needs a signed licence agreement with USGS.
- **NINA / MoWaS (Germany)** — the national civil protection warning system. The website behind the NINA app, warnung.bund.de, has JSON files that many projects use, but the responsible agency (BBK) has said that they are not a public API. Redistributing MoWaS warnings needs an agreement with BBK. The weather and flood warnings that NINA shows are available from [DWD](./germany/dwd-warnings.md) and [LHP](./germany/lhp-flood-warnings.md).
- **SEPA flood warnings (Scotland)** — the Scottish Environment Protection Agency's Floodline site has an [RSS feed](https://floodline.sepa.org.uk/feed/), but it is not documented, no licence was found, and it was empty when checked. Other users report that it has no coordinates. Developers can use a separate API with a key from SEPA, but no public sign-up page was found.
- **Scottish Avalanche Information Service** — its [RSS feed](https://www.sais.gov.uk/rss) only links to each day's report, with no danger levels. No documented data feed was found.
- **Icelandic avalanche forecasts** — the Icelandic Met Office publishes these on its website, and the site loads them from its own data files, but they are not part of its documented API.
- **Volcano alert levels (Italy)** — the Civil Protection Department shows the levels for Etna, Stromboli, Vulcano, Vesuvius, and Campi Flegrei on a [web map](https://mappe.protezionecivile.gov.it/it/mappe-e-dashboard-rischi/mappa-livelli-di-allerta-vulcani-italia/), and INGV publishes its aviation notices (VONA) for Etna and Stromboli as web pages and PDFs. No data feed was found for either.
- **Tsunami alerts (Italy)** — INGV's tsunami alert centre (CAT-INGV) sends its alerts to the authorities and does not publish them live. No feed was found.
- **IT-alert (Italy)** — the national system that sends public alerts to phones. Official documents plan an open data archive of its messages, but no working public feed was found.
- **GeoSphere earthquakes (Austria)** — GeoSphere Austria shows recent earthquakes on [its website](https://geosphere.at/en/maps/current-earthquakes/earthquakes-maps-and-lists), but its open data site has no earthquake dataset.
- **Flood warnings (Austria)** — shown on the [eHYD map](https://ehyd.gv.at/), but not in its open data service. The site does not allow other downloads. [River levels with flood stages](./austria/ehyd-river-levels.md) are open.
- **AT-Alert (Austria)** — the national system that sends public alerts to phones. No public feed was found.
- **MeteoSwiss weather warnings (Switzerland)** — not part of MeteoSwiss's [open data](https://opendatadocs.meteoswiss.ch/), and not on its roadmap in December 2026. The warnings are available through [MeteoAlarm](./eu/meteoalarm.md).
- **Alertswiss (Switzerland)** — the national system for all public alerts. Its [website](https://www.alert.swiss/) loads alerts from a JSON file, but this is not documented as a public data feed. The government plans to open the alerts to others in a CAP format, [CAP Suisse](https://www.babs.admin.ch/de/polyalert-de), by 2027.
- **FR-Alert (France)** — the national system that sends public alerts to phones. Its [website](https://fr-alert.gouv.fr/les-alertes) lists past and current alerts and has an export button, but no documented data feed or licence was found.
- **Tsunami alerts (France)** — the national centre, CENALT, sends its alerts to the authorities and lists them on [its website](https://www.info-tsunami.fr/). No data feed was found.
- **Volcano alert levels (France)** — the volcano observatories of Réunion, Guadeloupe, and Martinique publish bulletins as web pages and PDFs. No data feed was found.
- **Earthquakes (Poland)** — the [Institute of Geophysics](https://www.igf.edu.pl/en/) and the [Upper Silesian network](https://grss.gig.eu/en/home-page-english/), which covers mining tremors, publish events on their websites. No documented data feed was found. [GEOFON](./germany/geofon-earthquakes.md) covers larger earthquakes there.
- **Flood warnings (Spain)** — each river basin authority runs its own system (SAIH), and no national feed was found. The Ebro authority's [SAIH Ebro](https://www.saihebro.com/) site has flood warning levels and an open data service, but it could not be reached when checked.
- **Volcano alert level (Canary Islands)** — the Canary Islands government sets a colour level and publishes it on [its website](https://www.gobiernodecanarias.org/infovolcanlapalma/semaforo/). No data feed was found.
- **Tsunami alerts (Spain)** — the National Geographic Institute sends its alerts to the civil protection authorities. No public feed was found.
- **ES-Alert (Spain)** — the national system that sends public alerts to phones. No public feed was found.
- **Forest fire danger (Spain)** — AEMET's open data service has daily danger maps, but they are listed as maps and not as data.
- **Flood warnings (Portugal)** — the Portuguese Environment Agency shows flood alerts for river stations on its [InfoÁgua](https://infoagua.apambiente.pt/pt/cheias) website. No documented data feed was found.
- **Volcano alert levels (Azores)** — CIVISA lists the current levels on [its website](https://www.civisa.pt/alertas). No data feed was found.
- **Tsunami alerts (Portugal)** — no public data feed was found for the national tsunami warning centre, run by IPMA.
- **Flood forecasts (Ireland)** — Met Éireann launched a public [flood forecast](https://www.met.ie/forecasts/flood-forecast) in December 2026, with four levels for each county. It is published as map images and text, and no data feed was found. The Office of Public Works has open [river levels](https://waterlevel.ie/page/api/), but without flood stages in its live files.
- **Forest fire danger notices (Ireland)** — the Department of Agriculture issues these as web notices. No data feed was found.
- **Earthquakes (Ireland)** — the [Irish National Seismic Network](https://www.insn.ie/events/) lists events in web tables. No event data service was found. [BGS](./uk/bgs-earthquakes.md) covers nearby areas.
- **Flood and storm surge warnings (Netherlands)** — the national water management centre (WMCN) publishes these on [its website](https://waterberichtgeving.rws.nl/). No documented data feed was found.
- **Wildfire risk (Netherlands)** — the fire service shows a phase for each region on [its website](https://www.brandweer.nl/natuurbrandrisico/). No data feed was found.
- **Flood warnings (Belgium)** — [Wallonia](https://hydrometrie.wallonie.be/) and [Flanders](https://waterinfo.vlaanderen.be/) each show flood status on their websites. Both have open data services for river levels, but no data feed was found for the flood phases themselves.
- **Earthquakes (Luxembourg)** — the [European Center for Geodynamics and Seismology](https://www.ecgs.lu/seismic-network/) runs the national network, but no earthquake feed was found. The [Belgian feed](./belgium/rob-earthquakes.md) also covers Luxembourg.
- **S!RENEN (Denmark)** — the national system that sends public alerts to phones. [Its website](https://www.brs.dk/en/sirenen/) explains the system, but no public data feed of the alerts was found.
- **Fire danger and burning bans (Denmark)** — the Danish Emergency Management Agency shows a fire danger index and local burning bans on [Brandfare.dk](https://www.brs.dk/da/borger/forebyg-brand/brandfare.dk). No documented data feed was found.
- **Tsunami and landslide alerts (Greenland)** — no public data feed was found.
- **Emergency warnings (Finland)** — the national warnings that authorities send to phones, radio, and TV (*vaaratiedote*, FI-Alert). The Emergency Response Centre Agency shows them on [112.fi](https://112.fi/en/) while they are in force. The site's [RSS feed](https://112.fi/en/incident-notifications-archive/-/asset_publisher/fc79J0cu9lDI/rss) is for problems with the 112 emergency number service, not for these warnings. No data feed for the warnings was found.
- **Avalanche forecasts (Finland)** — FMI publishes these for mountain areas in Lapland and Ruka in winter, on [its website](https://en.ilmatieteenlaitos.fi/avalanche-forecast). The map is an image, and no data feed was found.
- **Canadian Earthquake Early Warning** — the direct alert stream is only for technical partners registered with Natural Resources Canada. Its public alerts are sent through [Alert Ready](./canada/alert-ready.md).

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
