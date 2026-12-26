# bcomp Status

- **Toolchain:** Blood `0.0.23`
- **Status:** **Slice 1 (`bcomp filter`, `bcomp run --`, `bcomp filter-bench`) Complete** — ready for **Slice 2 (`bcomp pack`)**

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & 4-layer architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bcomp audit` read-only Claude/Codex session & Turn-0 token profiler | Done | Streaming Blood JSONL scanner (`audit.blood`, `main.blood`, `audit_tests.blood`); `0` lint findings, release binary scans multi-GB logs at `~1.1 GB/s` |
| **Slice 1:** `bcomp filter` `<1 ms` shell/test/diff/build/json output compressor + `bcomp run --` + `bcomp filter-bench` | Done | Pure-Blood compressors (`filter.blood`, `filter_bench.blood`, `filter_tests.blood`); `0` lint findings, `19/19` tests passing, `22/22` adversarial failure cases (`0` dropped errors), sub-millisecond `p50`/`p95` latency on 83.8k replayed shell calls |
| **Slice 2:** `bcomp pack` `<15 ms` hard-budgeted task capsule compiler + duplicate-read blocker + MCP | Next | Targets #2 measured leak (`Read` / `code_read` + repeated same-file reads) |
| **Slice 3:** Just-In-Time rule injector (`bcomp rules`) + slim Turn-0 + replay benchmark (`bcomp bench`) | Planned | Targets #3 measured leak (Claude Turn-0 gap) while preserving `96%+` prompt cache hits |

---

## Slice 1 Summary (`bcomp filter`, `bcomp run --`, `bcomp filter-bench`)

### Implemented
- **Pure-Blood `<1 ms` Output Compressors (`filter.blood`):**
  - `bcomp filter [--kind auto|test|git|build|json|generic] [--max-lines N] [--save-raw-dir PATH] [--cmd "..."] [--file PATH]` (reads stdin by default or `--file`).
  - Instant kill switch: `BCOMP_OFF=1` passes exact raw bytes through with zero alteration (including non-UTF-8 bytes).
  - Short outputs (`<= 600` bytes) and incompressible outputs pass through verbatim with zero overhead and zero inflation.
  - Auto-classifier (`--cmd` hint + output sniffing) across all 5 specialized modes:
    - **`test`:** collapses passing test lines, dots, and progress chatter into a 1-line summary while preserving 100% of failing test names, `LIVE-FAIL`, assertion diffs, tracebacks, and final summaries.
    - **`git`:** preserves changed file headers, hunk headers, and added/removed lines with bounded context; collapses lockfile, generated, and minified hunks with exact line/byte counts; groups noisy untracked lists in `git status`; compacts verbose `git log` entries.
    - **`build`:** strips compile/download/invocation progress chatter, deduplicates repeated cascaded diagnostics (`(repeated xN)`), and preserves 100% of unique `file:line:col` errors, warnings, and code snippets.
    - **`json` / `jsonl`:** summarizes large repeated arrays and JSONL streams into count + keys + head/tail samples while preserving 100% of error/status fields and error records.
    - **`generic`:** strips ANSI CSI/OSC escape codes, resolves `\r` progress bar rewrites, collapses consecutive duplicate lines (`(xN)`), and preserves head + 100% of error/failure/traceback/assertion/panic/denied/`EPERM`/exit-code lines + tail.
  - **Zero-dropped-error invariant + raw-log escape hatch:** whenever output is compressed, saves the exact untouched raw bytes under `--save-raw-dir` (default temp dir) and appends `[bcomp: <raw_tok> -> <out_tok> tok (-<pct>%) | raw: <path>]`.
- **Transparent Wrapper Mode (`bcomp run -- <cmd> [args...]`):**
  - Executes `<cmd>`, merges stdout/stderr chronologically, passes `<cmd> [args...]` as `--cmd` hint, honors `BCOMP_OFF=1` direct stdio inheritance, and preserves the exact child exit code (`0`..`255`).
- **Read-Only Transcript Replay Benchmark (`filter_bench.blood`):**
  - `bcomp filter-bench [--claude-dir PATH] [--codex-dir PATH] [--days N] [--limit N] [--json]` replays real Claude `Bash` and Codex `exec` tool outputs in memory (zero temp files written) and runs a built-in 22-case adversarial failure retention suite.
- **Verification (`filter_tests.blood`):**
  - `19/19` tests passing (`blood test`), `0` lint findings (`blood lint`), clean release binary (`blood build --release -o ./bcomp`).

### Live 14-Day Replay Benchmark (Anonymized Aggregate)
- **Dataset:** `1,559` sessions (`4,238.1 MB`), `83,872` replayed shell calls (`27,421` compressed `>600B`, `56,451` passthrough `<=600B`) in `14.66 s`.
- **Token Savings:** `101,582,770 -> 52,231,604 tok` (**`49,351,166` tokens saved**, **`-48.6%` overall**, **`-65.8%`** on `>600B` outputs).
  - By provider: Claude `Bash` `-53.9%` (`56,139` calls), Codex `exec` `-27.4%` (`27,733` calls).
  - By auto-classified category: `generic` `-53.8%`, `json` `-51.5%`, `test` `-37.0%`, `git` `-27.1%`, `build` `-11.6%`.
- **Latency (`µs` per call):**
  - All calls (`n=83,872`): `p50 = 40.9 µs`, `p95 = 463.0 µs`, `max = 4,397.1 µs`, `mean = 118.2 µs`.
  - Compressed `>600B` calls (`n=27,421`): `p50 = 258.5 µs`, `p95 = 625.0 µs`, `max = 4,397.1 µs`, `mean = 283.3 µs`.
- **Adversarial Error-Retention Audit:** `22/22` cases passed (`65/65` error markers verified, **`0` dropped errors**).

---

## Slice 0 Summary (`bcomp audit`)

### Implemented
- **Streaming JSONL scanner (`audit.blood`):**
  - Read-only recursive discovery for Claude (`~/.claude/projects/**/*.jsonl`) and Codex (`~/.codex/sessions/**/*.jsonl`) with `--claude-dir`, `--codex-dir`, `--days N`, `--limit N`, and `--json`.
  - Streams each file through one reusable 256 KB buffer (`std.sys.Fs.open` + `read_some` + `Bytes.consume`) and parses each line with zero-copy `std.json.Cursor`.
  - Deduplicates Claude multi-block `assistant` records by `message.id` and Codex dual `token_usage_record` + `event_msg:token_count` emissions.
  - Computes Turn-0 footprint percentiles (`p50`, `p90`, `p95`, `max`, `mean`), total/uncached/cache-create/cache-read/output tokens, cache-hit %, compaction & context-limit stop counts, top-15 tools by estimated output token volume, per-session repeated-file-read waste, and local static config/hook sizes without ever reading or printing secrets.
- **Key Takeaways Driving Slice 1–3:**
  - Shell tool outputs (`Bash` / `exec`) were the #1 raw tool-output sink (addressed in **Slice 1**).
  - Full-file and duplicate same-file reads (`Read` / `code_read`) are the #2 sink (next in **Slice 2 — `bcomp pack`**).
  - Turn-0 static config bloat is the #3 sink (planned in **Slice 3 — `bcomp rules`** while preserving `96%+` prompt cache hits).
