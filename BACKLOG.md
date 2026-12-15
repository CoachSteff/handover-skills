---
title: Backlog — handover-skills
project: handover-skills
next_id: 3
last_groomed: 2026-12-13
---

## Doing

## Ready

## Open

## Blocked

## Done
### B-002 Ship the full CC BY-SA 4.0 legal text as LICENSE  `P3`
- Added: 2026-12-15 · source: Steff, public-repo alignment session 261215-proud-comet
- Done when:
  1. `LICENSE` holds the official CC BY-SA 4.0 legal code, with one copyright line in Steff Vanhaverbeke's name only.
  2. GitHub detects the licence (`gh repo view --json licenseInfo` is no longer "Other").
- Done: 2026-12-15 · evidence: LICENSE replaced with the official text; licence detection checked after the push.
- Released: v1.1.1

### B-001 Align with the go-public standard  `P2`
- Added: 2026-12-13 · source: Steff, rule R27 and the public-repo standard (session 261213-ivory-flint)
- Done when:
  1. The `go-public` skill's scan (secrets in tree and history, client and partner names, names of Steff's other apps, home paths) finds nothing, or what it found is removed.
  2. The licence is checked: CC BY-SA 4.0 stays, in Steff's name; no change.
  3. `TRADEMARKS.md` reserves the CoachSteff name, logos, marks and the "Designed by CoachSteff" signature; bundled third-party code carries its own licence file, checked on its registry.
  4. `CONTRIBUTING.md` and a notice under the README title say: an example for educational purposes, copy and adapt freely, no issues or pull requests; GitHub issues are switched off.
  5. `CHANGELOG.md` follows Keep a Changelog, the manifest carries the version, and a first annotated tag with a GitHub release exists (`release` skill); `AGENTS.md` points to the release process.
- Done: 2026-12-15 · evidence: scan clean in tree and history; CC BY-SA 4.0 kept; TRADEMARKS.md, CONTRIBUTING.md, README top; CHANGELOG.md, v1.0 kept, v1.1.0 release; issues off.
- Released: v1.1.0

## Dropped
