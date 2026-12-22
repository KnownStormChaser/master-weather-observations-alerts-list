# <ALERT FEED OR SERVICE>

## What this is
<One or two paragraphs describing the service: who issues the alerts, which
area and hazards it covers, and how the data is distributed. State clearly
whether this is the issuing authority's own feed or an official aggregator that
collects alerts from several authorities.>

---

## Who issues it
- **Issuing authority:** <Agency legally or officially responsible for the alerts>
- **Country / region:** <Country or multi-national>
- **Feed operator (if different):** <e.g., an aggregator or national data portal>
- **Feed type:** <Issuer's own feed / official aggregator>
- **Contributing authorities:** <For aggregators only: how many, and where the list is published. Omit for a single issuer.>

---

## Hazards and alert levels
- **Hazards covered:** <e.g., wind, rain, snow, thunderstorms, tornadoes, heat, cold, flooding, marine, air quality, avalanche, earthquake, tsunami, volcano; or all hazards>
- **Alert types:** <e.g., warning / watch / advisory / statement>
- **Level or colour system:** <e.g., yellow / orange / red, and what decides the level. Note if there is none.>
- **Typical lead time:** <How far ahead alerts are issued, if stated>
- **Not included:** <Official alerts issued elsewhere, e.g., floods by a separate agency>

---

## Alert content and format
- **Format(s):** <CAP XML / GeoJSON / JSON / Atom or RSS index>
- **CAP version and profile:** <e.g., CAP 1.2 with a national profile. Write "not CAP" if it uses its own schema, and link the schema.>
- **Languages:** <Languages in the feed, and whether each one is a separate message or a separate block in the same message>
- **How areas are given:** <Polygons / zone or region codes / both. If codes only, link the matching boundary file.>
- **Key fields:** <Event, severity, urgency, certainty, onset, expiry, and any national parameters worth knowing>
- **Updates and cancellations:** <How a changed or cancelled alert appears: new message that references the old one, message removed from the feed, or both>
- **Test messages:** <Whether test or exercise messages appear in the live feed, and how to filter them>

---

## Data availability
- **Is the data free?** Yes / Yes (registration required) / Partial
- **Is the data downloadable?** Yes / No
- **Access tier:** <Open (no account) / Open with registration / Open with restrictions>
- **Primary access:**
  - <Feed, API, or directory URL>
  - <Example request, including any required headers such as User-Agent>
- **Active alerts:** <URL that returns only the alerts in force>
- **Push delivery:** <AMQP / MQTT / WebSub / none>
- **Polling and rate limits:** <Official limit or recommended interval>
- **Archive depth:** <How long expired alerts stay available, and where any long-term archive is>
- **Licence:** <Specific terms, and the required attribution wording>
- **Redistribution conditions:** <Any extra rules for showing alerts to others, e.g., no edits, show issue time, link to the source. Write "none stated" if there are none.>

---

## Zone boundaries (optional)
<Use when alerts refer to zones by code. Give the download link, format, version,
and licence of the boundary file, and how often it changes.>

---

## Scope note (optional)
<Use only when something about the feed needs flagging, e.g., an open feed whose
licence is unclear, or a feed that reports events after they happen rather than
issuing warnings.>

---

## Notes
- **Aggregator overlap.** <Whether the same alerts also reach another catalogued feed, and which one is more complete or more timely.>
- **Data feed vs viewer.** <Name any official warning map or app and make clear that it is not the downloadable feed.>
- <Known delays, missing fields, duplicate messages, time zone quirks.>

---

## Recent version history (optional)
<Include when the alert levels, format, or endpoints have changed in a way that
affects users. Newest first. Otherwise omit.>

---

## Official documentation
- <Alert service page>
- <Feed or API documentation>
- <CAP profile or schema>
- <Licence or terms of use>
