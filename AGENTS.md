# AGENTS.md — `bcomp`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read `../bloodtools/skills/blood-engineering/SKILL.md` (or [bloodtools.bloodpkgs.org/docs/](https://bloodtools.bloodpkgs.org/docs/)) for the full Blood `0.0.28` engineering laws and shipping gate.

## Blood `0.0.28` Hard Laws
- Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files; prevents cold `--release` OOM).
- Keep `provide { std.sys.Host }` strictly in `main.blood` and `test` blocks — never inside exported library functions.
- Run `blood check && blood lint && blood test` (`0` lint findings, `189/189` unit tests) after edits (auto-syncs disk).

## Dogfood Local `bloodtools` (Already on `PATH`)
- `bbrain index --db /tmp/bcomp.bbrain.db --repo . --json` then `bbrain query --db /tmp/bcomp.bbrain.db "<symbol or concept>" --json` for `< 5 ms` navigation (`bbrain` expands `~/` via `$HOME` and auto-creates parent dirs)
- `bcomp run -- blood test` to dogfood compact test/build compression without dropping errors (compresses by default even in non-TTY agent shells; `--raw`/`--verbatim` for raw; `--boundary tool-result` still supported)
- `bcomp pack --repo . --task "<short task>" --json` (supports `.blood`, `.c`, `.h`, `.cpp`, `.vue`, `.bicep`, etc.)
- `bsynth scan --repo . --json` for `< 100 ms` race/lock/crash hazard checks before commit
- `bdiff-live claim-check --files <paths> --repo . --json` when checking parallel worktrees
- `bloodtools doctor` to verify toolchain and installed suite health

## Repo-Specific Notes (`bcomp`)
- Run `./bcomp torture-check --all --json` (`30/30` torture checks) after filter, auditor, pack, hook, or MCP edits.
- Resolve relative paths with `read_cache.absolute_path` (real OS cwd via `std.sys.Fs.resolve(".")`), never `$PWD`: it goes stale when a parent spawns `bcomp` with another cwd.
- The large-log scanner may reuse a negative diagnostic result only for equal-width rows differing in nonzero ASCII digits. If the classifier starts matching specific nonzero digits, update `same_counter_row` and its tests. Never drop error or failure lines during filtering, keep default non-TTY compression (`--raw`/`--verbatim` for raw; `--boundary tool-result` still supported), preserve `bcomp pack` multi-language support (`.c`/`.h`/`.cpp`/`.vue`/`.bicep`), usage error exit `2` (runtime failure stays `1`, `bcomp hook` always exits `0`), `BCOMP_OFF=1` exit-code passthrough, and `0600` redaction on saved raw logs.
- Never touch `logo/` or `LICENSE`. Stay 100% public-repo safe: zero personal local paths, private IPs, client names, or secrets. Use documentation ranges for network fixtures.

`prop_laws_tests.blood` holds the redactors and the bounded capture against laws with random values from `bsafe.prop`. `redact_safe_text` changes nothing on a second pass, so it repeats until the text stays. A capture does not depend on where its chunks are cut, and a cut-off capture never shows a planted secret. No bytes stop a compressor. A failure prints its seed and its smallest text: fix the cause and keep that text as an exact case in the same file. A new secret form gets a line in `plant`. Redact a text as a whole, never line by line, because a private key spans lines. Raise `PACK_CACHE_VERSION` when `redact_safe_text` hides more.

Torture #16 checks domain compression, `run --session` and `pack --slices --json`. Keep session writes after machine-output bypass and skip incomplete captures. Preserve every distinct diagnostic, including unmatched stderr, failed health checks and the CI job that owns each step. Link a saved raw log from the session delta.

Torture #17 checks readable failures: library frames fold into one counted line, no marker hides fewer than three lines, and the raw log path is the last line.

Version `1.8.0`. `cli.blood` holds one flag table per command. The table drives both `--help` and the argument check, so add a new flag there first. `pack` needs `std.tasks.Tasks` for its parallel first index; provide `std.tasks.PoolTasks` and `std.sys.ProcSys` in `main.blood` and tests.

Torture #18 checks large-log redaction, lint paths, failure titles, domain limits, commit attribution, grouped search matches and JSON errors. #19 checks signal forwarding, inherited pipes and multi-read MCP frames. Keep CLI and MCP kinds in `KINDS`. Bash replacements use `updatedToolOutput`. Partial reads have separate cache keys. Ignore durations only in session hashes. Slice JSON omits the text capsule.

Torture #20 checks that pass and skip names yield to failures in shell, pytest, Jest and Vitest logs. Keep the borrowed byte classifier in `diagnostics.blood` ahead of name matching. Never discard an assertion, diff, frame or exit status to meet the ordinary line budget.

