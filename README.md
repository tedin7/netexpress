# blood-netex

Reads [NeTEx](https://netex-cen.eu) timetables, the European standard for public transport data, in pure [Blood](https://github.com/anomalyco/blood), and writes them as [GTFS](https://gtfs.org).

It reads the file a chunk at a time, so memory follows the timetable and not the size of the XML. No `unsafe`, no FFI, `caps: []`. The only dependency is Blood's own `xml`.

## Install

```sh
blood pkg add github:tedin7/blood-netex@v0.1.0 --name netex
```

## Use

```blood
let reader = netex.Reader.new()
reader.push(chunk)?                             // as many times as you like, cut anywhere
let timetable = netex.Reader.finish(move reader)?

for journey in timetable.journeys {
    let points = timetable.points_of(timetable.patterns[journey.pattern.to_u64()])   // the stops, in order
    let calls = timetable.calls_of(journey)     // one arrival and departure for each point
    let days = timetable.days_of(journey)       // the days it runs
}

let feed = netex.gtfs(timetable, netex.GtfsOptions { modes: ["rail"] })?
for f in feed.files { save(f.name, f.text) }    // agency.txt, stops.txt, trips.txt...
```

`finish` checks every reference: a journey that names a missing pattern, or a pattern that names a missing stop, is an error. A single journey that GTFS cannot hold (no running day, a stop without a time, times that go back) is left out and listed in `feed.skipped` with the reason.

## Command line

`cmd` holds a small converter:

```sh
blood build netex2gtfs.main -o netex2gtfs
./netex2gtfs --mode rail timetable.xml.gz gtfs/
```

`--timezone` and `--url` fill in what GTFS requires and some files leave out. Zip the folder to get a feed.

## Tested on

The national files of Trenitalia, Italo and Trenord from the Italian National Access Point (December 2026), against an independent TypeScript parser used in production: 18,908 rail trips, 229,866 stop times, and every running day, name and coordinate were the same.

| File | XML | Time | Peak memory |
|---|---|---|---|
| Trenitalia | 324 MB | 1.7 s | 169 MB |
| Trenord | 34 MB | 0.15 s | 22 MB |
| Italo | 12 MB | 0.06 s | 12 MB |

From gzip to GTFS files, one thread, on a shared server.

## Limits

- The European Passenger Information Profile (EPIP) only, with `UicOperatingPeriod` calendars. Calendars made of single dates or weekday rules, as in the Nordic profile, fail with `Unsupported`.
- It has not been tried on files from other countries. Reports are welcome.
- It reads operators, lines, stops, patterns, journeys and calendars. Fares, shapes, transfers, platforms and notes are skipped.
- Files are expected from a publisher you know: ids are kept in an unseeded map.
- It does not validate against the NeTEx schema.

## Development

```sh
blood check --all-errors && blood lint && blood test
```

Independent project, not part of Blood or of NeTEx. Written with an AI assistant (Claude). MIT licence.
