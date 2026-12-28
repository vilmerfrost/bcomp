# AGENTS.md — `bcomp`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read `../bloodtools/skills/blood-engineering/SKILL.md` (or [bloodtools.bloodpkgs.org/docs/](https://bloodtools.bloodpkgs.org/docs/)) for the full Blood `0.0.25` engineering laws and shipping gate.

## Blood `0.0.25` Hard Laws
- Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files; prevents cold `--release` OOM).
- Keep `provide { std.sys.Host }` strictly in `main.blood` and `test` blocks — never inside exported library functions.
- Run `blood check && blood lint && blood test` (`0` lint findings) after edits (auto-syncs disk).

## Dogfood Local `bloodtools` (Already on `PATH`)
- `bbrain index --db /tmp/bcomp.bbrain.db --repo . --json` then `bbrain query --db /tmp/bcomp.bbrain.db "<symbol or concept>" --json` for `< 5 ms` navigation (`bbrain` expands `~/` via `$HOME` and auto-creates parent dirs)
- `bcomp run -- blood test` to dogfood compact test/build compression without dropping errors (compresses by default even in non-TTY agent shells; `--raw`/`--verbatim` for raw; `--boundary tool-result` still supported)
- `bcomp pack --repo . --task "<short task>" --json` (supports `.blood`, `.c`, `.h`, `.cpp`, `.vue`, `.bicep`, etc.)
- `bsynth scan --repo . --json` for `< 100 ms` race/lock/crash hazard checks before commit
- `bdiff-live claim-check --files <paths> --repo . --json` when checking parallel worktrees
- `bloodtools doctor` to verify toolchain and installed suite health

## Repo-Specific Notes (`bcomp`)
- Run `./bcomp torture-check --all --json` (`16/16` torture checks) after filter, auditor, pack, hook, or MCP edits.
- Resolve relative paths with `read_cache.absolute_path` (real OS cwd via `std.sys.Fs.resolve(".")`), never `$PWD`: it goes stale when a parent spawns `bcomp` with another cwd.
- Never drop error or failure lines during filtering, keep default non-TTY compression (`--raw`/`--verbatim` for raw; `--boundary tool-result` still supported), preserve `bcomp pack` multi-language support (`.c`/`.h`/`.cpp`/`.vue`/`.bicep`), usage error exit `1`, `BCOMP_OFF=1` exit-code passthrough, and `0600` redaction on saved raw logs.
- Never touch `logo/` or `LICENSE`. Stay 100% public-repo safe: zero personal local paths, private IPs, client names, or secrets. Use documentation ranges for network fixtures.

Torture #16 checks domain compression, `run --session` and `pack --slices --json`. Keep session writes after machine-output bypass and skip incomplete captures. Preserve every distinct diagnostic, including unmatched stderr, failed health checks and the CI job that owns each step. Link a saved raw log from the session delta.
