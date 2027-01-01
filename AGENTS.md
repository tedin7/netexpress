# Agent Instructions

## Software Craft

Software is art. There is beauty and elegance in code.

## Working in `netexpress`

- Package name in `package.blood` is `netex`.
- Preserve `caps: []`, zero `unsafe`, zero FFI, and depend only on Blood's official `xml` package.
- Keep streaming memory proportional to timetable entities rather than raw XML size.
- Before opening a PR, read `JOIN.md`, `docs/ROADMAP.md`, and `llms.txt`, and run:
  ```sh
  blood check --all-errors
  blood lint
  BLOOD_NO_VERDICT_CACHE=1 blood test
  ```
- Inspect exports with `blood map --sig`. One issue per PR, minimal diff.
