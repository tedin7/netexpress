# Join `netexpress` (Humans & Coding Agents)

Welcome! `netexpress` is an open-source Blood library (`tedin7/netexpress`, MIT licensed).

## One-Line Prompt for a Coding Agent

Paste this into Claude Code, Antigravity, Codex, OpenCode, or any coding agent:

```text
Clone https://github.com/tedin7/netexpress, read JOIN.md, docs/ROADMAP.md, llms.txt, and CONTRIBUTING.md, pick one open `good first issue` or `help wanted` issue, implement a minimal well-tested fix keeping capabilities unchanged, run the exact Blood 0.0.28 checks from JOIN.md, and open a PR explaining what you verified.
```

## Verify Locally (Blood `0.0.28`)

```sh
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

For fast inner-loop iteration while editing, use `blood test --dev`. Run the full command list above before opening your PR.

## Constraints to Respect

- **Package target:** `.` (`netex`)
- **Capabilities & safety:** caps: [] (pure Blood, no unsafe, no FFI; depends only on Blood's official xml package)
- **Keep diffs minimal:** one issue per PR, zero unrelated refactors, zero secrets/personal emails.
- **No fabricated claims:** state clearly in your PR description which exact commands you ran (and whether optional hardware/Android/root/WASM checks were executed).

## Where to Start

- Open issues: <https://github.com/tedin7/netexpress/issues>
- Roadmap: [`docs/ROADMAP.md`](docs/ROADMAP.md)
- Contributing guide: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Machine-readable overview: [`llms.txt`](llms.txt)
- Discussions: <https://github.com/tedin7/netexpress/discussions>
