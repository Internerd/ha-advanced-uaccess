# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.3.1] - 2026-12-25

### Fixed

- The tag `v0.3.0` pointed to the code of 0.2.1, so installing 0.3.0 did not deliver its changes. 0.3.1 contains everything listed under 0.3.0, including the **breaking** change from `incoming` to `ring` on the event entity **Call**.

## [0.3.0] - 2026-12-04

### Changed

- **Breaking:** The event entity **Call** fires `ring` instead of `incoming` for a new call. Home Assistant requires doorbell event entities to offer the standard type `ring`; without it, it logs a warning, and from Home Assistant 2027.4 it stops working. Automations that trigger on the event entity with `incoming` must use `ring`. The Home Assistant event `advanced_uaccess_call`, the `status` attribute and the "Last call" sensor still use `incoming`.

### Fixed

- Intercom devices are registered with `async_get_or_create_from_info` on Home Assistant versions that have it. Unpacking a `DeviceInfo` into `async_get_or_create` is deprecated since Home Assistant 2026.12 and stops working in 2027.12. Room and doorbell-call devices no longer unpack a `DeviceInfo` either.
- Devices of rooms that no longer exist are removed with `async_remove_device`. `async_update_device(remove_config_entry_id=...)` is deprecated and stops working in Home Assistant 2027.8.

## [0.2.1] - 2026-10-17

### Fixed

- The "Last call" sensor looks up the doorbell-call device with `async_get_device_by_identifier` on Home Assistant versions that have it. `async_get_device` is deprecated and will be removed in Home Assistant 2027.8.

## [0.2.0] - 2026-10-17

### Added

- Call tracking: which room (or the doorbell direct call) was rung and how the call ended.
  - Event entity **Call** per room and per doorbell call, with the event types `incoming`, `accepted`, `rejected`, `missed`, `canceled` and `ended`.
  - Sensor **Last call** per intercom: its state is the room that was rung last. The attributes hold the status, the start and end time, and who answered.
  - Home Assistant event `advanced_uaccess_call` with the same data, for automations.
  - Source: the Access ring history (system log, topic `rings`). The Access notification WebSocket triggers an immediate read, and the history is also read every 15 s. A Home Assistant restart does not replay old calls.
  - New option **Track calls** (on by default).

## [0.1.2] - 2026-10-17

### Fixed

- Room and doorbell-call devices link to their intercom with `via_device_id` on Home Assistant versions that support it. `via_device` is deprecated and will be removed in Home Assistant 2027.8. Older versions keep using `via_device`.
- The integration no longer closes the Home Assistant HTTP session itself, which logged a warning. Home Assistant detaches the session when the entry is unloaded.
- Phone numbers are shown without the trunk 0 after the country code, e.g. `+49 176 …` instead of `+49 0176 …`.
- Diagnostics: the number of phone numbers is no longer redacted by mistake.

## [0.1.1] - 2026-10-17

### Fixed

- CI: the HACS validation is skipped while the repository is private, because the HACS action can only check public repositories. hassfest, ruff and pytest still run on every push.

## [0.1.0] - 2026-10-17

### Added

- First release.
- Local connection to the UniFi OS console with a local account, plus reauth and reconfigure.
- Switch per room × receiver (viewer, chime, user, phone number) and for the doorbell direct call.
- Sensors for the number of receivers per room and the number of rooms per intercom.
- Services `add_receiver`, `remove_receiver`, `create_room`, `delete_room`, `set_schedule` and `clear_schedule`.
- Backup and restore of private receiver schedules.
- Options for the polling interval, schedule restore and the users offered as receivers.
- Diagnostics with redaction.
- English and German translations.

[0.3.1]: https://github.com/internerd/ha-advanced-uaccess/compare/v0.2.1...v0.3.1
[0.3.0]: https://github.com/internerd/ha-advanced-uaccess/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/internerd/ha-advanced-uaccess/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/internerd/ha-advanced-uaccess/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/internerd/ha-advanced-uaccess/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/internerd/ha-advanced-uaccess/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/internerd/ha-advanced-uaccess/releases/tag/v0.1.0
