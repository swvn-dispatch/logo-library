# Changelog

All notable changes to this project are documented in this file.

## [v0.2.1](https://github.com/swvn-dispatch/logo-library/releases/tag/v0.2.1) - 2026-12-11

### Changed

- Auto Match tries the base channel name when a trailing East, West, or Pacific feed label has no stronger match.

## [v0.2.0](https://github.com/swvn-dispatch/logo-library/releases/tag/v0.2.0) - 2026-11-17

### Added

- Configure ordered prefix, suffix, or regex cleanup rules for channel names before Auto Match. The first matching rule applies; existing prefix settings are preserved.
- Create blank manual mapping rows for skipped and failed channels from the latest Auto Match. Existing mappings are preserved; blank rows block Auto Match until completed or removed.

### Changed

- Improve TV Logos matching across more regions, including local station call signs, generic network fallbacks, and numbered channel names.
- Refresh available choices after catalog updates and refresh settings after bulk mapping or ignore actions.
- Clarify advanced Auto Match settings and show cleanup rules in Auto Match results.

### Fixed

- Include catalog filters in Manual Match results.

## [v0.1.2](https://github.com/swvn-dispatch/logo-library/releases/tag/v0.1.2) - 2026-11-14

### Added

- Prefer catalog paths for Auto Match based on channel-name patterns, with fallback to the normal search when no usable match is found.
- Ignore channels during Auto Match using name patterns, without preventing explicit Manual Match.
- Include the plugin and Dispatcharr versions in action results, including the build timestamp for development versions when available.

### Changed

- Show manual mapping definitions in Manual Match results instead of Auto Match settings. Auto Match results include channel hints and ignore patterns.

## [v0.1.1](https://github.com/swvn-dispatch/logo-library/releases/tag/v0.1.1) - 2026-11-13

### Added

- Schedule Auto Match and catalog refresh independently using hourly intervals or UTC cron expressions. Both schedules are disabled by default.
- Choose a preference for HD logo variants when matching.
- Show candidate logos for ambiguous and below-threshold Auto Match results, including similarity scores for fuzzy matches.

### Changed

- Prefer standard logo variants and allow generic network logos for unmatched stations by default. Both settings can be changed in advanced options.
- Group downloadable Auto Match results into successful, skipped, and failed channels, sorted by channel number. This changes the `channels` field from a list to an object in new reports.

### Fixed

- Prefer HD logos with fewer additional variant attributes when multiple HD variants are available.
- Display automatic assignment group guidance as separate, readable lines.

## [v0.1.0](https://github.com/swvn-dispatch/logo-library/releases/tag/v0.1.0) - 2026-11-12

### Added

- Assign Dispatcharr channel logos from the tv-logos catalog using manual mappings or on-demand automatic matching by channel group.
- Choose a catalog folder and matching strategy for each group, with optional fuzzy matching and controls for replacing existing logos.
- Filter catalog paths to narrow logo choices and automatic matching candidates.
- Exclude individual channels from automatic matching or add skipped and failed channels to the ignore list.
- Configure name prefixes, logo variant preferences, station hints, and fuzzy matching thresholds.
- Review matching results, including skipped and failed channels, and refresh the catalog when new logos are available.
