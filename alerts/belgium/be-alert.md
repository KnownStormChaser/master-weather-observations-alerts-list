# BE-Alert (Belgium)

## What this is
BE-Alert is Belgium's national public warning system. Mayors, governors, and the interior minister use it to warn people about emergencies. Its messages are also published through a CAP service, with RSS, Atom, and JSON lists.

---

## Who issues it
- **Issuing authority:** Local, provincial, and federal authorities. The system is run by the National Crisis Center (NCCN).
- **Country / region:** Belgium
- **Feed type:** Official aggregator

---

## Hazards and alert levels
- **Hazards covered:** All hazards, such as fires, smoke, rising water, and water or phone outages
- **Alert types:** Alert (immediate danger), vigilance (probable danger), and test
- **Level or colour system:** No colours. The type is shown by three CAP fields together:
  - **Alert:** urgency `Immediate`, severity `Severe`, certainty `Observed`
  - **Vigilance:** urgency `Expected`, severity `Severe`, certainty `Likely`
  - **Test:** all three `Unknown`
- **Typical lead time:** Usually none. Messages are mostly about emergencies already under way.
- **Not included:** Routine weather warnings. Use [RMI](./rmi-warnings.md) for these.

---

## Alert content and format
- **Format(s):** CAP 1.2 XML, with RSS, Atom, or JSON lists
- **CAP version and profile:** CAP 1.2
- **Languages:** The language of the issuing authority. The test alert checked was in French.
- **How areas are given:** Polygons
- **Key fields:** `event` (type of message), `headline`, `description`, `urgency`, `severity`, `certainty`, `effective`, `expires`, and `polygon`
- **Updates and cancellations:** A change is a new `Update` or `Cancel` message that names the first one
- **Test messages:** Tests appear in the live feed. Check the three fields above.

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open (no account), but the service may only open from some countries (see Notes)
- **Primary access:**
  - **Active alerts, RSS:** https://publicalerts.be/CapGateway/feed/rss
  - **Active alerts, Atom:** `https://publicalerts.be/CapGateway/feed/atom`
  - **Active alerts, JSON:** `https://publicalerts.be/CapGateway/feed`
  - **Test service, no key needed:** https://sandbox.publicalerts.be/CapGateway/feed/rss
- **Push delivery:** None found
- **Update frequency:** As messages are sent
- **Polling and rate limits:** 20 requests per minute for each IP address. The guide asks for one request per minute from each system.
- **Archive depth:** Past alerts can be requested, for up to one year
- **Licence:** Not stated
- **Redistribution conditions:** The guide for partners asks that messages be shown word for word, in full, and with the BE-Alert logo

---

## Notes
- **You may need a connection in Belgium.** On 23 December 2026, the RSS list timed out from Canada but opened through a VPN server in Belgium. Which other countries work was not checked, and the official guides do not mention a limit.
- **No key was needed for the RSS list.** The official guide still says to email be-alert@nccn.fgov.be for a key before using the live service, so ask for one if you plan to rely on it.
- **The normal list shows only active alerts.** It is empty when nothing is happening. Add `?activeOnly=false` to include past alerts. On the test service, this made the JSON list about 20 MB.
- **The test service is not real.** It contains only trial messages, and some are marked `Actual`.
- **Data feed vs viewer.** https://publicalerts.be/ is the public page.
- **Checked against live data:** 23 December 2026 (the RSS list opened, with no active alerts). The live Atom and JSON lists were not opened. The alert details here come from the official guides and the test service.

---

## Official documentation
- Guides and service description: https://sandbox.publicalerts.be/Sandbox/guides/getting-started
- Technical FAQ (PDF): https://sandbox.publicalerts.be/Sandbox/docs/faq.pdf
- About BE-Alert: https://www.be-alert.be/en
