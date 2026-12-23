# KNMI Weather Warnings (Netherlands)

## What this is
KNMI is the Dutch national weather service. Its data platform publishes the public weather warnings for the Netherlands as CAP and JSON files with exact shapes. This dataset, "KNMI public weather warnings", replaced an older one on 2 November 2026.

---

## Who issues it
- **Issuing authority:** Koninklijk Nederlands Meteorologisch Instituut (KNMI)
- **Country / region:** Netherlands (European part)
- **Feed type:** Issuer's own feed

---

## Hazards and alert levels
- **Hazards covered:** Fog, road ice, snow, rain, thunderstorms, wind gusts, waterspouts, high temperatures, and low temperatures
- **Alert types:** Warnings, and early notices of potentially dangerous weather
- **Level or colour system:** Yellow (`Moderate`), orange (`Severe`), and red (`Extreme`)
- **Typical lead time:** Up to 48 hours for warnings, and up to a week for potentially dangerous weather
- **Not included:** Floods, storm surges, forest fires, and earthquakes

---

## Alert content and format
- **Format(s):** JSON and CAP 1.2 XML
- **CAP version and profile:** CAP 1.2, MeteoAlarm profile v2.0
- **Languages:** Dutch and English
- **How areas are given:** Polygons, with a text description. The CAP files checked had no area codes.
- **Key fields:**
  - **JSON:** `phenomenon`, `warning_type`, `status`, `operational_status`, `texts`, and for each part `color`, `severity`, `onset`, `expires`, `probability_percentage_range`, `area`, and `guidance`
  - **CAP:** `event`, `severity`, `responseType`, `onset`, `expires`, `headline`, `polygon`, and MeteoAlarm's `awareness_level` and `awareness_type`
- **Updates and cancellations:** Each JSON file is a full picture that replaces the one before. Ended warnings appear one last time as `expired` or `cancelled`. In CAP, an expired warning gets an `Update` with `responseType` set to `AllClear`, and a withdrawn one gets a `Cancel`.
- **Test messages:** Check `publication_type` and `operational_status` in the JSON. All records before 2 November 2026 are test data.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open with registration. KNMI also publishes a shared key that works without an account.
- **Primary access:** KNMI Open Data API, with the key in the `Authorization` header
  - **List files:** `https://api.dataplatform.knmi.nl/open-data/v1/datasets/KNMI-public-weather-warnings/versions/1.0/files?sorting=desc&orderBy=lastModified`
  - **Get a download link:** `https://api.dataplatform.knmi.nl/open-data/v1/datasets/KNMI-public-weather-warnings/versions/1.0/files/{filename}/url`
  - **Keys:** the shared key and sign-up steps are on the [Open Data API page](https://developer.dataplatform.knmi.nl/open-data-api)
- **Push delivery:** MQTT, on the topic `dataplatform/file/v1/KNMI-public-weather-warnings/1.0/#`. This needs a separate free key from the [Notification Service](https://developer.dataplatform.knmi.nl/notification-service).
- **Update frequency:** When a warning changes, plus one JSON file every day at 05:30 UTC
- **Polling and rate limits:**
  - **Registered key:** 1,000 requests per hour
  - **Shared key:** 50 requests per minute and 3,000 per hour, shared by everyone without an account
  - KNMI treats frequent checking for new files as misuse, and recommends MQTT instead
- **Archive depth:** Real warnings since 2 November 2026
- **Licence:** CC BY 4.0
- **Redistribution conditions:** Credit KNMI

---

## Notes
- **Use the newest JSON file for the current state.** File names start with `public_warnings_`. An empty `warnings` list means that there are no warnings.
- **Do not rely on CAP severity alone.** An `AllClear` message can still have severity `Moderate`. Check `responseType`, or `awareness_level`, which changes to green.
- **Separate early notices from warnings.** In the JSON, `warning_type` is `warning` or `potentially-dangerous-weather`. In CAP, early notices have urgency `Future`.
- **One CAP file covers one part of a warning.** A warning with several areas or periods has several CAP files, but only one JSON file.
- **The shared key changes.** The current one is valid until 1 August 2027. KNMI replaces it on the same page.
- **The older sources have ended.** The dataset `waarschuwingen_nederland_48h` stopped on 2 November 2026, and KNMI's old warnings RSS file has not changed since 2023.
- **There is a version for professionals.** `KNMI-public-weather-warnings-extended` adds early notices with a lower probability. It was not tested.
- **Data feed vs viewer.** https://www.knmi.nl/nederland-nu/weer/waarschuwingen/ is the public page.
- **Checked against live data:** 23 December 2026, with the shared key. No warnings were active, so recent fog warnings were checked instead. MQTT was not tested.

---

## Official documentation
- Dataset page: https://dataplatform.knmi.nl/dataset/knmi-public-weather-warnings-1-0
- Technical documentation: https://dataplatform.knmi.nl/dataset/docs/knmi-public-weather-warnings-1-0
- JSON schema: https://browser.dataplatform.knmi.nl/technical_documentation/docs/warnings/attachments/snapshot.schema.json
- Open Data API: https://developer.dataplatform.knmi.nl/open-data-api
