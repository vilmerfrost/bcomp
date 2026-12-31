# CLAUDE.md — `bcomp`

1. **Rule #1 (`blood guide` first):** Run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi`, and `blood guide list` BEFORE writing Blood code. Never guess Rust or Zig syntax.
2. **Read repo conventions:** Follow [AGENTS.md](AGENTS.md) and `../bloodtools/skills/blood-engineering/SKILL.md`.
3. **Dogfood local `bloodtools` on `PATH`:** Actively use `bbrain`, `bcomp run -- ...` (compresses by default even in non-TTY shells; `--raw`/`--verbatim` for raw; `--boundary tool-result` still supported), `bcomp pack` (`.c`/`.h`/`.cpp`/`.vue`/`.bicep` supported), `bsynth scan --repo . --json`, `bdiff-live`, and `bloodtools doctor` during development.
4. **Blood `0.0.28` laws:** Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files); keep `provide { std.sys.Host }` in `main.blood` and tests only.
5. **Shipping gate:** Pass `blood check && blood lint && blood test` (`0` lint findings) and `./bcomp torture-check --all --json` (`30/30`). Zero PII/private paths; never touch `logo/` or `LICENSE`.

Torture #16 checks domain compression, `run --session` and `pack --slices --json`. Keep session writes after machine-output bypass and skip incomplete captures. Preserve every distinct diagnostic, including unmatched stderr, failed health checks and the CI job that owns each step. Link a saved raw log from the session delta.

Torture #17 checks readable failures: library frames fold into one counted line, no marker hides fewer than three lines, and the raw log path is the last line. Usage errors exit `2`; `cli.blood` holds the flag tables behind `--help` and the argument check (version `1.8.0`).

Torture #18 checks large-log redaction, lint paths, failure titles, domain limits, commit attribution, grouped search matches and JSON errors. #19 checks signal forwarding, inherited pipes and multi-read MCP frames. Keep CLI and MCP kinds in `KINDS`. Bash replacements use `updatedToolOutput`. Partial reads have separate cache keys. Ignore durations only in session hashes. Slice JSON omits the text capsule.

Torture #20 checks that pass and skip names yield to failures in shell, pytest, Jest and Vitest logs. Keep the borrowed byte classifier in `diagnostics.blood` ahead of name matching. Never discard an assertion, diff, frame or exit status to meet the ordinary line budget.

Torture #21 checks `ci` and `expand` in `failures.blood`. Assign IDs in first-seen order within a capture. Index only scrubbed byte offsets, preserve line endings and remove the private `.log.idx` with its raw log. Keep CI reruns quoted and display-only. Use `bsafe` and `btelemetry` 0.4.0 and the Blood XML scanner.

Keep the Vitest detail range when a full or short progress title repeats. Stop before `Tests` totals. Require canonical IDs (`F1`, `F2`, …, `D1`, `D2`, …) and `bcomp-*.log` paths without `..` components. Pin both regular files with no-follow opens and compare file identities before reading. Torture #21 also checks AWS assignments in every filter kind and in large captures, plus separate URL and email fields.

Torture #22–#25 (`torture_v170.blood`) cover `v1.7.0`: exact exit codes, `bcomp raw <run-id>`, `bcomp expand F1@<run>` / `D1@<run>` with CRLF-safe ANSI stripping, first failing assertion + final verdict survival, tiny clean pass-through with redaction, Vitest/Jest slowest tests + DOM folding, lint delta, `btest affected` reason grouping, `--project` JSON projection, `blood lint` advice retention, `--cwd`, `--pulse-secs` stderr pulses, spawn/dir hints, SIGINT child process-group forwarding, `bcomp summarize`, and `--help` accuracy.

Torture #26–#28 (`torture_v180.blood`) cover `compare`, `flake` and `profile`. Keep JUnit failures and errors after properties. Reject incomplete documents and duplicate outcomes. Only a passing test can fix a failure. For `compare --handle`, scrub home paths from all outcome and timing IDs after matching. Let `bsafe.handle` redact secrets and compute the envelope tag. Keep flake runs explicit, bound each concurrent batch and index the entire scrubbed failure as `F1@run`. Check both self and cumulative cost, including recursive stacks. The cold profile check must stay below 50 ms.

Torture #29 (`torture_vitest_dom.blood`) covers assertion-first Vue/Vitest/Testing-Library DOM trimming, `D1`/`D2` expansion, unified diff hunk boundaries, and `--raw` parity. Torture #30 (`torture_pack_raw.blood`) covers `bcomp pack` secret redaction across outlines/capsules/slices/JSON/cache and `bcomp run --raw`/`--verbatim` piped stdin plus invalid-UTF-8/NUL byte-faithful passthrough.
