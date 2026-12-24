# Changelog

All notable changes to this project will be documented in this file.

## [1.0.11] - 2026-12-24
### Changed
- Changed `displayName` in `package.json` to `Homebridge WebOS TV` so it displays correctly in Homebridge UI.

## [1.0.10] - 2026-12-24
### Changed
- Updated package description in `package.json` to `Homebridge WebOS TV`.

## [1.0.9] - 2026-10-31
### Changed
- Changed `engines.node` in `package.json` to `>=18.20.4` to support current and future Node.js versions without needing manual updates.

## [1.0.8] - 2026-09-20
### Added
- Implemented HomeKit's official `Characteristic.DisplayOrder` (TLV8) on `Service.Television` so that the Apple Home app on iOS strictly presents input sources in the exact custom order configured by the user.
- Added automatic dynamic updates to `DisplayOrder` whenever input sources are configured, added, or removed.

## [1.0.7] - 2026-09-20
### Fixed
- Statically configured app inputs (e.g., YouTube, Netflix) in `config.inputs` are now automatically marked as visible/shown in Apple HomeKit by default.

## [1.0.6] - 2026-09-20
### Added
- Inputs defined in configuration (`config.inputs`) are now strictly ordered first in Apple HomeKit according to the user's defined order.
- Updated `README.md` header to `webOS TV`.

## [1.0.5] - 2026-09-20
### Fixed
- Fixed `undefined` label appearing above Advanced settings in Homebridge UI configuration schema.
- Changed plugin display name header from `webOS TV Ergin` to `webOS TV`.
- Improved input source naming so statically configured inputs override cached input names.
- Added descriptions and placeholders for `inputs` configuration fields (`appId` and `name`).

## [1.0.4] - 2026-07-26
### Fixed
- Updated `AccessoryInformation` service in place instead of removing and re-adding it, preventing published external accessories from breaking HomeKit pairing.
- Fixed a typo in `tvFirmwareVer` variable reference inside `updateInformationService`.

## [1.0.3] - 2026-07-25
### Fixed
- Fixed HomeKit "This accessory is not responding" bug by resolving invalid `ActiveIdentifier` fallback (bug where input identifier `0` evaluated to falsy `999999`).

## [1.0.2] - 2026-07-22
### Fixed
- Fixed external accessory bridge name displaying as `Unknown` in Homebridge UI by setting proper default model and device name fallback.

## [1.0.1] - 2026-07-22
### Changed
- Improved input source visibility and static naming.

## [1.0.0] - 2026-07-22
### Added
- Initial release as a fork of `homebridge-webos-tv`.
- Added support for statically defining inputs in configuration (`config.inputs`), giving feature parity with `homebridge-yamaha-avr` input handling.
