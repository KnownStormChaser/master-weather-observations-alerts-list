# NOAA Space Weather Alerts (SWPC)

## What this is
NOAA's Space Weather Prediction Center (SWPC) issues the official US watches, warnings, and alerts for solar and geomagnetic activity. All recent messages are published in one open JSON file. This is **the issuer's own feed**.

It is useful for anyone affected by solar storms, such as power grid operators, pipeline operators, airlines, satellite operators, radio users, and people who rely on precise GPS, as well as aurora watchers.

---

## Who issues it
- **Issuing authority:** NOAA / National Weather Service, Space Weather Prediction Center
- **Country / region:** Global effects, with impact notes written mainly for the United States
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Geomagnetic storms, solar radiation storms, radio blackouts from solar flares, high electron levels at satellite altitude, and solar radio bursts
- **Alert types:**

| Type | Meaning |
|---|---|
| Watch | A geomagnetic storm is possible in the next few days |
| Warning | A set level is expected soon |
| Alert | A set level has been reached |
| Summary | Report after an event has ended |

- **Level or colour system:** The NOAA Space Weather Scales, from 1 (minor) to 5 (extreme): **G** for geomagnetic storms, **S** for solar radiation storms, and **R** for radio blackouts

| Geomagnetic K-index | NOAA scale | Warning code | Alert code |
|---|---|---|---|
| 4 | Below G1 | `WARK04` | `ALTK04` |
| 5 | G1 Minor | `WARK05` | `ALTK05` |
| 6 | G2 Moderate | `WARK06` | `ALTK06` |
| 7 | G3 Strong | `WARK07` (7 or higher) | `ALTK07` |
| 8 | G4 Severe | — | `ALTK08` |
| 9 | G5 Extreme | — | `ALTK09` |

Storm watches use `WATA20` (G1), `WATA30` (G2), `WATA50` (G3), and `WATA99` (G4 or higher).

- **Typical lead time:** Up to about three days for a watch; minutes to hours for a warning; none for an alert

---

## Alert content and format
- **Format(s):** JSON, with the message itself as plain text
- **CAP version and profile:** Not CAP
- **Languages:** English
- **How areas are given:** In the text only, as "poleward of" a geomagnetic latitude
- **Key fields:** `product_id`, `issue_datetime` (UTC), and `message`. Inside `message`, each detail is on its own labelled line, such as `Space Weather Message Code:`, `Serial Number:`, `Valid From:`, `Valid To:`, `NOAA Scale:`, and `Potential Impacts:`.
- **Updates and cancellations:** New messages with new serial numbers. A storm watch states that it replaces all earlier watches.
- **Test messages:** None seen

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** https://services.swpc.noaa.gov/products/alerts.json
- **Active alerts:** No active-only list. Read `Valid From` and `Valid To` for warnings, and the newest watch for the days ahead.
- **Current and forecast levels:** https://services.swpc.noaa.gov/products/noaa-scales.json gives today's G, S, and R levels and a three-day outlook as separate fields. It is the easiest file to use for a simple status display.
- **Push delivery:** Email only, by free subscription
- **Polling and rate limits:** None published. The file is cached for 60 seconds, so there is no benefit in checking more often.
- **Archive depth:** About 30 days (41 messages when checked). Long-term records are kept by NCEI.
- **Licence:** Public domain (US government work)
- **Redistribution conditions:** Do not present changed content as official or imply NOAA endorsement

---

## Scope note
This catalog normally leaves out feeds whose details are only in free text. Space weather alerts are a documented exception, because the message lines are labelled and consistent enough for software to read, and `noaa-scales.json` gives the main levels as proper fields.

---

## Notes
- **Two different codes.** `product_id` (e.g., `K04W`) is not the same as the message code used in NOAA's documentation (e.g., `WARK04`). The message code is on the first line of the text.
- **Most messages are minor.** Many are for K-index 4 or high electron levels. For power grid use, filter for G-scale watches, warnings, and alerts.
- **Website address.** NOAA's space weather pages now redirect from `swpc.noaa.gov` to `spaceweather.gov`. The data address (`services.swpc.noaa.gov`) still works as before.
- **Notifications Timeline graphic.** In May 2026 NOAA said that this web graphic was missing some messages during a system change, and advised using the text listing instead.
- **Canada.** See [Space Weather Canada Alerts](../canada/nrcan-space-weather.md).
- **Forecast models.** Aurora and other space weather models are in the [Master Weather Model List](https://github.com/KnownStormChaser/master-weather-model-list/tree/main/models/space_weather_models).
- **Checked against live data:** 22 December 2026.

---

## Official documentation
- Alerts, watches, and warnings: https://www.spaceweather.gov/products/alerts-watches-and-warnings
- Message codes: https://www.spaceweather.gov/content/subscription-services
- NOAA Space Weather Scales: https://www.spaceweather.gov/noaa-scales-explanation
- Data access: https://www.spaceweather.gov/content/data-access
- Terms of use: https://www.weather.gov/disclaimer
