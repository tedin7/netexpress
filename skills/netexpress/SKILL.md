---
name: netexpress
description: Pure-Blood streaming NeTEx to GTFS timetable converter (package `netex`, `caps: []`, zero unsafe, zero FFI). Parses 595 MB SNCF XML zip in 2.0 s and 92 MB RAM. Use when converting European transit timetables or contributing to tedin7/netexpress.
---

# netexpress

Streaming NeTEx → GTFS timetable engine written in pure Blood (`package: netex`, `caps: []`).

## Install

```sh
blood pkg add github:tedin7/netexpress@v0.1.0 --name netex
```

## Streaming API

Inspect signatures anytime with `blood map --sig`.

```blood
let reader = netex.Reader.new()
reader.push(chunk)?
let timetable = netex.Reader.finish(move reader)?
let feed = timetable.feed(netex.GtfsOptions { modes: ["rail"] })?
```

Key exports:
- `src/reader.blood`: `Kind`, `Error`, `Reader`, `Reader.new`, `Reader.push`, `Reader.next_file`, `Reader.finish`
- `src/timetable.blood`: `Operator`, `Line`, `Stop`, `Point`, `Pattern`, `Call`, `Journey`, `Days`, `Timetable`, `points_of`, `calls_of`, `mode_of`, `days_of`
- `src/gtfs.blood`: `GtfsOptions`, `Reason`, `Skipped`, `GtfsError`, `Feed`, `Timetable.feed`, `Feed.next`
- `src/days.blood`: `Date`, `Date.from_day`, `Date.to_day`, `weekday`

## CLI (`cmd/`)

```sh
blood build netex2gtfs.main -o netex2gtfs
./netex2gtfs --mode rail timetable.xml.gz gtfs/
./netex2gtfs line-files.zip stations.zip gtfs/
```

## Verify

```sh
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

Invariant: keep `caps: []`, zero `unsafe`, zero FFI; only depend on Blood's official `xml` package.
