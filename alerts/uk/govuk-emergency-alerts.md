# UK Emergency Alerts (GOV.UK)

## What this is
Emergency Alerts is the UK government's system for warning people about threats to life, by sending messages to mobile phones in the affected area. GOV.UK publishes each alert in an open Atom feed.

This is an **all-hazards system** that is used rarely: the feed held 18 alerts sent since 2021, including tests.

---

## Who issues it
- **Issuing authorities:** The UK government, devolved governments, emergency services, and other public bodies that deal with emergencies
- **Country / region:** United Kingdom
- **Feed operator:** UK government (GOV.UK)
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** Any threat to life. GOV.UK gives wildfires, severe flooding, and extreme storms as examples.
- **Alert types:** Emergency alerts
- **Level or colour system:** None. Every alert means a possible danger to life.
- **Typical lead time:** Not stated
- **Not included:** Ordinary weather and flood warnings; see the [Met Office](./metoffice-warnings.md) and [Environment Agency](./ea-floods.md)

---

## Alert content and format
- **Format(s):** Atom
- **CAP version and profile:** Not CAP
- **Languages:** English, and sometimes also Welsh for alerts in Wales
- **How areas are given:** Area names only, with no shapes or codes
- **Key fields:** `title` (the area), `published` (time sent), `content` (the full message), and `summary` (area, time sent, and time stopped)
- **Updates and cancellations:** An ended alert stays in the feed, with a "Stopped" time in `summary` and "Stopped sending at" in the message
- **Test messages:** Some entries are public tests, described as tests only in the message text

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account)
- **Primary access:** https://www.gov.uk/alerts/feed.atom
- **Active alerts:** No separate feed. Look for entries with no "Stopped" time; how a current alert is shown is **TBD**, as none was active when checked.
- **Push delivery:** None for data
- **Polling and rate limits:** None found
- **Archive depth:** All alerts since the first public tests in May 2021
- **Licence:** Open Government Licence v3.0. Credit the publisher and link to the source.
- **Redistribution conditions:** None stated beyond credit

---

## Scope note
The feed has **no separate field for the type of hazard**, which is only in the message text. It is included because it is the UK's national all-hazards system, and because the area and times follow a fixed layout in `summary`.

---

## Notes
- **Times.** `summary` gives times in square brackets, such as `[2026-08-14 19:01 BST]`, which are easy for software to read.
- **Order.** Entries were listed oldest first when checked, so the newest alert is last.
- **Do not rely on it for speed.** Phones receive alerts directly, and GOV.UK pages can be cached for a time.
- **Still marked beta.** GOV.UK describes the service as new and on trial.
- **Checked against live data:** 22 December 2026 (no active alerts; the latest was a wildfire alert for England and Wales on 14 August 2026).

---

## Official documentation
- About Emergency Alerts: https://www.gov.uk/alerts
- Past alerts: https://www.gov.uk/alerts/past-alerts
