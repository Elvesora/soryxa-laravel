# Changelog

## [2.0.0] - 2026-12-26

### Changed

- **Breaking:** API requests go to https://www.elvesora.com. Remove any override with the old address.
- **Breaking:** `Usage::$remaining`, `Usage::$limit` and `usagePercent()` are nullable. The API no longer returns balances, so a missing value is null instead of 0.
