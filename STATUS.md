# bcomp Status

- **Toolchain:** Blood `0.0.23`
- **Status:** **Round-2 Production Hardening & Torture Suite Complete** — Slice 0 -> Slice 3 + native `<1 ms` Claude hook (`bcomp hook`), Codex `exec` unwrapping, secret redaction + 24h raw-log GC (`bcomp gc`), and `8/8` adversarial torture suite verified

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & 4-layer architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bcomp audit` read-only Claude/Codex session & Turn-0 token profiler | Done | Streaming Blood JSONL scanner (`audit.blood`, `main.blood`, `audit_tests.blood`); `0` lint findings, release binary scans multi-GB logs at `~1.1 GB/s` |
| **Slice 1:** `bcomp filter` `<1 ms` shell/test/diff/build/json output compressor + `bcomp run --` + `bcomp filter-bench` | Done | Pure-Blood compressors (`filter.blood`, `filter_bench.blood`, `filter_tests.blood`); `0` lint findings, `19/19` tests passing, `22/22` adversarial failure cases (`0` dropped errors), sub-millisecond `p50`/`p95` latency on 83.8k replayed shell calls |
| **Slice 2:** `bcomp pack` `<15 ms` hard-budgeted task capsule compiler + duplicate-read blocker + MCP | Done | Pure-Blood symbol/dependency graph, split `.idx`/`.det` binary cache (`pack.blood`), per-session read cache (`read_cache.blood`), and stdio JSON-RPC 2.0 MCP server (`mcp.blood`); `0` lint findings, `26/26` tests passing, `~10.8 ms` warm pack on a ~3k-file repo (`-96.3%` tokens) |
| **Slice 3:** Just-In-Time rule injector (`bcomp rules`) + read-only Turn-0 profiler (`bcomp turn0-plan`) + 3-stream replay benchmark (`bcomp bench`) | Done | Pure-Blood JIT rule engine (`rules.blood`), Turn-0 slimmer profiler (`turn0.blood`), 3-stream historical replay benchmark (`bench.blood`), MCP `bcomp_rules_match`, and unit suite (`rules_tests.blood`); `0` lint findings, `39/39` tests passing, `4/4` Round-1 torture checks passing, `<1 ms` rule match & `0` prefix-cache busts |
| **Round-2 Hardening:** Native `<1 ms` Claude Code hook (`bcomp hook`), Codex `exec` wrapper unwrapping, secret redaction + 24h raw-log GC (`bcomp gc`), and `8/8` adversarial torture suite | Done | Pure-Blood fail-open hook (`hook.blood`), Codex `exec` envelope unwrapping + single-pass `>1 MB` log streaming + secret redaction + `bcomp gc` (`filter.blood`), and Round-2 torture suite (`torture.blood`, `torture_tests.blood`); `0` lint findings, `44/44` tests passing, **`8/8` torture checks passing** (`16.1 ms` on 10 MB log bomb, `-99.9%`), Codex `exec` compression jumped **`-27.4%` -> `-51.6%`** |

---

## Round-2 Production Hardening & Torture Suite Summary (`bcomp hook`, `bcomp gc`, Codex `exec` Unwrapping)

### Implemented
- **Native `<1 ms` Fail-Open Claude Code Hook (`hook.blood`):**
  - CLI: `bcomp hook --event PreToolUse|PostToolUse|UserPromptSubmit [--rules PATH] [--cache-dir PATH] [--raw-dir PATH] [--budget 800]`.
  - Reads Claude Code hook JSON from `stdin` via zero-copy `std.json.Cursor` and emits valid Claude Code `hookSpecificOutput` JSON to `stdout`:
    - **`UserPromptSubmit` / `PreToolUse`:** runs `bcomp rules match` (against `tool_input.file_path`, `tool_input.command`, or prompt text + path-like prompt tokens) and `bcomp read-check` (for `Read` / `read_file` / `code_read` calls), emitting `hookSpecificOutput.additionalContext` only when matched (empty stdout / exit `0` when nothing matched).
    - **`PostToolUse`:** compresses noisy `Bash` tool responses at `--boundary tool-result`, saving redacted `0600` raw escape logs under `--raw-dir`.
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
  - CLI: `bcomp pack --repo PATH --task "..." [--files f1,f2] [--budget 4000] [--cache-dir PATH] [--json]`.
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
