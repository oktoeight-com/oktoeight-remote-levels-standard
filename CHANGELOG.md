# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-11-29

### Added

- A remote write to the process, configuration, alarms, or software, including alarm acknowledgement in the control system and a single setpoint change, is a remote control action. A remote user who is assigned and approved to make such writes in the operating mode is a remote operator, so the mode is Level 3, Level 4, or unclassified. Version 1.0.0 already excluded these changes from Level 2.
- A notification acknowledged in a separate monitoring tool is not a remote write. A remote user who must respond to it is at Level 2, not Level 1, when the rest of the Level 2 definition is met.
- The classification record's level field allows an unclassified or provisional result.
- Automation is a required input, and the README and skill both require naming every missing requirement for a higher level.

### Changed

- Level 2 includes escalating process notifications to the field operator.
- Level 3 includes a remote operator who is assigned to supervise the process and intervene remotely. Version 1.0.0 did not explicitly address assigned remote intervention.
- The skill's level table now shows control authority, field presence, and fallback, as in the README.
- The README and skill use the same wording for provisional results, dashboards, remote advice, remote desktop, Level 4, the boundary example, and the protection-layer rule.
- Related guidance is listed by publisher. It now names the IMO MASS Code, DNV AROS class notations, and Idaho National Laboratory's nuclear remote-operation classes, and the gap statement is limited to the listed guidance.
- The License line, Agent Skill paragraph, CONTRIBUTING heading, and skill description follow the Oktoeight methods.

## [1.0.0] - 2026-09-07

### Added

- Defined five remote-operation levels from local operation to unattended remote operation.
- Added classification rules, a minimum classification record, and mappings to established guidance.

### Changed

- Separated remote-operation level from the degree of automation.
- Clarified scope, level boundaries, fallback behavior, and limitations.

[Unreleased]: https://github.com/oktoeight-com/oktoeight-remote-levels-standard/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/oktoeight-com/oktoeight-remote-levels-standard/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/oktoeight-com/oktoeight-remote-levels-standard/releases/tag/v1.0.0
