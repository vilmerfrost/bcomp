<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bcomp" height="56">
</picture>

bcomp profiles and compiles context windows for AI coding agents in a single native [Blood](https://blood-lang.org) binary, without forking any IDE, CLI, or harness. It audits where agent tokens actually burn, compresses noisy tool outputs with zero dropped errors, packs hard-budgeted task capsules, and injects rules just-in-time while keeping prompt-cache prefixes intact.

## What it does

| Command | What you get |
|---|---|
| `bcomp run -- <cmd>` | Runs a command (optionally with `--cwd DIR`, `--pulse-secs N`, `--project FIELDS`) and prints compressed output. Tiny clean outputs (`<= 8` lines, `<= 512` bytes, exit `0`) pass through without framing noise while still redacting secrets. |
| `bcomp filter` | Compresses test, git, build, JSON (or `--project FIELDS`), lint, affected, snapshot, search and MCP output from stdin or a file. Plain pipes pass through verbatim unless you add `--boundary tool-result`. |
| `bcomp ci [FILE or -] [--json]` | Extracts distinct failures and local reruns from a CI log. Defaults to stdin. |
| `bcomp expand F1[@run] [--raw-log FILE]` | Prints the scrubbed bytes for a failure (`F1`, `F1@run`) or folded DOM dump (`D1@run`) with ANSI stripping on by default, without rerunning anything. |
| `bcomp raw [RUN_ID\|FILE]` | Prints the full scrubbed raw log for a run ID, session ID, `latest`, or pinned `bcomp-*.log` path. |
| `bcomp summarize` | Formats parallel gate results (`--gate NAME:EXIT[:FILE]`, log files, or stdin JSON/JSONL) with PASS/FAIL verdicts and first failing assertions. |
| `bcomp compare BASELINE CANDIDATE` | Compare JUnit XML and Vitest JSON or verbose text reports. |
| `bcomp flake --runs N -- COMMAND` | Reproduce an intermittent failure and save each failed attempt for expansion. |
| `bcomp profile FILE` | Rank CPU hotspots from collapsed stacks, cProfile, pprof or Blood output. |
| `bcomp pack --task "..."` | Packs the files, callers, tests and commits a task needs into a hard token budget (4,000 by default). |
| `bcomp rules match` | Prints only the rules that match the file or command at hand. |
| `bcomp read-check` | Tells an agent when a file it already read has not changed. |
| `bcomp audit`, `bcomp bench` | Show where the tokens in your local transcripts went. Read-only. |
| `bcomp hook`, `bcomp mcp` | Plug the same features into Claude Code hooks or any MCP client. |

Every command has its own `--help` with an example you can copy, for example `bcomp run --help`.

`bcomp run` stays out of the way when it should:

- Pack ranking adds 125 points for two distinct exact basename tokens or 250 for three or more, before test and documentation penalties. Directory and extension matches do not count toward this bonus.
- **Machine output & binary safety.** Within the capture limit, stdout passes through verbatim for a JSON object or array, NDJSON (two or more nonblank object or array lines), or when the command has `--json` or `--porcelain`; `--force-compress` turns off these text bypasses. Streams detected as binary (NUL byte) within the capture buffer immediately flush and switch to direct unbuffered byte-for-byte passthrough with zero truncation, zero framing, and zero captures written, even under `--force-compress` or `--save-raw-dir`. If a stream emits pure UTF-8 text past `--max-capture-bytes` and only emits a late NUL byte afterwards, `bcomp` still suppresses `[bcomp:]` framing and writes zero captures, though middle bytes beyond the buffer were already discarded—use `--raw` or `--boundary pipeline` for guaranteed unbounded raw passthrough.
- **Memory is capped.** Each stream keeps at most 32 MiB in RAM. Set `--max-capture-bytes N` to change it. The head and tail are kept and the command still runs to the end.
- **Tiny pass-through.** Clean exit `0` outputs with `<= 8` lines and `<= 512` bytes pass straight through without `[bcomp: ...]` framing noise while still redacting secrets. `--force-compress` disables this bypass.
- **Interruptions & live pulses.** During capture, `run` puts the child in its own process group, emits quiet stderr liveness pulses every `--pulse-secs` seconds (default `15`, `0` disables; never polluting stdout), forwards SIGINT or SIGTERM to the entire child process group, flushes partial output and exits with `130` or `143`. Once the child exits, `run` closes inherited pipes after 200 ms of silence. Redirect background jobs to a file if they need to keep writing.
- **Working directory & hints.** Pass `--cwd DIR` to run in another folder without `cd ... &&`. Non-executable scripts (for example `.py` files exiting `126`) and missing project files print actionable hints (`python3 <file>`, `--cwd <dir>`).
- **A read-only `TMPDIR` is fine.** The raw log is skipped, with no extra noise, and the exit code is unchanged. Where raw logs can be saved, secrets are redacted and the file mode is `0600`.
- **`BCOMP_OFF=1`** passes the wrapped command through untouched.

`./bcomp torture-check --all` runs 30 adversarial checks (`180/180` unit tests via `blood test`) on these promises.

## Compare reports, reproduce failures and find hotspots

```sh
bcomp compare before.xml after.json --json
bcomp compare baseline.json candidate.json --strict-slowdown --handle
bcomp flake --runs 12 --parallel 3 --until-fail --cwd app --json -- npm test
bcomp profile stacks.folded --top 10
bcomp profile - --format pprof-text --json < cpu.txt
```

**Compare** detects each file separately. Use `--format junit` or `--format vitest` to force a parser. JUnit uses `classname::name` when a class is present. Vitest uses `fullName`, or ancestor titles and the test title. Verbose text needs individual test rows. Paths, whitespace and hierarchy separators are normalized. Ambiguous duplicate IDs, malformed documents and unaccounted failures exit 2. Each JUnit suite must account for its declared test and failure counts.

JSON lists `new_failures`, `fixed`, `persisting_failures`, `new_skips`, `added_tests` and `removed_tests`. A skipped or removed failure does not count as fixed. `regressions` and `improvements` rank changes by size in milliseconds for tests timed in both reports. New failures exit 1. `--strict-slowdown` also exits 1 on any increase. `--handle` wraps the report in a bsafe diff envelope. It replaces home paths in test IDs with `[HOME]` and redacts secrets. Matching and timing comparisons use the original IDs.

**Flake** runs exactly the command after `--` in batches of up to `--parallel K` processes (default 1, maximum 64). Set `--runs` from 1 to 100000. With `--until-fail`, the first failing batch finishes and no further batch starts. All attempts share the working directory. Use commands safe to repeat concurrently. JSON includes pass and fail counts, the first failure number (0 if none), and each attempt's exit code and elapsed milliseconds. Failures include a digest of the exit code and both output streams. Pass the printed handle to `bcomp expand F1@RUN` for the scrubbed output. Only `stable_pass` exits 0. `flaky` and `stable_fail` exit 1.

**Profile** accepts a file or `-` for stdin. Choose `--format auto` (default), `collapsed`, `cprofile`, `pprof-text` or `blood-profile`. The top 15 rows by self cost show self and inclusive costs and percentages of the full total. Folded stacks count each function once per sample and credit self cost to the leaf. Time tables use milliseconds. Blood stage rows use the same time for both columns. Sample counts from Blood's rounded percentages are estimates. An unsampled run with only a wall time shows a single wall row. Empty or damaged input exits 2.

## What a shortened output looks like

- **Three lines or more.** `... (N lines omitted)` always stands for at least three lines. One or two lines are printed as they are.
- **Library frames.** Auto mode recognizes Python test runner frames even when a wrapper omits the test summary. Runs of at least three lines from `unittest`, `_pytest`, `pluggy` or the standard library become one line with a count. Your own frames, other third-party frames and the exception stay.
- **The full log is one step away.** When a raw log was saved, its path is the last line of the output.
- **Redaction.** Non-verbatim output masks recognized tokens even when the input exceeds 1 MiB. Verbatim and machine-output bypasses preserve the original bytes.
- **Diagnostics.** Build output keeps Ruff locations and groups ESLint findings by file. Test logs retain Unicode failure titles and Mocha summaries. Git logs keep subjects and critical details with their commits, including headers between patches.

## Inspect a failed CI run

```sh
bcomp ci build.log
bcomp expand F1
bcomp expand F1@r4f8a12c0
bcomp raw r4f8a12c0
bcomp ci --json < build.log
bcomp expand F2 --raw-log /tmp/bcomp-raw/bcomp-ci-123-456-789.log
```

`ci` strips GitHub Actions prefixes and skips setup chatter. Each entry in the JSON `failures` array has an `id`, `name`, `assertion`, first project `frame`, `diff` lines and suggested `rerun`. Missing details are empty. Review reruns before using them. The command displays suggestions and never executes them.

`ci` saves a scrubbed capture. Compressed `run` and `filter` output also lists IDs and prints a `run: <id>` tag in the footer when a capture was saved. IDs start at `F1` in first-seen order within each log, and folded Vitest/Jest DOM dumps receive `D1`, `D2`, … handles. Repeated progress/summary references to the same failure share one ID, while distinct failure sections (such as same-named tests in different files or suites) and separate call/teardown phases receive distinct IDs (`F1`, `F2`, …) in ascending appearance order. `expand` defaults to the latest indexed log in the temporary `bcomp-raw` directory and strips ANSI escape sequences by default (`--no-strip-ansi` keeps them) while preserving CRLF line endings. Use `F1@<run>` (auto run ID or `--session` ID) or `bcomp raw <run>` to inspect a specific run without typing the full path. For a custom directory pass `--raw-dir PATH`, or pass `--raw-log FILE` for an exact path. Missing IDs and stale indexes exit with code 2.

For Vitest, `expand` prints the detailed `FAIL` section for a test listed earlier with `×`. It stops before the `Tests` totals. Use `F` followed by a positive ASCII decimal number without a sign or leading zeros. The capture name must match `bcomp-*.log`. Paths containing a `..` component and symbolic links in place of the log or its index exit with code 2.

The private `.log.idx` sidecar stores file metadata, IDs and byte ranges measured after redaction. `expand` preserves line endings. `gc` removes the index with its log. Treat captures as sensitive even after redaction. All filter kinds redact `AWS_SECRET_ACCESS_KEY`, `SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN` assignments in filtered output and saved logs. URL credential detection stops at field boundaries so a separate email address stays intact. Verbatim and pipeline passthrough still preserve the original bytes.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success, and every `--help`. |
| `1` | The command could not finish, for example because a file could not be written, or a gate, comparison, repeated command or torture check failed. |
| `2` | A wrong call: an unknown command or flag, conflicting flags (such as `--raw --force-compress`, `--boundary pipeline --force-compress`, `--boundary pipeline --project`, or `--raw --project`), a non-repeatable flag given twice, or a file or directory that does not exist. Invalid reports and profiles also exit 2. |
| other | `bcomp run` returns the exit code of the command it wrapped. |

`bcomp hook` always exits `0`, so a mistake there can never block an agent. For Claude Code, `PostToolUse` replaces compressed Bash results through `updatedToolOutput`. It keeps stdout and stderr separate and copies `interrupted` and `isImage`. A `Read` with only a limit starts at line 1. An offset alone reads to the end. Neither entry marks the whole file as read.

## Compress domain logs and compare retries

```sh
bcomp run --session retry -- vitest run
bcomp run --kind tsc -- vue-tsc --noEmit
bcomp run --kind ci -- gh run view --log-failed
bcomp run --kind docker -- docker compose logs
bcomp run --kind blood -- blood lint
bcomp run --kind affected -- btest affected --changed-from main --explain
bcomp run --project id,status,error.message -- curl -s https://api.example/v1/items
bcomp summarize --gate check:0:check.log --gate test:1:test.log
```

`filter` and `run` use content hints for unknown, test and build commands. Git, search, JSON, snapshot and MCP commands keep their own format. `--max-lines` limits ordinary domain output while preserving diagnostics, the first failing assertion and the final verdict. Use `--kind vitest` for Vitest or Jest (preserves slowest-test timings and folds huge rendered HTML/DOM dumps with `expand: D1` handles). `--kind lint` summarizes new vs unchanged findings; `--kind affected` groups `btest affected --explain` tests by shared root cause; `--project FIELDS` projects compact JSON/JSONL fields (supporting nested dot paths). TypeScript groups repeated codes, keeps each distinct diagnostic and lists every location. CI prints the job name when it changes and removes repeated prefixes and timestamps. Compose and PostgreSQL keep SQLSTATE codes, failed health checks and crash details. A port, byte count or duration containing `200` does not imply HTTP success. Blood keeps spans, notes, hints, `blood lint` advice lines and failures.

The first `--session ID` run saves hashes and redacted one-line summaries. Reuse the ID for retries. Changes to durations such as `12ms`, `(5.1 s)` and `0.41s` leave the comparison unchanged. Printed timings stay intact. The delta reports unchanged, FIXED and NEW counts, lists fixed and unchanged summaries, and prints new failure blocks in full. Unmatched diagnostics on either stream count as new failures. The delta footer points to the redacted raw log for both streams when the write succeeds. Machine-output bypasses, interruptions and truncated captures skip session updates. Files under `$TMPDIR/bcomp-sessions/` use sanitized IDs, atomic writes and mode `0600`. Session runs sweep snapshots after 24 hours. Unwritable storage silently falls back to the usual output.

On failing runs, test output drops passing and skipped names before applying the ordinary line limit. `PASS:`, `ok `, `✓`, `✔` and `PASSED` take priority over error words in test names. Assertions, expected and actual values, diffs, source locations and exit status stay visible.

## Read definitions by range

```sh
bcomp pack --repo . --task "session_delta" --budget 800 --slices --json
```

`--slices` implies JSON. Each `slices` entry contains a repo-relative `path`, inclusive one-based `start_line` and `end_line`, `symbol` and `reason`. Pass the ranges to `code_read` with the same root. The slice allowance counts descriptors and source bytes against the requested budget at four bytes per token. Slice JSON omits the text capsule and keeps report metadata when it fits. Below four tokens only `{}` fits. Use `--json` alone for the full capsule.

## Audit numbers

Median of 5 rounds on Apple Silicon macOS with a 587 KB release binary (Blood 0.0.23) scanning a 230 MiB synthetic 50-session Claude JSONL corpus, read-only. Shorter bars are better. Each panel uses its own scale.

<!-- picture -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/numbers-dark.svg">
  <img src="docs/numbers-light.svg" alt="230 MiB JSONL audit (50 sessions): bcomp 176 ms (1.3 GiB/s), python3 562 ms (410 MiB/s). Peak memory (RSS): bcomp 2.8 MiB, python3 15.2 MiB." width="760">
</picture>
<!-- end picture -->

`bcomp audit` ran 3.2× faster at 1.3 GiB/s with 5.4× lower peak memory than an equivalent streaming `python3` (`json.loads`) scanner, using one reusable 256 KB buffer and zero-copy JSON scanning. Against a 4.24 GB multi-provider archive (1,559 sessions), it scanned end-to-end in 3.95 s (~1.07 GB/s) with zero malformed lines. [Status](STATUS.md) has the compression and capsule numbers.

## Build

```sh
blood check && blood lint && blood test  # needs Blood 0.0.28
blood build --release -o bcomp
```

Run `./bcomp audit` to profile local Claude (`~/.claude/projects`) and Codex (`~/.codex/sessions`) transcripts read-only, or `./bcomp --help` for options (`--days`, `--limit`, `--json`, `--claude-dir`, `--codex-dir`).

[Architecture](DESIGN.md) · [Plan](PLAN.md) · [Status](STATUS.md)

## Local telemetry

`btelemetry` 0.4.0 appends a local JSON line with the tool, a known command
name, project directory name, elapsed time, peak RSS, stdout bytes written
by the CLI, estimated tokens and exit status. It records no arguments or
output content and sends nothing over the network.
Output written directly by a child to inherited descriptors is outside the count.

The log defaults to `$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or
`~/.cache/bloodtools/telemetry.jsonl`. Set `BLOODTOOLS_TELEMETRY_FILE` to
choose a file. Set `BLOODTOOLS_TELEMETRY=0` or `BLOODTOOLS_NO_TELEMETRY=1`
to disable recording, including in sensitive project directories.

## License

[MIT](LICENSE).
