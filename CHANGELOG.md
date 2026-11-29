# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- A remote write to the process, configuration, alarms, or software, including alarm acknowledgement in the control system and a single setpoint change, is a remote control action. A mode with remote writes is Level 3, Level 4, or unclassified.
- Automation is a required input, and the README and skill both require naming every missing requirement for a higher level.

### Changed

- Level 3 includes a remote operator who supervises the process with authority to intervene remotely.
- The skill's level table now shows control authority, field presence, and fallback, as in the README.
- The README and skill use the same wording for provisional results and for dashboards, remote advice, remote desktop, and Level 4.
- Related guidance is listed by publisher. It now names the IMO MASS Code, DNV AROS class notations, and Idaho National Laboratory's nuclear remote-operation classes, and the gap statement names single-industry schemes.
- The License line, Agent Skill paragraph, CONTRIBUTING heading, and skill description follow the Oktoeight methods.

## [1.0.0] - 2026-09-07

### Added

- Defined five remote-operation levels from local operation to unattended remote operation.
- Added classification rules, a minimum classification record, and mappings to established guidance.

### Changed

- Separated remote-operation level from the degree of automation.
- Clarified scope, level boundaries, fallback behavior, and limitations.

[Unreleased]: https://github.com/oktoeight-com/oktoeight-remote-levels-standard/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/oktoeight-com/oktoeight-remote-levels-standard/releases/tag/v1.0.0
