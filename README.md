<div align="center">
  <a href="https://tedin7.github.io/netexpress/">
    <img src="site/headline.png" alt="netexpress — European rail NeTEx to GTFS engine in pure Blood" width="800">
  </a>

  <p><strong>595 MB NeTEx. 2.0 seconds. 92 MB.</strong></p>

  <p>Streaming European NeTEx rail timetable reader and GTFS writer in pure Blood (<code>caps: []</code>, zero <code>unsafe</code>, zero FFI).</p>

  <p>
    <a href="https://tedin7.github.io/netexpress/"><strong>Live Site</strong></a> ·
    <a href="docs/ROADMAP.md">Roadmap</a> ·
    <a href="JOIN.md">Join with an agent</a> ·
    <a href="CONTRIBUTING.md">Contributing</a> ·
    <a href="skills/netexpress/SKILL.md">Skill</a> ·
    <a href="SECURITY.md">Security</a> ·
    <a href="CHANGELOG.md">Changelog</a> ·
    <a href="llms.txt">llms.txt</a>
  </p>

  <p>
    <a href="https://github.com/tedin7/netexpress/actions/workflows/ci.yml"><img src="https://github.com/tedin7/netexpress/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
    <a href="https://bloodpkg.org/pkg/tedin7/netexpress/"><img src="https://bloodpkg.org/badge/tedin7/netexpress.svg" alt="BloodPkg"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
    <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/blood-0.0.28-e3142b.svg" alt="Blood"></a>
  </p>

  <p>
    <a href="https://tedin7.github.io/netexpress/"><picture><source srcset="site/demo.webp" type="image/webp"><img src="site/headline.png" width="800" alt="netexpress animated railway departure board showing 595 MB SNCF NeTEx XML streaming in 2.0s and 92 MB RAM"></picture></a>
  </p>
</div>

> [!WARNING]
> **Pre-alpha toolchain.** `netexpress` (`netex`) is built on [Blood `0.0.28`](https://github.com/anomalyco/blood) (pre-alpha). Independent open-source project, not part of Blood or of NeTEx. Written with an AI assistant (Claude).

Reads [NeTEx](https://netex-cen.eu) timetables, the European standard for public transport data, in pure [Blood](https://github.com/anomalyco/blood), and writes them as [GTFS](https://gtfs.org).

It reads files a chunk at a time and writes the feed a piece at a time, so memory follows the timetable and not the size of the XML. No `unsafe`, no FFI, `caps: []`. The only dependency is Blood's own `xml`.

## How It Works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="site/flow-dark.svg">
    <img src="site/flow-light.svg" width="800" alt="netexpress architecture flow: 595 MB NeTEx XML zip into single-thread streaming parser into exact GTFS trips and stops">
  </picture>
</p>

## You need | You write

| You need | You write |
|---|---|
| Stream XML chunks | `let reader = netex.Reader.new(); reader.push(chunk)?` |
| Split multi-file timetables | `reader.next_file()?` |
| Finalize &amp; validate refs | `let timetable = netex.Reader.finish(move reader)?` |
| Write GTFS feed tables | `let feed = timetable.feed(netex.GtfsOptions { modes: ["rail"] })?` |
| CLI conversion | `./netex2gtfs --mode rail timetable.xml.gz gtfs/` |

### Agent Skill & Help Build It

```sh
npx skills add tedin7/netexpress
```

```text
Clone https://github.com/tedin7/netexpress, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open good first issue, keep caps: [], run blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test, and open a PR.
```

## Install

```sh
blood pkg add github:tedin7/netexpress@v0.1.0 --name netex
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

let feed = timetable.feed(netex.GtfsOptions { modes: ["rail"] })?
let piece = std.bytes.Bytes.new()
loop {
    piece.clear()
    let .Some(name) = feed.next(timetable, mut piece) else { break }
    append(name, piece)                         // agency.txt, routes.txt, stops.txt, trips.txt...
}
```

Some publishers split a timetable: a file for each line, one for what they share, one for the stations. Call `reader.next_file()` between them.

`finish` checks every reference: a journey that names a missing pattern, or a pattern that names a missing stop, is an error. A single journey that GTFS cannot hold (no running day, cancelled, a stop without a time or a position, times that go back) is left out and listed in `feed.skipped` with the reason.

## Command line

`cmd` holds a small converter:

```sh
blood build netex2gtfs.main -o netex2gtfs
./netex2gtfs --mode rail timetable.xml.gz gtfs/
./netex2gtfs line-files.zip stations.zip gtfs/
```

`--timezone`, `--url` and `--agency` fill in what GTFS requires and some files leave out. Zip the folder to get a feed. A `.zip` input is held in memory while it is read, `.xml` and `.xml.gz` are not.

## Benchmarks & Tested Feeds

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="site/bench-dark.svg">
    <img src="site/bench-light.svg" width="800" alt="netexpress benchmark chart comparing raw XML size against peak RAM and parse time for SNCF, Trenitalia, Trenord, and Italo">
  </picture>
</p>

Real files of December 2026, compared trip by trip:

| Country | Files | Compared with | Result |
|---|---|---|---|
| Italy | Trenitalia, Italo, Trenord | an independent TypeScript parser used in production | 18,908 trips, no difference |
| Norway | Flytoget, Go-Ahead, SJ, Vy, Vy Buss | the operators' official GTFS | 31,958 trips on 185,419 running days, no difference in days, times or positions |
| France | SNCF | the XML, read by a second small parser | 48,616 trips, no difference in days or times; the 258 left out are marked as cancelled |

SNCF's own GTFS is a separate publication: 99.8% of its train runs match these.

| File | XML | Time | Peak memory |
|---|---|---|---|
| SNCF (zip) | 595 MB | 2.0 s | 92 MB |
| Trenitalia | 324 MB | 1.0 s | 27 MB |
| Trenord | 34 MB | 0.12 s | 7 MB |
| Italo | 12 MB | 0.04 s | 5 MB |

From compressed file to GTFS files, one thread, on a shared server.

## Limitations

- Calendars can be day bits (`UicOperatingPeriod`), weekdays in a period, single dates with exceptions, or dated journeys. Other day properties, such as holidays or seasons, are ignored.
- Files from other countries may do things these do not. Reports are welcome.
- It reads operators, lines, stops, patterns, journeys and calendars. Fares, shapes, transfers, headsigns and notes are skipped.
- Files are expected from a publisher you know: the id tables are not hardened against crafted collisions.
- It does not validate against the NeTEx XSD schema.
- In `netex2gtfs`, `.zip` inputs are held in memory while read (`.xml` and `.xml.gz` are streamed).
- **When to use an alternative:** Choose a full NeTEx suite or established converter (e.g., [NeTEx-Validator](https://github.com/NeTEx-CEN/NeTEx) or operator-specific ETL pipelines) when you need XSD schema validation, fares/shapes/transfers/headsigns, holiday/season calendar rules, or hardening against untrusted XML inputs.

## Development

```sh
blood check --all-errors && blood lint && blood test
```

## Docs & License

[Roadmap](docs/ROADMAP.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) · [MIT License](LICENSE)
