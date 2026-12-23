# LU-Alert (Luxembourg)

## What this is
LU-Alert is Luxembourg's national public warning system. It carries weather, flood, fire, and other alerts from the responsible authorities in one place. The messages are published as CAP files on the national open data portal, and as JSON on the LU-Alert website.

---

## Who issues it
- **Issuing authority:** Luxembourg public authorities. These include MeteoLux (weather), the Water Management Agency, AGE (floods), the fire and rescue service, CGDIS, and the food safety agency, ALVA.
- **Country / region:** Luxembourg
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Wind, thunderstorms, rain, freezing rain, snow, cold, heat, floods, ozone, fine particles, major fires, landslides, earthquakes, and other emergencies
- **Alert types:** Alerts, information messages, and tests
- **Level or colour system:** Given in the `cb-eu-level` parameter:
  - `ALERT_LVL_1`: red (high risk)
  - `ALERT_LVL_2`: orange (medium risk)
  - `ALERT_LVL_3`: yellow (low risk)
  - `ALERT_LVL_4`: information
  - `TEST`: test
- **Typical lead time:** Varies by hazard. A wind alert checked was sent about 23 hours ahead. Fire alerts are sent during the event.
- **Not included:** Earthquake early warning

---

## Alert content and format
- **Format(s):** CAP XML files (open data portal), or JSON with the same fields (website)
- **CAP version and profile:** CAP-LU, Luxembourg's own version of CAP 1.2
- **Languages:** French, English, and German
- **How areas are given:** Polygons. Some alerts have no area.
- **Key fields:** `sender`, `event`, `eventCode`, `cb-eu-level`, `effective`, `onset`, `expires`, `headline`, `description`, and `polygon`
- **Updates and cancellations:** `Update` and `Cancel` messages name the earlier message in `references`. Some `Cancel` messages have no other details. The JSON list also uses `Resume`, which is not part of standard CAP.
- **Test messages:** Tests are marked `Actual`, like real alerts. Check `cb-eu-level` for `TEST`.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:**
  - **Active alerts, JSON:** https://lu-alert.lu/ctie/lualert?status=INPROGRESS
  - **CAP files, dataset page:** https://data.public.lu/en/datasets/alertes-du-systeme-lu-alert/
  - **CAP files, list for programs:** https://data.public.lu/api/2/datasets/67aca67bcaea3ae62308114f/resources/?page=1&page_size=20
- **Push delivery:** None found
- **Update frequency:** As messages are sent. CAP files usually appeared within about 5 minutes, but see Notes.
- **Polling and rate limits:** None found
- **Archive depth:** CAP files since July 2025
- **Licence:** CC BY for the CAP files. Not stated for the website JSON.
- **Redistribution conditions:** Name LU-Alert as the source

---

## Notes
- **The CAP files may be behind.** On 23 December 2026, the newest file was from 15 December, but the website JSON had eight newer alerts. All eight were food recalls. Until this is fixed, check the JSON as well.
- **The website JSON is not documented.** It is the data behind the LU-Alert website, so it could change without notice.
- **Most messages are food recalls.** To keep only natural hazards, use `sender` (`[Meteolux]` or `[AGE]`) or `eventCode`, such as `WIND`, `HEAT`, or `FLOOD`. Large fires come from `[CGDIS]`. A few messages are about police matters.
- **Do not use `severity`, `urgency`, or `certainty`.** They were `Unknown` in every alert checked.
- **The JSON times are in milliseconds** since 1 January 1970 (UTC). The CAP files use normal dates.
- **The CAP files use their own namespace,** `urn:oasis:names:tc:emergency:cap:1.2:profile:cap-lu:1.0`. Some CAP software may need a small change to read them.
- **Descriptions contain HTML.** Remove the tags before showing the text.
- **Data feed vs viewer.** https://lu-alert.lu/en.html is the public page.
- **Checked against live data:** 23 December 2026 (eight active alerts, and about 280 of the 926 CAP files).

---

## Official documentation
- Dataset page and CAP-LU guide (French): https://data.public.lu/en/datasets/alertes-du-systeme-lu-alert/
- Alert levels and categories: https://lu-alert.lu/en/all-about-lu-alert/alert-levels-and-categories.html
- Open data portal API guide: https://data.public.lu/en/docapi/