Torture #21 checks `ci` and `expand` in `failures.blood`. Assign IDs in first-seen order within a capture. Index only scrubbed byte offsets, preserve line endings and remove the private `.log.idx` with its raw log. Keep CI reruns quoted and display-only. Use `bsafe` and `btelemetry` 0.4.0 and the Blood XML scanner.

Keep the Vitest detail range when a full or short progress title repeats. Stop before `Tests` totals. Require canonical IDs (`F1`, `F2`, …, `D1`, `D2`, …) and `bcomp-*.log` paths without `..` components. Pin both regular files with no-follow opens and compare file identities before reading. Torture #21 also checks AWS assignments in every filter kind and in large captures, plus separate URL and email fields.

Torture #22–#25 (`torture_v170.blood`, `raw_expand.blood`, `domains_v17.blood`, `summarize.blood`) cover `v1.7.0`: exact producer exit codes, `bcomp raw <run-id>`, `bcomp expand F1@<run>` and `D1@<run>` with CRLF-preserving ANSI stripping (`--strip-ansi` default on), first failing assertion + final verdict survival, tiny clean pass-through (`<= 8` lines, `<= 512` bytes, exit `0`, secrets still redacted), Vitest/Jest slowest-test preservation and HTML/DOM dump folding (`expand: D1`), lint delta new vs unchanged summaries, `btest affected --explain` reason grouping, `--project` compact JSON/JSONL projection, `blood lint` advice retention, `--cwd`, `--pulse-secs` stderr-only liveness pulses, non-executable script / wrong-dir hints, SIGINT child process-group forwarding (`own_group: true`, exit `130`), `bcomp summarize`, and accurate CLI `--help`.

Torture #26–#28 (`torture_v180.blood`) cover `compare`, `flake` and `profile`. Keep JUnit failures and errors after properties. Reject incomplete documents and duplicate outcomes. Only a passing test can fix a failure. For `compare --handle`, scrub home paths from all outcome and timing IDs after matching. Let `bsafe.handle` redact secrets and compute the envelope tag. Keep flake runs explicit, bound each concurrent batch and index the entire scrubbed failure as `F1@run`. Check both self and cumulative cost, including recursive stacks. The cold profile check must stay below 50 ms.

Torture #29 (`torture_vitest_dom.blood`, `vitest_dom.blood`) covers assertion-first Vue/Vitest/Testing-Library DOM trimming: surface failing test names, error classes, Expected/Received diffs, and user-code stack frames before folded DOM dumps and library frames, collapse `>= 12`-line HTML DOM dumps into a single `--raw` / `expand: D<k>` marker while preserving `< 12`-line HTML snippets and diffs verbatim, handle multi-failure outputs and `D1`/`D2` expansion, and preserve `--raw`/`--verbatim` output and exit codes untouched.

Torture #30 (`torture_pack_raw.blood`) covers `bcomp pack` secret redaction (`redact_pack_text` across outlines, capsules, slices, JSON, MCP, and `PACK_CACHE_VERSION = 11` binary caches with `ctime_ns` + automatic old-schema invalidation — preserving benign typed parameter annotations, harmless defaults, and quoted `$ENV_VAR`/`${ENV_VAR}` placeholders while redacting non-empty secret defaults, Bicep `param`/`var` typed defaults, Markdown heading secrets, multiline `=` quoted env assignments across 256 KiB chunks, and YAML `|`/`>` block scalars with content-indent termination), truncated-capture split-secret & orphaned-PEM boundary suppression, Jest `--runTestsByPath` reruns on bracketed paths, C/Clang compiler errors and Blood test failures indexed as `F1`/`F2` in `bcomp ci`, Vitest multi-segment ` > ` identity + comma-grouped durations (`1,200ms`) + `expand F1` trailing context + contiguous JSX diff hoisting, CLI conflict and duplicate-boolean exit `2` (`--boundary pipeline --force-compress`, `--boundary pipeline --project`, `--raw`/`--verbatim`/`--exact-context` + `--project`, repeated `--force-compress`/`--raw`/`--json`), capture persistence & indexing on all non-binary `--save-raw-dir` / failing `--force-compress` runs even without shrinking (streams detected as binary within `--max-capture-bytes` pass through byte-for-byte unmodified with zero captures written even under `--force-compress` or `--save-raw-dir`; if a stream emits pure UTF-8 text past `--max-capture-bytes` before a late NUL byte, framing and captures are still suppressed—use `--raw` or `--boundary pipeline` for guaranteed unbounded raw passthrough), and `bcomp run --raw` / `--verbatim` inherited stdin (`wc -c` == 6) plus byte-faithful invalid-UTF-8/NUL passthrough on stdin, stdout, and stderr.
