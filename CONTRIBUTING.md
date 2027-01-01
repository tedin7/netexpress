# Contributing to `netexpress`

Thanks for contributing to `netexpress`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `src/reader.blood` | Chunked streaming NeTEx XML reader (`Reader.new()`, `push`, `next_file`, `finish`). |
| `src/timetable.blood` | Compact indexed timetable model (`journeys`, `patterns`, `points_of`, `calls_of`, `days_of`). |
| `src/days.blood` | Calendar evaluators for `UicOperatingPeriod` day bits, weekday periods, single dates with exceptions, and dated journeys. |
| `src/link.blood` | Cross-reference verification across split publisher files (missing pattern / missing stop checks). |
| `src/gtfs.blood` | Streaming GTFS writer emitting `agency.txt`, `routes.txt`, `stops.txt`, `trips.txt`, `stop_times.txt`, and skipping unrepresentable journeys with reasons. |
| `src/build.blood / src/ids.blood / src/tags.blood` | Element builders, ID interning tables, and NeTEx tag definitions. |
| `cmd/` | CLI converter `netex2gtfs` supporting `.xml`, `.xml.gz`, and `.zip` inputs. |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Guidelines

1. **Preserve capability boundaries:** caps: [] (pure Blood, no unsafe, no FFI; depends only on Blood's official xml package). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
