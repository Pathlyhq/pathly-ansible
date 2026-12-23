# Changelog

All notable changes to this collection are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1](https://github.com/Pathlyhq/pathly-ansible/compare/v0.1.0...v0.1.1) (2026-12-23)


### Documentation

* current offer in the README ([#5](https://github.com/Pathlyhq/pathly-ansible/issues/5)) ([08849be](https://github.com/Pathlyhq/pathly-ansible/commit/08849bef13e9fe334d2706a8fee5cb355c2b724e))
* install from the official GitHub repository ([#4](https://github.com/Pathlyhq/pathly-ansible/issues/4)) ([7986751](https://github.com/Pathlyhq/pathly-ansible/commit/7986751a5325a4bc8b1f399117fa9de6d64e1402))
* Pathly is for any website ([#6](https://github.com/Pathlyhq/pathly-ansible/issues/6)) ([007c6bb](https://github.com/Pathlyhq/pathly-ansible/commit/007c6bb41b4d392838016529b4b96adceb3eda49))
* tracked links to the matching Pathly guides ([1c98dba](https://github.com/Pathlyhq/pathly-ansible/commit/1c98dba10472ab72cafed1e948ac49f5bfec9939))

## [0.1.0] - 2026-09-23

### Added

- Initial release of `pathlyhq.pathly` `0.1.0`.
- Modules: `pathly_scenario`, `pathly_webhook`, `pathly_maintenance_window`,
  `pathly_sla_target`, `pathly_scenario_info`.
- Shared HTTP client with Bearer auth, idempotency keys, and Retry-After handling.
- English and French module documentation.
- Unit tests with 100% branch coverage on `module_utils` and module run logic.
