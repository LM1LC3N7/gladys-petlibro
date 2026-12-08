# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of PETLIBRO (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-16

### Added

- PETLIBRO account (e-mail and password): the token is kept across restarts. A
  sign-in refused, an unknown e-mail, or a token refused because the PETLIBRO
  app signed in with the same account are reported without signing in again
  and again (at most one sign-in every 15 minutes); the guide explains the
  second account to share the devices with.
- One device per dry food feeder (Granary, Granary Camera, Air, One RFID,
  Space): "Feed now" button (portions set in the configuration), "Feeding
  plan" switch, food level (per hopper on the two-hopper Granary), portions
  dispensed today, meals today, last meal, desiccant (percent of its cycle,
  days left, "Desiccant replaced" button), battery, battery low, mains power,
  online state.
- One device per Polar wet food feeder: food level, temperature, cleaning
  (percent, days left, "Cleaned" button), battery, online state.
- One device per Dockstream fountain: "Pump" switch (Dockstream 2), water
  level against its low-water threshold, water level %, water left and drunk
  today in mL, drinks today, filter and cleaning (percent, days left, reset
  buttons), battery, charging and mains power (Cordless), error, online state.
- The scene action "Feed with a PETLIBRO feeder" (1 to 48 portions, 16 on the
  Air) and the scene triggers "Meal dispensed" (portions) and "PETLIBRO alert"
  (food low, water low, battery low, desiccant or filter to replace, cleaning
  due, device error).
- "Test the connection" button with the list of the devices.
- Feature names and alert messages in French or English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-petlibro/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-petlibro/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-petlibro/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-petlibro/releases/tag/v0.1.1
