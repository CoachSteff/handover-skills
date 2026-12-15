# Changelog

Everything that ships in the skills, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org).
The first tag, `v1.0`, predates semantic versions and stays as it is. Each line ends with its backlog item.

## [Unreleased]

## [1.1.1] - 2026-12-15

### Fixed

- `LICENSE` holds the full official CC BY-SA 4.0 legal text, so GitHub recognises the licence. The copyright line names Steff Vanhaverbeke only (B-002).

## [1.1.0] - 2026-12-15

### Added

- `TRADEMARKS.md`: the content is CC BY-SA 4.0, the CoachSteff name, logos and signature are reserved (B-001).
- `CONTRIBUTING.md`: an example for educational purposes, copy it, no issues or pull requests (B-001).
- README badges, the educational-example notice and a link to the manual (B-001).

### Changed

- GitHub issues and projects are switched off (B-001).

## [1.0] - 2026-06-13

### Added

- The `/handover` skill: at a milestone it captures the session's real state into `PROGRESS.md`, `HANDOVER.md` and a timestamped snapshot, and writes a self-contained startup brief.
- The `/resume` skill: in a fresh session it reads the brief, verifies it against the live files and git, reconciles drift and restates the plan before changing anything.
- `MANUAL.md` and its Dutch version `HANDLEIDING.md`.
- The CC BY-SA 4.0 licence.

[Unreleased]: https://github.com/CoachSteff/handover-skills/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/CoachSteff/handover-skills/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/CoachSteff/handover-skills/compare/v1.0...v1.1.0
[1.0]: https://github.com/CoachSteff/handover-skills/releases/tag/v1.0
