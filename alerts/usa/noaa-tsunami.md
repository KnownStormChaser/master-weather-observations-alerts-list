# NOAA Tsunami Warning Centers

## What this is
NOAA's National Weather Service runs two tsunami warning centers that watch for earthquakes and other tsunami sources around the clock. Each publishes its latest message as an Atom feed and a CAP file on tsunami.gov. This is **the issuer's own feed**.

Between them, the centers cover the United States, **Canada**, and, for international guidance, much of the Pacific and Caribbean.

---

## Who issues it
- **Issuing authority:** NOAA / National Weather Service
- **Country / region:** United States, Canada, and the British Virgin Islands, plus guidance for Pacific and Caribbean countries
- **Feed type:** Issuer's own feed

| Center | Code | Area served |
|---|---|---|
| National Tsunami Warning Center (NTWC), Palmer, Alaska | `PAAQ` | Continental US, Alaska, and Canada |
| Pacific Tsunami Warning Center (PTWC), Honolulu, Hawaii | `PHEB` | Hawaii, US Pacific and Caribbean territories, and the British Virgin Islands; international guidance for the Pacific and Caribbean |

---

## Hazards and alert levels
- **Hazards covered:** Tsunamis
- **Alert types:**

| Level | Meaning |
|---|---|
| Warning | Widespread flooding is possible, expected, or happening. Move to high ground or inland. |
| Advisory | Strong currents or dangerous waves are possible. Stay out of the water. |
| Watch | A distant event may affect the area later. Be ready to act. |
| Information statement | An earthquake has happened, usually with no tsunami threat |
| Threat message | International guidance only. Each country decides its own alerts. |

- **Level or colour system:** Uses the levels above
- **Typical lead time:** Minutes for nearby earthquakes, hours for distant ones
- **Not included:** Decisions made by other countries' authorities

---

## Alert content and format
- **Format(s):** Atom index, CAP XML, plain-text bulletin, and event data as JSON (linked from the CAP file)
- **CAP version and profile:** CAP 1.2 with the IPAWS profile and NOAA's tsunami profile (CAP-TSU). Messages are digitally signed.
- **Languages:** English
- **How areas are given:** In the information statements checked, only the earthquake's position, as a zero-radius circle. **TBD:** how alert areas are given in an actual warning.
- **Key fields:** `EventPreliminaryMagnitude`, `EventOriginTime`, `EventDepth`, `EventLatLon`, and `EventLocationName`, as CAP parameters
- **Updates and cancellations:** Numbered messages for the same event. The number and event ID are in the identifier, e.g., `PAAQ-1-tqexqh`.
- **Test messages:** None seen in the feeds. Filter on `status` = `Actual` anyway.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**

| Center | Atom | Latest CAP file |
|---|---|---|
| NTWC | https://www.tsunami.gov/events/xml/PAAQAtom.xml | https://www.tsunami.gov/events/xml/PAAQCAP.xml |
| PTWC | https://www.tsunami.gov/events/xml/PHEBAtom.xml | https://www.tsunami.gov/events/xml/PHEBCAP.xml |

- **Active alerts:** Each feed holds **only the latest message**, whatever its level and even after it has expired. Check the event type and the `expires` time.
- **Push delivery:** None for these files
- **Polling and rate limits:** None found in the documentation
- **Archive depth:** One message per feed. Earlier messages can be viewed on tsunami.gov.
- **Licence:** Public domain (US government work)
- **Redistribution conditions:** Do not present changed content as official or imply NWS endorsement

---

## Notes
- **Most messages are not alerts.** Both feeds held "no danger" information statements when checked. Do not treat a new message as a warning without reading its level.
- **Use the right center.** PTWC's international messages can mention US areas, but they are not meant for alert decisions there.
- **Aggregator overlap.** The [NWS alerts feed](./nws-alerts.md) also has tsunami warning, watch, and advisory event types.
- **Canada.** NTWC covers Canadian coasts, and Environment Canada carries tsunami alerts in [its own feed](../canada/eccc-alerts.md).
- **Checked against live data:** 22 December 2026 (the latest message from each center).

---

## Official documentation
- Message definitions: https://www.tsunami.gov/?page=message_definitions
- Feeds and subscriptions: https://www.tsunami.gov/?page=productRetrieval
- Tsunami CAP profile: https://www.tsunami.gov/?page=cap
- Terms of use: https://www.weather.gov/disclaimer
