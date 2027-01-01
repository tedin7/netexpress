# Changelog

All notable changes to `netexpress` (package `netex`) are documented in this file.

## [Unreleased]

- Add GitHub Pages showcase (`index.html`, `.nojekyll`, `site/headline.png`, `site/share.png`, `site/demo.mp4`).
- Add `skills/netexpress/SKILL.md`, `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.

## [0.1.0]

- Streaming pure-Blood NeTEx → GTFS reader/writer (`caps: []`, zero `unsafe`, zero FFI).
- Verified trip-by-trip against Italy (Trenitalia, Italo, Trenord: 18,908 trips, 0 diff), Norway (31,958 trips, 0 diff), and France (SNCF 595 MB zip in 2.0 s / 92 MB RAM, 48,616 trips, 0 diff).
- Includes `netex2gtfs` CLI under `cmd/`.
