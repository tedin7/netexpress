# Roadmap — `netexpress`

> Streaming pure-Blood NeTEx public transport timetable reader and GTFS exporter (plus netex2gtfs CLI).

## What It Does Today

- Verified trip-by-trip against real December 2026 feeds: Italy (Trenitalia, Italo, Trenord — 18,908 trips, 0 diff), Norway (Flytoget, Go-Ahead, SJ, Vy — 31,958 trips, 0 diff), France (SNCF — 48,616 trips).
- Processes 595 MB SNCF XML zip in ~2.0 s / 92 MB peak RAM on one thread.
- Strict reference validation and explicit `feed.skipped` reporting.

**Capabilities & safety:** caps: [] (pure Blood, no unsafe, no FFI; depends only on Blood's official xml package)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `src/reader.blood` | Chunked streaming NeTEx XML reader (`Reader.new()`, `push`, `next_file`, `finish`). |
| `src/timetable.blood` | Compact indexed timetable model (`journeys`, `patterns`, `points_of`, `calls_of`, `days_of`). |
| `src/days.blood` | Calendar evaluators for `UicOperatingPeriod` day bits, weekday periods, single dates with exceptions, and dated journeys. |
| `src/link.blood` | Cross-reference verification across split publisher files (missing pattern / missing stop checks). |
| `src/gtfs.blood` | Streaming GTFS writer emitting `agency.txt`, `routes.txt`, `stops.txt`, `trips.txt`, `stop_times.txt`, and skipping unrepresentable journeys with reasons. |
| `src/build.blood / src/ids.blood / src/tags.blood` | Element builders, ID interning tables, and NeTEx tag definitions. |
| `cmd/` | CLI converter `netex2gtfs` supporting `.xml`, `.xml.gz`, and `.zip` inputs. |

## How We're Expanding It

### Broader European NeTEx Profiles

- Add anonymized golden fixtures and fixes for additional national profiles (Germany, Switzerland, Netherlands, Spain, UK TransXChange/NeTEx dialects).
- Support additional day-property types (public holidays / seasonal overlays) where feasible.

### Richer GTFS Output

- Optional extraction of headsigns, transfers, notes, and route shapes (`shapes.txt`) when present in source feeds.

### Streaming ZIP & Hardening

- Stream `.zip` inputs directly in `cmd/` instead of buffering the archive in memory.
- Optional hardened hash table mode for untrusted external XML feeds.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/netexpress/issues) or start a thread in [Discussions](https://github.com/tedin7/netexpress/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
