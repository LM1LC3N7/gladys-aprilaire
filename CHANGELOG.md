# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for Aprilaire (no logo on the cover)

## [0.1.3] - 2026-12-02

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-03

### Fixed

- Adding the thermostat failed with "HTTP 422 … t_device_feature.min cannot be null": the fan list
  (`text`/`select`) had no `min` and `max`, which Gladys requires, so Gladys refused the whole
  device. It now has 0 and 0, like the other text/select integrations, and a test checks every
  feature of every device the module can build against the Gladys model. Gladys saves a device in
  one transaction, so nothing of the refused thermostat was kept: update, then add it again from the
  Discovery tab.

## [0.1.1] - 2026-10-29

### Added

- Aprilaire 8800-series Wi-Fi thermostats over their local "Home Automation" protocol (one TCP
  session kept open, never two): temperature, humidity, outdoor sensors, heating and cooling
  setpoints, mode, fan, operating state, fan running, hold, humidifier, dehumidifier, fresh air,
  air cleaner and thermostat error; the device known by its MAC address.
- Commands behind "Allow the commands" (off by default): mode heating / cooling / auto, fan,
  setpoints 4.5 to 32 °C (the manufacturer's 40-99 °F converted exactly), each confirmed by a read
  back.
- The stop (mode Off), never behind the option: first on the line, kept in `/data` until confirmed,
  sent again at a restart before the configuration is read.
- "Test the connection" button; status and transport badge.

[Unreleased]: https://github.com/LM1LC3N7/gladys-aprilaire/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-aprilaire/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-aprilaire/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-aprilaire/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-aprilaire/releases/tag/v0.1.1
