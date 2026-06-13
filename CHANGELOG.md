# Changelog

All notable changes to PulpFaction are documented here.

---

## [2.4.1] - 2026-05-29

- Hotfix for carbon credit recalculation bug that was doubling offset values on mills with dual-stage black liquor recovery — caught it before anyone submitted to the registry, thankfully (#1337)
- Fixed a race condition in the EPA NPDES report auto-filer that occasionally sent a blank DMR XML payload if the sensor polling thread was still warming up
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added real-time permit exceedance alerting for BOD5 and TSS thresholds with configurable lead-time windows — operators finally stop finding out when the inspector is already in the parking lot (#1201)
- Reworked the biomass-to-energy offset calculation engine to support Verified Carbon Standard methodologies alongside the existing Gold Standard path; the math got messy but it's solid now (#1189)
- Outfall monitor ingestion pipeline now handles the Hach sc200 controller's occasional malformed timestamp packets without dropping the entire batch (#1198)
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched an edge case in DMR generation where conductivity readings near the permit limit were being rounded in the wrong direction and triggering false exceedance flags (#892)
- Voluntary carbon market API integration updated to handle the new registry submission schema that rolled out in January — broke silently over the holiday and nobody noticed until a mill asked where their credits went (#901)

---

## [2.2.0] - 2025-09-17

- Initial release of the carbon credit module; connects effluent treatment efficiency metrics to real-time offset calculations and submits to supported voluntary markets automatically (#441)
- Sensor telemetry ingestion now supports Modbus TCP in addition to the existing 4-20mA polling — opens up a lot of older mill hardware that was previously a manual data entry nightmare
- Discharge monitoring report auto-filing overhauled to support the updated NeT-DMR schema; previous version was technically working but felt like it was held together with duct tape
- Minor fixes