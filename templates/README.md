# Templates

These templates are here to make adding new entries fast and consistent.

The available templates are:
- [`radar.template.md`](./radar.template.md) — weather-radar networks and composites
- [`satellite.template.md`](./satellite.template.md) — operational weather satellite series and constellations
- [`alerts.template.md`](./alerts.template.md) — official alert feeds for weather, other natural hazards, and all hazards

How to use:
1. Copy the template that fits the data.
2. Rename the file to the network, satellite series, or alert service name (e.g. `mrms.md`, `goes-r-series.md`, `nws-alerts.md`).
3. Place the file in the right folder:
   - `radar/<country-or-organization>/`
   - `satellites/<geostationary-or-polar_orbiting>/<country-or-organization>/`
   - `alerts/<country-or-organization>/`
4. Fill in all fields you can verify from official documentation and the live data.
5. If a field is unknown, leave `TBD` (do not guess).
6. Add the entry to the index tables in that section's README, and update the entry count in the main [README](../README.md).

Tips:
- Sections marked **(optional)** can be left out if there is nothing to put in them. Remove "(optional)" from the header when you keep one.
- Folder names use lowercase full country names, except `uk` and `usa`. Multi-country European products go under `eu`.
- Links between entries in this repository use relative paths. Links to the [Master Weather Model List](https://github.com/KnownStormChaser/master-weather-model-list) need the full GitHub URL, because relative links do not work between repositories.
- Radar-derived nowcasts and other forecasts belong in the model list, not here.
