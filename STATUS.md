# bcomp Status

- **Version:** `1.8.0`
- **Toolchain:** Blood `0.0.28`
- **Status:** `189/189` unit tests (`blood test`, with the `bsafe.prop` laws in `prop_laws_tests.blood`), `30/30` torture checks, `0` `blood lint` findings, `0` `bsynth` hazards (`PACK_CACHE_VERSION = 11`). The 30 torture checks cover test comparisons, concurrent repeats, CPU profiles, failure priority, indexed CI logs (including C/Clang compiler errors, Blood test failures & compiler refusals, and Jest `--runTestsByPath` bracketed-path reruns), capture, redaction (including truncated-capture split-secret, streaming multiline-secret & orphaned-PEM suppression with consistent omission counts, multiline `=` env assignments, Bicep typed defaults, Markdown headings, YAML block-scalar content-indent termination, and quoted `$ENV_VAR`/`${ENV_VAR}` placeholders), diagnostic retention, session changes, slice budgets, Vitest DOM trimming & JSX diff ordering, CLI flag conflicts (`--boundary pipeline --project`, `--boundary pipeline --force-compress`, passthrough + `--project`) & duplicate-boolean rejection, `--save-raw-dir` capture persistence on all non-binary runs (with direct unbuffered byte-for-byte passthrough and zero captures for streams detected as binary within `--max-capture-bytes`, even for payloads exceeding `--max-capture-bytes` or under `--force-compress`; if pure UTF-8 text precedes a late NUL byte past `--max-capture-bytes`, framing and captures are still suppressed—use `--raw` or `--boundary pipeline` for guaranteed unbounded raw passthrough), pack binary cache `ctime_ns` & schema invalidation, raw stdio fidelity, hooks and MCP.
- **Working directory:** `pack --repo .` and `read-check` resolve relative paths from the OS working directory, never from `$PWD`

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & 4-layer architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bcomp audit` read-only Claude/Codex session & Turn-0 token profiler | Done | Streaming Blood JSONL scanner (`audit.blood`, `main.blood`, `audit_tests.blood`); `0` lint findings, release binary scans multi-GB logs at `~1.1 GB/s` |
| **Slice 1:** `bcomp filter` `<1 ms` shell/test/diff/build/json output compressor + `bcomp run --` + `bcomp filter-bench` | Done | Pure-Blood compressors (`filter.blood`, `filter_bench.blood`, `filter_tests.blood`); `0` lint findings, `19/19` tests passing, `22/22` adversarial failure cases (`0` dropped errors), sub-millisecond `p50`/`p95` latency on 83.8k replayed shell calls |
| **Slice 2:** `bcomp pack` `<15 ms` hard-budgeted task capsule compiler + duplicate-read blocker + MCP | Done | Pure-Blood symbol/dependency graph, split `.idx`/`.det` binary cache (`pack.blood`), per-session read cache (`read_cache.blood`), and stdio JSON-RPC 2.0 MCP server (`mcp.blood`); `0` lint findings, `26/26` tests passing, `~10.8 ms` warm pack on a ~3k-file repo (`-96.3%` tokens) |
| **Slice 3:** Just-In-Time rule injector (`bcomp rules`) + read-only Turn-0 profiler (`bcomp turn0-plan`) + 3-stream replay benchmark (`bcomp bench`) | Done | Pure-Blood JIT rule engine (`rules.blood`), Turn-0 slimmer profiler (`turn0.blood`), 3-stream historical replay benchmark (`bench.blood`), MCP `bcomp_rules_match`, and unit suite (`rules_tests.blood`); `0` lint findings, `39/39` tests passing, `4/4` Round-1 torture checks passing, `<1 ms` rule match & `0` prefix-cache busts |
| **Round-2 Hardening:** Native `<1 ms` Claude Code hook (`bcomp hook`), Codex `exec` wrapper unwrapping, secret redaction + 24h raw-log GC (`bcomp gc`), and `8/8` adversarial torture suite | Done | Pure-Blood fail-open hook (`hook.blood`), Codex `exec` envelope unwrapping + single-pass `>1 MB` log streaming + secret redaction + `bcomp gc` (`filter.blood`), and Round-2 torture suite (`torture.blood`, `torture_tests.blood`); `0` lint findings, `44/44` tests passing, `8/8` torture checks passing (`16.1 ms` on 10 MB log bomb, `-99.9%`), Codex `exec` compression jumped `-27.4%` -> `-51.6%` |
| **Slice 4:** Antigravity (P0) + Factory Droid + Muse 5-provider support, Giant MCP/Snapshot/Search compressors, Read-Only `bcomp turn0-export`, and `12/12` torture suite | Done | 5-provider multi-account discovery & streaming parsers (`audit.blood`, `filter_bench.blood`, `bench.blood`), lossless-signal `snapshot`/`search`/`mcp` compressors (`filter.blood`, `mcp.blood`), read-only `bcomp turn0-export` (`turn0.blood`, `main.blood`), and Round-3 torture suite (`torture.blood`); `0` lint findings, **`51/51` tests passing**, **`12/12` torture checks passing**, `8.46 GB` scanned at **`710–1,276 MB/s`** (`71 MB` RSS, `0` malformed lines), **`98.0M` filter tokens saved** (`-47.3%`) across 238.7k calls |
| **v1.5:** faster filter and pack, readable failures, one help page per command | Done | See the v1.5 summary below. `77/77` tests, `17/17` torture checks, `0` lint findings |
| **v1.5.1** | Done | Preserve diagnostics and commit boundaries, forward signals, cap domain logs and emit smaller agent responses. Slice token counts include the JSON and its trailing newline. Savings use tenths of a percent. |

## v1.8.0 changes

- Compare JUnit and Vitest outcomes and duration changes. Export redacted diff handles with bsafe 0.4.0.
- Repeat explicit commands under load and expand each failed attempt by run ID.
- Summarize folded stacks, cProfile, pprof and Blood profiles by self and inclusive cost.
- Pin btelemetry 0.4.0 and use the Blood XML scanner. Checks 26–28 exercise the release CLI.

## v1.7.0 changes

- Preserve producer exits and readable assertions, expand scrubbed captures by run ID, summarize parallel gates and keep retry captures fresh.
- Checks 22–25 cover capture, domain summaries, subprocess handling and CLI help.

## v1.6.0 changes

- Scan borrowed line bytes for diagnostics and discard passing names before budgeting failing test output.
- Assign failure IDs in scrubbed captures. `bcomp ci` reports local reruns and `bcomp expand F1` reads the indexed range.
- Build with Blood 0.0.28 and btelemetry 0.2.0.

## v1.5.1 changes

- Non-verbatim filtering redacts recognized tokens above 1 MiB. Ruff and ESLint keep file paths. Test output keeps Unicode failure markers and numbered Mocha failures. Git subjects and patch headers stay with their commits.
- Known Git, search, JSON, MCP and snapshot commands keep their format. Domain filters limit ordinary lines and retain diagnostics, including all TypeScript locations. Empty JSON error fields no longer force a record into the error list.
- During capture, `run` forwards INT and TERM, flushes both streams and returns 130 or 143. After the direct child exits, 200 ms of silence ends the drain. Later writes from background jobs can encounter a closed pipe.
- Session hashes normalize seconds and milliseconds. Printed text keeps the original durations. Interrupted runs skip session updates.
- Search appends to indexed per-file lists. MCP resumes newline scans at the last byte checked. The CLI and MCP share the same kind list.

---

## v1.5 Summary

- **Speed** (median, same input, Apple Silicon macOS, the previous release compared with `1.5.0`):

| Workload | Time | Peak memory |
|---|---|---|
| `filter`, 2 MB log | 18.5 → 10.1 ms | 6.2 → 5.1 MiB |
| `filter`, 20 MB log | 180.0 → 84.9 ms | 35.6 → 19.8 MiB |
| `run -- cat`, 20 MB log | 170.3 → 87.7 ms | 66.8 → 50.9 MiB |
| `pack`, first index | 299.1 → 94.4 ms | 45.2 → 52.3 MiB |
| `pack`, warm | 31.0 → 31.2 ms | 14.4 → 14.4 MiB |
| `read-check`, first read | 10.6 → 2.8 ms | 2.6 → 2.7 MiB |

  The first `pack` reads files in parallel. It uses more CPU time (277 → 403 ms) and about 7 MiB more memory for that. Cache files are still replaced in one step with mode `0600`, but no longer flushed to disk: after a power loss a damaged cache file reads as empty and is built again.
- **Readable failures:** library frames fold into one counted line, `... (N lines omitted)` stands for three lines or more, and the raw log path is the last line.
- **Clear calls:** `--help` on every command exits `0` and starts with an example. Unknown flags, repeated non-repeatable flags and missing paths exit `2` and name the problem.

---

## Slice 4 Summary (Antigravity [P0] + Droid + Muse, Giant MCP/Snapshot/Search Compressor, Read-Only `bcomp turn0-export`)

### Implemented
- **P0 — Antigravity + Factory Droid + Muse 5-Provider Streaming Support (`audit.blood`, `filter_bench.blood`, `bench.blood`, `main.blood`):**
  - Generic multi-account provider auto-discovery (zero hardcoded private names or home paths) plus repeatable `--claude-dir`, `--codex-dir`, `--antigravity-dir`, `--droid-dir`, and `--muse-dir` flags across `bcomp audit`, `bcomp filter-bench`, and `bcomp bench`:
    - **Antigravity (P0):** auto-discovers `~/.t3/userdata/providers/antigravity/*/antigravity-acp/brain` (`transcript.jsonl`), skips sibling `transcript_full.jsonl` and `chunks/`/`scratch/` to eliminate double-counting, parses `PLANNER_RESPONSE` (`input_tokens` + `cache_read_tokens` + `output_tokens` + FIFO `tool_calls`), `GENERIC` tool outputs, `CHECKPOINT` compactions, `ERROR_MESSAGE` context-limit stops, and unwraps `Created At:`/`Completed At:` envelopes.
    - **Factory Droid:** auto-discovers `~/.factory/sessions/**/*.jsonl`, parses `session_start`, `message` (`assistant`/`user` `tool_use`/`tool_result` + usage), and compaction records.
    - **Muse:** auto-discovers `~/.local/share/muse/sessions`, `~/.muse/sessions`, and provider subdirs; parses both native `runtime.session` (`model_completed`, `assistant_tool_calls_committed`, `task` `output`/`tool_output_ref`) + `tool_batch.effect.started` AND clean generic Muse JSONL schemas.
    - **Claude & Codex:** auto-discovers multi-account `~/.claude*/projects`, `~/.codex*/sessions`, and `~/.t3/userdata/providers/codex/*/sessions`.
  - Maintained `>700 MB/s` streaming throughput and low RSS: `8,460.0 MB` across `4,593` sessions in `11.9 s` cold (**`710.5 MB/s`**) / `6.63 s` warm (**`1,276.0 MB/s`**) with **`71.0 MB` peak RSS** and **`0` malformed lines**.
  - Updated `bcomp mcp` (`bcomp_filter` schema enum + optional `save_raw`/`raw_dir`) and `bcomp run --` to support `snapshot`, `search`, and `mcp` modes smoothly for Antigravity, Codex, Droid, and Muse.
- **Giant MCP / Snapshot / Search / Thread-Read Compressor (`filter.blood`):**
  - Added `--kind snapshot`, `--kind search`, `--kind mcp`, and automatic classification in `--kind auto`:
    - **`snapshot`:** supports both raw accessibility/DOM trees and JSON-wrapped `preview_snapshot` objects (`accessibilityTree` + `visibleText` + `url` + `title` + `consoleEntries`/`networkEntries`), collapsing repetitive static/boilerplate container nodes while preserving **100%** of interactive controls (`button`, `link`, `input`, `textbox`, `select`, `ref=...`), headings, `- /url:` targets, and alerts/errors.
    - **`search`:** parses ripgrep/grep and sectioned `code_search` outputs, groups cleanly by file, strips context noise, caps per-file overflow with exact `(+N more matches in <file> at lines: ...)`, and preserves **100%** of unique file paths, line numbers, and error lines.
    - **`mcp`:** compacts large JSON-RPC / `t3_thread_read` / MCP payloads recursively while preserving metadata, status, head/tail messages, **100%** of errors, and **100%** of buried links (`https://`, `http://`, `file://`, `thread://`, `conversation://`), always writing redacted `0600` raw escape logs when saved.
- **One-Click Read-Only `bcomp turn0-export` (`turn0.blood`, `main.blood`):**
  - CLI: `bcomp turn0-export --out-dir PATH [--repo PATH] [--claude-dir PATH] [--codex-dir PATH] [--json]`.
  - Strictly read-only on all live config files; writes ONLY into `--out-dir`:
    - `<out-dir>/rules.toml` (auto-generated, secret-redacted JIT rules directly loadable by `bcomp rules match` and `bcomp hook`),
    - `<out-dir>/slim_preview.md` (side-by-side token table + Immutable Core Turn-0 preview + JIT rule trigger table),
    - `<out-dir>/export_report.json` (before/after tokens, exported rule count, and live self-verified round-trip load status via `bcomp.rules.load_rules`).
- **Round-3 Adversarial Torture Suite (`bcomp torture-check --round3|--all` — `12/12 PASS`):**
  - **#9 `multi_provider_ag_droid_muse_audit` (`PASS`):** Antigravity (`0` `transcript_full`/`chunks` double-count, exact turns/tokens/compactions/dup-read HIT), Droid, and Muse verified across `audit`, `filter-bench`, and `bench`.
  - **#10 `giant_snapshot_search_zero_drop` (`PASS`):** Snapshot (`7,808 -> 153 tok`, **`-98.0%`**) kept 100% interactive refs/headings/alerts; Search (`2,050 -> 313 tok`, **`-84.7%`**) kept 5/5 files, all line numbers, exact overflow line, and errors.
  - **#11 `giant_mcp_thread_read_and_0600_raw` (`PASS`):** Giant `t3_thread_read` (`2,243 -> 322 tok`, **`-85.6%`**) preserved metadata, head/tail, buried error, 3/3 links, redacted `0600` raw log, and MCP `bcomp_filter` round-trip.
  - **#12 `turn0_export_roundtrip_and_readonly` (`PASS`):** Exported `rules.toml`, `slim_preview.md`, and `export_report.json` with `0` live config mutations (SHA-256 verified), verified round-trip firing via both `bcomp rules match` and `bcomp hook`.

### Live 14-Day 5-Provider Replay Benchmarks (Anonymized Aggregate, 100% Read-Only)
- **Audit (`./bcomp audit --days 14`):** `4,593` sessions (`8,460.0 MB`), **`0` malformed lines**, `11.9 s` cold (`710.5 MB/s`) / `6.63 s` warm (`1,276.0 MB/s`), `71.0 MB` peak RSS:
  - **Claude:** `2,368` sessions (`6,129.7 MB`, `102,205` turns, `97.1%` cache hit, `20.33B` ctx in, `5,664` dup reads = `10.69M` wasted tok)
  - **Codex:** `374` sessions (`1,683.7 MB`, `47,249` turns, `99.1%` cache hit, `6.11B` ctx in)
  - **Antigravity (P0):** `634` sessions (`300.4 MB`, `51,876` turns, Turn-0 `p50=19,096 tok`, `96.8%` cache hit, `10.32B` ctx in, `97` compactions, `6,769` dup reads = `5.43M` wasted tok)
  - **Muse:** `1,217` sessions (`346.0 MB`, `3,225` turns, Turn-0 `p50=40,169 tok`, `92.1%` cache hit, `354.3M` ctx in)
  - **Factory Droid:** `0` sessions in last 14 days (`1` historical session verified on all-time scan)
- **Filter-Bench (`./bcomp filter-bench --days 14`):** `238,739` calls (`124,182` compressed, `114,557` passthrough) in `29.3 s`:
  - **Overall:** `207,213,488 -> 109,173,718 tok` (**`98,039,770` tokens saved**, **`-47.3%`** overall; **`-59.6%`** on `>600B` outputs).
  - **By Provider:** Claude `-46.8%` (`134,104` calls), Codex `-52.3%` (`42,434` calls), **Antigravity `-42.7%` (`60,915` calls, `29.24M -> 16.76M tok`)**, **Muse `-86.2%` (`1,286` calls, `1.61M -> 222K tok`)**.
  - **By Category:** `json` `-65.1%`, `generic` `-51.3%`, **`mcp` `-48.6%` (`14.56M -> 7.49M tok`)**, **`search` `-45.2%` (`38.34M -> 21.01M tok`)**, `test` `-35.1%`, `git` `-27.4%`, **`snapshot` `-23.4%` (`943K -> 722K tok`; `-98.0%` on synthetic DOM trees)**, `build` `-6.3%`.
  - **Latency (`µs` per call, `n=238,739`):** `p50 = 37.5 µs`, `p95 = 327.6 µs`, `mean = 84.3 µs`; **`22/22` error-retention cases (`0` dropped errors)**.
- **End-to-End 3-Stream Bench (`./bcomp bench --days 14`):** `4,593` sessions (`204,625` turns, `37.12B` observed ctx in, `97.3%` cache hit, **`0` prefix-cache busts**):
  - **Combined raw tokens saved:** **`99,867,829 tok`** (Claude `69.28M`, Codex `16.81M`, **Antigravity `12.48M`**, **Muse `1.30M`**).
  - **Projected context-window saved:** **`4,350,792,618 tok`** (**`-11.7%`** of 37.1B observed context input; Antigravity `654.9M`, Muse `56.1M`).
  - **Projected billed-equivalent input saved:** **`524,960,307 tok`** (`1.0x` fresh + `0.1x` cached replay).
  - **Overall per-op latency (`n=479,761`):** `p50 = 56.9 µs`, `p95 = 427.1 µs`.
- **Live `bcomp turn0-export` Smoke Test (into temp dir, 0 live configs touched):** `10,028 -> 2,305 tok` (**`-77.0%`**), `64/64` exported rules round-trip verified via `bcomp rules match` (`287.5 µs`).
- **Verification:** `blood check` (`ok`), `blood lint` (`0` findings), `blood test` (`51/51` passed), `blood build --release -o ./bcomp` (`ok`), `./bcomp torture-check --all` (**`12/12 PASS`**).

---

## Round-2 Production Hardening & Torture Suite Summary (`bcomp hook`, `bcomp gc`, Codex `exec` Unwrapping)

### Implemented
- **Native `<1 ms` Fail-Open Claude Code Hook (`hook.blood`):**
  - CLI: `bcomp hook --event PreToolUse|PostToolUse|UserPromptSubmit [--rules PATH] [--cache-dir PATH] [--raw-dir PATH] [--budget 800]`.
  - Reads Claude Code hook JSON from `stdin` via zero-copy `std.json.Cursor` and emits valid Claude Code `hookSpecificOutput` JSON to `stdout`:
    - **`UserPromptSubmit` / `PreToolUse`:** runs `bcomp rules match` (against `tool_input.file_path`, `tool_input.command`, or prompt text + path-like prompt tokens) and `bcomp read-check` (for `Read` / `read_file` / `code_read` calls), emitting `hookSpecificOutput.additionalContext` only when matched (empty stdout / exit `0` when nothing matched). Partial reads use their own key even if only an offset or a limit is supplied.
    - **`PostToolUse`** returns compressed Bash results in `hookSpecificOutput.updatedToolOutput`, preserving separate stdout and stderr, `interrupted` and `isImage`. The hook saves redacted `0600` raw logs under `--raw-dir`.
  - **100% Fail-Open Guarantee:** `BCOMP_OFF=1`, malformed/empty stdin JSON, missing rules file, read-only cache/raw dir, or unexpected errors ALWAYS exit `0` with safe no-op stdout and zero stderr noise (`<0.5 ms` verified).
- **Codex `exec` Wrapper Unwrapping & High-Throughput Large-Log Path (`filter.blood`):**
  - Recognizes Codex `exec` wrapper envelopes (`Chunk ID:`, `Wall time:` / `Wall time ... seconds`, `Process exited with code ...`, `Exit code:`, `Original token count:`, `Script completed`, `Script failed`, `Script running with cell ID ...`, `Output:\n...`), unwraps the inner stdout/stderr body, classifies accurately (`test`/`git`/`build`/`json`/`generic`), compresses embedded large JSON / long non-error lines, and preserves the exit-code/status header line + 100% of error lines.
  - Added single-pass zero-allocation streaming compressor for `>1 MB` logs (`10.7 MB` synthetic log bomb compressed **`-99.9%`** in **`16.1 ms`** with 100% buried middle error + traceback retention) and full control-byte + invalid UTF-8 sanitization.
- **Secret Redaction + Automatic 24h Raw-Log GC (`filter.blood` + `bcomp gc`):**
  - Scrubs GitHub tokens (`ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_`, `github_pat_`), API keys (`sk-ant-...`, `sk-proj-...`, `sk-...`), AWS keys (`AKIA...`), `Bearer <token>`, key-value secrets (`password=...`, `secret=...`, `API_KEY=...`, JSON `"password": "..."`), and PEM private key blocks before writing `0600` raw escape logs (preserving normal error prose like `password authentication failed`).
  - Added `bcomp gc [--raw-dir PATH] [--max-age-hours 24] [--json]` plus a lightweight hourly automatic sweep on `save_raw_output` that deletes only stale `bcomp-*.log` files older than 24 hours.
- **Round-2 Adversarial Torture Suite (`bcomp torture-check --round1|--round2|--all` — `8/8 PASS`):**
  - Round 1 (`#1`–`#4`): pipeline boundary guard, exit-0 silent failure traps + `0600` raw logs, prompt-cache append-only prefix immutability, duplicate-read stub / `force=true` / 1-byte flip (`4/4 PASS`).
  - Round 2 (`#5`–`#8`):
    5. **`log_bomb_10mb` (`PASS`):** `10,700,019B -> 2,512B` (**`-99.9%`**) in **`16.1 ms`** (`<50 ms`), buried middle error + traceback 100% preserved, zero OOM.
    6. **`binary_and_invalid_utf8` (`PASS`):** NUL, `0xFF`/`0xFE`, overlong UTF-8, UTF-16 surrogates, and truncated ESC mixed with error text -> zero crash, 100% valid UTF-8, 0 control-byte leaks, all errors intact.
    7. **`hook_fail_open_adversarial` (`PASS`):** malformed JSON, empty stdin, missing rules path, read-only (`0500`) cache dir, and `BCOMP_OFF=1` -> 100% exit `0` in max **`386 µs`** (`<2,000 µs`), plus positive `PreToolUse`, `PostToolUse`, and `UserPromptSubmit` JSON round-trip verified.
    8. **`secret_redaction_and_raw_gc` (`PASS`):** `8/8` secret patterns redacted in `0600` raw log, Codex `exec` envelope unwrapped as `Test` preserving exit code + errors, and raw-log GC swept stale `>24h` files while keeping fresh + non-`bcomp` files.

### Live 14-Day Replay Benchmark Post-Hardening (`./bcomp filter-bench --days 14`, Anonymized Aggregate)
- **Dataset:** `1,561` sessions (`4,241.0 MB`), `83,838` replayed shell calls (`45,856` compressed, `37,982` passthrough).
- **Overall Token Savings:** `101,501,093 -> 45,154,936 tok` (**`56,346,157` tokens saved**, **`-55.5%` overall**, up from `-48.6%`; `-65.4%` on `>600B` outputs).
- **By Provider:**
  - **Claude (`Bash`):** `56,165` calls — `81,358,810 -> 35,415,697 tok` (**`-56.5%`**, up from `-53.9%`).
  - **Codex (`exec`):** `27,673` calls — `20,142,283 -> 9,739,239 tok` (**`-51.6%`**, up from `-27.4%` — **`+24.2 pp` jump**).
- **By Category:** `json` `-75.6%`, `generic` `-61.5%`, `test` `-32.4%`, `git` `-27.8%`, `build` `-10.4%`.
- **Latency (`µs` per call):** all calls `p50 = 62.7 µs`, `p95 = 589.3 µs` (`n=83,838`).
- **Adversarial Error-Retention Audit:** `22/22` cases passed (`65/65` markers verified, **`0` dropped errors**).
- **Verification:** `blood check` (`ok`), `blood lint` (`0` findings), `blood test` (`44/44` passed), `blood build --release -o ./bcomp` (`ok`), `./bcomp torture-check --all` (`8/8 PASS`).

---

## Slice 3 Summary (`bcomp rules`, `bcomp turn0-plan`, `bcomp bench`)

### Implemented
- **Just-In-Time Rule Injector (`rules.blood`):**
  - Declarative rule index supporting both TOML (`[[rules]]` / `[[rule]]` with multi-line strings and arrays) and Markdown frontmatter (`--- ... ---` with inline arrays or YAML block lists) across single files or recursively scanned directories.
  - Each rule supports `id`, `priority`, `globs` (segment-aware `*`, `**`, `?` file path matching across relative and absolute paths), `commands` (chained shell segment splitting, env/wrapper prefix stripping, word-bounded literal and wildcard triggers), `always`, and concise `body`.
  - CLI: `bcomp rules match --rules PATH [--file PATH]... [--cmd "..."] [--session ID] [--cache-dir PATH] [--budget 800] [--json]`.
  - Per-session binary deduplication store (`<cache-dir>/rules/sess_<hash>.bin` via fast atomic temp+rename) tracks only injected `rule_id`s so repeated triggers never re-inject the same rule in a session, while budget-skipped rules remain eligible later.
  - Strict `--budget` token enforcement (`est_tokens(rendered) <= budget`), deterministic `(priority desc, id asc)` ordering, tail-only append helper (`append_jit_rules_turn`) preserving 100% prompt-cache prefix immutability, and instant `BCOMP_OFF=1` kill switch (zero output, zero disk writes, exit `0`).
  - Exposed `bcomp_rules_match` in `mcp.blood` alongside `bcomp_pack`, `bcomp_read_check`, and `bcomp_filter`.
- **Read-Only Turn-0 Slimmer Profiler (`turn0.blood`):**
  - CLI: `bcomp turn0-plan [--repo PATH] [--claude-dir PATH] [--codex-dir PATH] [--json]` (100% read-only; zero live config files modified).
  - Inspects repo-local and user global instruction files (`CLAUDE.md`, `AGENTS.md`, `skills/`, `settings.json` hooks), splits Markdown sections cleanly (respecting fenced code blocks), and classifies each item into **Immutable Core** (cache-locked in Turn-0 prefix) vs **JIT Candidate** (movable into `bcomp rules` with suggested `globs` and `commands`), estimating exact `before -> after` Turn-0 token savings.
- **End-to-End 3-Stream Historical Replay Benchmark (`bench.blood`):**
  - CLI: `bcomp bench [--claude-dir PATH] [--codex-dir PATH] [--repo PATH] [--days N] [--limit N] [--json]` (100% read-only).
  - Streams real Claude and Codex transcripts in a single pass combining:
    1. **`bcomp filter`** savings on real `Bash`/`exec` outputs,
    2. **`bcomp read-check`** savings on real duplicate unchanged same-file/range reads (`Read`/`code_read` with SHA-256 verification and `<system-reminder>` stripping),
    3. **Turn-0 JIT-rule** net savings per turn with real in-memory `bcomp rules match` latency measurement and explicit `0` prefix-cache bust verification.
  - Reports combined raw tokens saved, compaction-aware projected context-window savings, conservative billed-equivalent input savings (`1.0x` fresh + `0.1x` cached replay), and per-stream/overall `p50`/`p95` latency (`µs`).
- **Verification (`rules_tests.blood`):**
  - `39/39` total tests passing (`blood test`), `0` lint findings (`blood lint`), clean release binary (`blood build --release -o ./bcomp`), and `4/4` adversarial checks passing (`./bcomp torture-check`).
  - Verified sub-millisecond CLI rule matching (`344.1 µs` cold first-write with session dedup persistence, `76.0 µs` warm dedup hit, `44.2 µs` stateless match) and `BCOMP_OFF=1` silent passthrough (`0` bytes, exit `0`).

### Live Read-Only Benchmarks (Anonymized Aggregate)
- **Turn-0 Slimmer Profiler (`./bcomp turn0-plan`, 0 files modified):**
  - **Inspected:** `26` files, `98` sections (`34` Immutable Core, `64` JIT Candidates), `22` skills (`~45,323` full-body tok), `32` hooks.
  - **Estimated Turn-0 Reduction:** `10,028 -> 2,305 tok` (**`-7,723 tok`**, **`-77.0%`** overall while keeping Immutable Core locked in prefix):
    - Claude global config: `6,817 -> 1,346 tok` (**`-80.3%`**)
    - Codex global config: `3,148 -> 896 tok` (**`-71.5%`**)
    - Repo `AGENTS.md`: `63 -> 63 tok` (`0.0%`, compact core kept intact)
- **End-to-End 14-Day 3-Stream Replay (`./bcomp bench --days 14`, 100% read-only):**
  - **Dataset:** `1,562` sessions (`4,241.9 MB`, `71,293` turns) in `37.34 s` (`12,247,664,656` observed input context tokens, `97.0%` observed cache hit: Claude `96.0%`, Codex `99.1%`).
  - **Prefix-Cache Preservation:** **`0` busts** (`verified=PASS`).
  - **Stream 1 (`bcomp filter` on `Bash`/`exec`):** `83,831` calls (`24,810` compressed) — `101,546,353 -> 56,468,578 tok` (**`-45,077,775` raw tok**, **`-44.4%`**; `-1,266,764,511` cumulative context tok; `p50 = 39.9 µs`, `p95 = 453.9 µs`).
  - **Stream 2 (`bcomp read-check` on `Read`/`code_read`):** `7,848` reads (`24` unchanged SHA-256 HITs, `336` genuinely modified CHANGED, `7,488` MISS) — **`-12,446` raw tok** (`-179,522` cumulative context tok; `p50 = 3.2 µs`, `p95 = 16.8 µs`).
  - **Stream 3 (Turn-0 JIT Rules):** `91,772` rule evaluations across `64` rules (`56,761` deduped injections, `+1,878,346` tail tok) — **`-5,811,335` net raw Turn-0 tok** (gross `7,689,681`; `-212,364,003` cumulative context tok; `p50 = 165.8 µs`, `p95 = 698.7 µs`).
  - **Combined 3-Stream Totals:**
    - **Combined raw tokens saved:** **`50,901,556 tok`** (Claude `45,097,973`, Codex `5,803,583`).
    - **Projected context-window saved:** **`1,479,308,036 tok`** (**`-12.1%`** of observed context input).
    - **Projected billed-equivalent input saved:** **`193,742,204 tok`** (`1.0x` fresh + `0.1x` cached replay).
    - **Overall per-op latency (`n=183,451`):** **`p50 = 87.0 µs`**, **`p95 = 554.9 µs`**.

---

## Slice 2 Summary (`bcomp pack`, `bcomp read-check`, `bcomp mcp`)

### Implemented
- **Fast Read-Only Repo Symbol & Dependency Graph (`pack.blood`):**
  - Read-only repo scanner respecting root and nested `.gitignore` rules while skipping `.git`, `.blood`, `node_modules`, `__pycache__`, `.venv`, build directories, oversized files, and binary (NUL-byte) files.
  - Linear-time outline & local import extractors for Python (`.py`), Blood (`.blood`), TypeScript/JavaScript (`.ts`/`.tsx`/`.js`/`.jsx`/`.mjs`/`.cjs`), Markdown (`.md`), and TOML (`.toml`) — capturing clean signatures with `Lstart-Lend` line ranges (never full function bodies).
  - Split two-file local binary cache (`<cache-dir>/repos/repo_<hash>.idx` + `.det`, stored outside target repos so target repos remain 100% untouched):
    - `.idx` holds directory stamps, per-file `(mtime, size, hash, line_count, sym_index_text)`, precomputed 1-hop `callees`/`callers` adjacency lists, and recent git commits keyed on `.git/HEAD` SHA (zero subprocesses on warm runs).
    - `.det` holds per-file full symbol outlines and imports, read lazily via `std.sys.Fs.read_exact_at` only for the top ranked target files (`<= 12` files).
    - Automatically detects file/directory edits and performs incremental re-parsing of only changed files.
- **Hard-Budgeted Task Capsule Compiler (`bcomp pack`):**
  - CLI: `bcomp pack --repo PATH --task "..." [--files f1,f2] [--budget 4000] [--cache-dir PATH] [--slices] [--json]`.
  - `--slices` emits budgeted JSON without a second copy of the text capsule. If metadata would exceed the budget, the response contains only `slices`. Budgets below four tokens return `{}`.
  - Ranks files using zero-allocation case-insensitive query matching across stems, paths, and symbol names, explicit `--files` boosts, 1-hop caller/callee edges, covering test discovery (by import graph, filename stem, and Blood namespace), and recent git commits touching ranked files.
  - Packs strictly within `--budget` estimated tokens in deterministic priority order: (1) Target file outlines & local imports, (2) Direct callers/callees & covering tests, (3) Recent git commits, (4) Exact token/savings/cache/latency footer. Enforces `est_tokens(output) <= budget` strictly.
- **Per-Session Duplicate-Read Blocker (`read_cache.blood`):**
  - CLI: `bcomp read-check --session ID --file PATH [--range L1:L2] [--cache-dir PATH] [--json]`.
  - Tracks `(mtime, size, xxh64 content_hash, est_tokens, turn)` per `(session, normalized_file, line_range)` in an atomic local binary store.
  - Returns `MISS` on first read, `HIT: unchanged since earlier read in this session (skip re-reading ~N tokens)` on unchanged repeats (including unchanged line ranges even when other lines change), and `CHANGED` when file/range content changes on disk.
- **Thin Stdio JSON-RPC 2.0 MCP Server (`mcp.blood`):**
  - CLI: `bcomp mcp [--cache-dir PATH]`.
  - Supports both newline-delimited JSON-RPC (MCP 2024-11-05+) and `Content-Length` framing over stdio; implements `initialize`, `notifications/initialized`, `ping`, `tools/list`, and `tools/call` exposing `bcomp_pack`, `bcomp_read_check`, and `bcomp_filter` with zero external dependencies and zero edits to target repos or agent harnesses.
- **Verification (`pack_tests.blood`, `torture.blood`, `torture_tests.blood`):**
  - `31/31` total tests passing (`blood test`), `0` lint findings (`blood lint`), clean release binary (`blood build --release -o ./bcomp`).
  - **Adversarial Torture Suite (`bcomp torture-check` — `4/4 PASS`):**
    1. **Pipeline boundary guard (`PASS`):** `bcomp filter` / `bcomp run --` default to `--boundary auto` (TTY-or-opt-in via `--boundary tool-result` / `BCOMP_BOUNDARY=tool-result`), guaranteeing piped commands into `jq`, `git apply`, or Python pass through 100% verbatim without mangling.
    2. **Exit-0 & mid-log silent failure traps + `0600` raw logs (`PASS`):** 100% lossless retention on exit-0 `pytest` skipped/xfail/warning regressions, untracked secret files (`.env`, `*.pem`, `id_rsa`) in `git status`, multi-line `blood check` / `mypy` errors where line 4 holds the type mismatch/hint, exact-context `cat` / single-file `git diff` edit-target passthrough (`--verbatim` / heuristic), and strict `0600` POSIX permissions on saved raw logs.
    3. **Prompt-cache preservation invariant (`PASS`):** `append_filtered_tool_turn` verified strictly append-only across multi-turn transcripts (exact SHA-256 prefix immutability across prior turns).
    4. **Duplicate same-file read stub & `force=true` override (`PASS`):** CLI `bcomp read-check` and MCP `bcomp_read_check` both return a 1-line `HIT: unchanged since turn N (sha256 match, skip re-reading ~M tokens)` stub, honor `--force` / `force: true` verbatim overrides (`FORCE`), and immediately return `CHANGED` on a 1-byte same-length file modification.

### Live Benchmark (Anonymized)
- **Large mixed-language repo (`2,989` indexed source files, `--budget 4000`):**
  - **Cold:** `564.9 ms` (full walk, outline/import extraction, dependency graph, 200-commit git index, cache write).
  - **Warm (5 runs):** **`10.8 ms`–`12.1 ms`** (`<15 ms` target met with full 2,989-file `stat` freshness verification and zero subprocesses).
  - **Token Savings:** `108,719 -> 3,980 / 4,000 tok` (**`-96.3%`** vs reading the 4 matched target files in full; includes 12 covering tests and 5 recent commits).
- **Small Blood repo (`16` indexed files, `--budget 1200`):**
  - **Cold:** `30.9 ms` · **Warm:** **`0.3 ms`** · **Token Savings:** `62,227 -> 1,183 / 1,200 tok` (**`-98.1%`**).

---

## Slice 1 Summary (`bcomp filter`, `bcomp run --`, `bcomp filter-bench`)

### Implemented
- **Pure-Blood `<1 ms` Output Compressors (`filter.blood`):**
  - `bcomp filter [--kind auto|test|git|build|json|snapshot|search|mcp|generic|vitest|tsc|ci|docker|blood] [--max-lines N] [--save-raw-dir PATH] [--cmd "..."] [--file PATH]` (reads stdin by default or `--file`).
  - Instant kill switch: `BCOMP_OFF=1` passes exact raw bytes through with zero alteration (including non-UTF-8 bytes).
  - Short outputs (`<= 600` bytes) and incompressible outputs pass through verbatim with zero overhead and zero inflation.
  - Auto-classifier (`--cmd` hint + output sniffing) across all 5 specialized modes:
    - **`test`:** collapses passing test lines, dots, and progress chatter into a 1-line summary while preserving 100% of failing test names, `LIVE-FAIL`, assertion diffs, tracebacks, and final summaries.
    - **`git`:** preserves changed file headers, hunk headers, and added/removed lines with bounded context; collapses lockfile, generated, and minified hunks with exact line/byte counts; groups noisy untracked lists in `git status`; compacts verbose `git log` entries.
    - **`build`:** strips compile/download/invocation progress chatter, deduplicates repeated cascaded diagnostics (`(repeated xN)`), and preserves 100% of unique `file:line:col` errors, warnings, and code snippets.
    - **`json` / `jsonl`:** summarizes large repeated arrays and JSONL streams into count + keys + head/tail samples while preserving 100% of error/status fields and error records.
    - **`generic`:** strips ANSI CSI/OSC escape codes, resolves `\r` progress bar rewrites, collapses consecutive duplicate lines (`(xN)`), and preserves head + 100% of error/failure/traceback/assertion/panic/denied/`EPERM`/exit-code lines + tail.
  - **Zero-dropped-error invariant + raw-log escape hatch:** whenever output is compressed, saves the exact untouched raw bytes under `--save-raw-dir` (default temp dir) and appends `[bcomp: <raw_tok> -> <out_tok> tok (-<pct>%) | raw: <path>]`.
- **Transparent Wrapper Mode (`bcomp run [--session ID] -- <cmd> [args...]`):**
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
