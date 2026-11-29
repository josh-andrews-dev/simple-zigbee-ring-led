# simple-zigbee-ring-led

Owner: Personal. Zigbee router firmware for a 16-LED WS2812B/SK6812 ring on a Seeed XIAO ESP32-C6; two devices in the house run it ("Minecraft Light", "Minecraft Lamp" in Home Assistant). Public repo.

Tracker: this repo's GitHub Issues.

## Standards debt (review, 2026-10-09)

This repo predates Josh's personal project standard and was deliberately left as built: the
firmware or tool it holds is in use, and it is not worth reworking for hygiene alone (Josh,
2026-10-09). **Before making any functional change here, bring the repo up to the standard
first, in its own PR, and tell Josh that is what you are doing.** The standard is the owner's
standards. What this repo is missing today:

- `Makefile` targets wrapping `arduino-cli` (`build`, `flash`, `monitor`); it has only `private-check`.
- A GitHub-hosted workflow (C3) that compiles the sketch on every PR.
- A `vX.Y.Z` tag with release notes for each build flashed to a device (none exist; two
  devices in the house run an unknown build).

License: GPL-3.0-only (`COPYING`, decided 2026-11-29; see `docs/decisions.md`). New source files
get a `SPDX-License-Identifier: GPL-3.0-only` header; files copied unchanged from repo-standard do not.

Outside contributors: changes reach `main` only by a squash-merged pull request; the repo's
ruleset requires the pull request and its merge settings allow only squash.
