# Changelog

All notable changes to this collection are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1](https://github.com/Pathlyhq/pathly-ansible/compare/v0.1.0...v0.1.1) (2026-12-08)


### Documentation

* tracked links to the matching Pathly guides ([1c98dba](https://github.com/Pathlyhq/pathly-ansible/commit/1c98dba10472ab72cafed1e948ac49f5bfec9939))

## [0.1.0] - 2026-09-23

### Added

- Initial release of `pathlyhq.pathly` `0.1.0`.
- Modules: `pathly_scenario`, `pathly_webhook`, `pathly_maintenance_window`,
  `pathly_sla_target`, `pathly_scenario_info`.
- Shared HTTP client with Bearer auth, idempotency keys, and Retry-After handling.
- English and French module documentation.
- Unit tests with 100% branch coverage on `module_utils` and module run logic.
