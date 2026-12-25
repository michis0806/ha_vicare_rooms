# Changelog

All notable changes to this integration are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.1] - 2026-12-25

### Deprecated

- Final release. ViCare Rooms is no longer maintained. Home Assistant 2026.12.0
  and newer provide room temperature, humidity, window and condensation risk in
  the core ViCare integration. The normal and reduced setpoint sensors have no
  core replacement. See the README for migration steps. No functional changes.

## [2.2.0] - 2026-11-03

### Added

- An **Open window** binary sensor per room that reports the open-window
  detection of the Smart RoomControl (`rooms.N.sensors.openWindow`). The
  RoomControl detects open windows from a temperature drop at the thermostat and
  lowers the setpoint for a few minutes. Detection phases are often short, and
  values are polled every 5 minutes, so brief phases can be missed. The
  deprecated `rooms.N.sensors.window.openState` feature is ignored.

## [2.1.0] - 2026-11-03

### Added

- Two sensors per controlled room for the heating setpoints configured in the
  ViCare app: **Normal temperature** and **Reduced temperature**
  (`rooms.N.temperature.levels.normal.heating` / `…reduced.heating`). They are
  read from the same API request as the room values, so there are no extra API
  calls. Rooms without temperature levels (such as unused room slots) get no
  setpoint sensors.

Existing entity IDs and unique IDs stay unchanged. A Home Assistant restart is
required.

## [2.0.1] - 2026-10-27

### Fixed

- Setup and re-authentication now ask only for the Client ID. The integration
  registers the public client in Application Credentials with an empty secret,
  bypassing Home Assistant's generic client-secret dialog.
- The setup form shows the required redirect URI and links to the Viessmann
  developer portal; documentation explains the invalid-redirect error.

## [2.0.0] - 2026-10-27

### Changed

- **Breaking:** ViCare Rooms now uses its own OAuth2 authorization with PKCE and
  Home Assistant Application Credentials. The official ViCare integration is no
  longer required; its config entries and tokens are never read.
- Existing 1.x entries request a one-time sign-in with their own credentials.
  Re-authentication retains config entries, gateway and sensor IDs, known rooms
  and room-name options, and verifies access to the existing gateway.
- Tokens are automatically refreshed by Home Assistant. Revoked authorization
  requests re-authentication immediately, even during the API outage grace period.
- Setup is now UI-only; remove the legacy `vicare_rooms:` YAML key.
- Requires Home Assistant 2026.10.0 or newer.

## [1.1.3] - 2026-09-09

### Changed

- Room devices are now created explicitly in `async_setup_entry`, right after the
  "ViCare RoomControl" gateway device, and link to it via `via_device_id`.
  `DeviceInfo(via_device=...)` is deprecated in Home Assistant and stops working
  in 2027.8, because device identifiers are no longer guaranteed to be unique
  across config entries.
- Sensors only carry the `identifiers` of their device; the `display` argument was
  dropped from the entity constructor. Room names still come from
  `room_display_name()`, so names from the options flow and from the Viessmann API
  behave exactly as before.

Nothing changes for users — no entity IDs, unique IDs or device links are
affected. A Home Assistant restart is required, as with any custom integration
update.

## [1.1.2] - 2026-08-12

### Added

- Brand icons bundled inside the integration (`brand/`), for local brand images in
  Home Assistant 2026.3 and later.

### Changed

- Manifest keys sorted so that hassfest validation passes.

## [1.1.1] - 2026-08-12

### Added

- `strings.json` plus validation workflows (hassfest and the HACS action).
- My Home Assistant badges in the README for HACS and the config flow.

### Changed

- Renamed to "ViCare Rooms".

## [1.1.0] - 2026-08-12

Initial release. This version was never tagged.

### Added

- One device per room, each with a temperature and a humidity sensor, below a
  "ViCare RoomControl" hub device.
- Auto-discovery of the Smart RoomControl using the OAuth token of the official
  ViCare integration.
- Options flow for room names — needed because the Viessmann room-name endpoint
  requires a paid API package and otherwise answers with HTTP 402.
- English and German translations.

[1.1.3]: https://github.com/michis0806/ha_vicare_rooms/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/michis0806/ha_vicare_rooms/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/michis0806/ha_vicare_rooms/compare/79ca584...v1.1.1
[1.1.0]: https://github.com/michis0806/ha_vicare_rooms/commit/79ca584

[2.0.0]: https://github.com/michis0806/ha_vicare_rooms/compare/v1.1.3...v2.0.0

[2.0.1]: https://github.com/michis0806/ha_vicare_rooms/compare/v2.0.0...v2.0.1

[2.1.0]: https://github.com/michis0806/ha_vicare_rooms/compare/v2.0.1...v2.1.0

[2.2.0]: https://github.com/michis0806/ha_vicare_rooms/compare/v2.1.0...v2.2.0

[2.2.1]: https://github.com/michis0806/ha_vicare_rooms/compare/v2.2.0...v2.2.1
