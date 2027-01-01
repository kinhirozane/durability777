# Changelog

## [Unreleased]

### Added

- Added support for displaying durability as a raw value.

### Fixed

- Fixed incompatibility caused by a breaking change in NeoForge's IItemDecorator API.
- Fixed a typo in a localization key.

## [1.1.0] - 2026-11-17

### Added

- Added configurable durability warning colors, disabled by default.
- Added support for the Percentage unit system.
- Added Japanese localization.

### Changed

- Changed the colors of unit system toggle messages to improve readability.
- Changed the unit system key mapping's translation keys and text to better describe its cycling behavior.

### Fixed

- Fixed unit system toggle messages displaying the previous unit system name instead of the new one.
- Fixed a compilation issue caused by some unexpectedly missing annotations.
- Fixed a game startup crash caused by some unexpected changes to mod metadata.
- Fixed key mapping registration for Minecraft 26.3 compatibility.

## [1.0.0] - 2026-11-16

### Added

- Added durability value display above vanilla durability bars.
- Added support for multiple durability unit systems.
