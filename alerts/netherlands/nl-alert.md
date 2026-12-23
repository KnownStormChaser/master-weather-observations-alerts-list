# NL-Alert (Netherlands)

## What this is
NL-Alert is the Dutch system that sends emergency messages to every phone in an area. The government's NL-Alert website lists current and past messages, and the service behind it returns them as JSON with the area of each alert.

---

## Who issues it
- **Issuing authority:** Dutch authorities, such as the safety regions. The website is made for the Ministry of Justice and Security.
- **Country / region:** Netherlands
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** All hazards. Most recent messages were about fires with smoke and power cuts.
- **Alert types:** Emergency messages, and later messages that say it is safe again
- **Level or colour system:** None
- **Typical lead time:** Usually none. Messages are mostly about emergencies already under way.
- **Not included:** Routine weather warnings. Use [KNMI](./knmi-warnings.md) for these.

---

## Alert content and format
- **Format(s):** JSON
- **CAP version and profile:** Not CAP
- **Languages:** Dutch. Some messages include English after `***`.
- **How areas are given:** Polygons, as text with pairs of latitude and longitude
- **Key fields:** `id`, `message`, `type`, `start_at`, `stop_at`, and `area`
- **Updates and cancellations:** A follow-up or all-clear is a new message, with no link to the first one
- **Test messages:** National tests are in the list. They are marked only in the text, and have the same `type` as real alerts.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** https://api.public-warning.app/api/v1/providers/nl-alert/alerts
- **Push delivery:** None found
- **Update frequency:** As messages are sent
- **Polling and rate limits:** None found
- **Archive depth:** The latest 20 messages, about two months when checked
- **Licence:** Not stated for this service
- **Redistribution conditions:** Not stated

---

## Notes
- **This address is not documented.** The official website https://actueel.nl-alert.nl/ uses it, but it is not described as a public data service, so it could change.
- **Check `stop_at`.** The list holds past alerts, and can have no active ones.
- **Watch for tests.** A test message says so in Dutch: "Dit bericht is een test".
- **Hazards are only in the text.** There is no field for the type of emergency.
- **Data feed vs viewer.** https://actueel.nl-alert.nl/ is the public list.
- **Checked against live data:** 23 December 2026 (20 messages, the newest from 11 December, and none active).

---

## Official documentation
- No official data documentation was found
- About NL-Alert (Dutch): https://www.nl-alert.nl/
