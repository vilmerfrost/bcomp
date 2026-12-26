# bcomp Status

- **Toolchain:** Blood `0.0.23`
- **Status:** **Slice 0 (`bcomp audit`) Complete** — ready for **Slice 1 (`bcomp filter`)**

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & 4-layer architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bcomp audit` read-only Claude/Codex session & Turn-0 token profiler | Done | Streaming Blood JSONL scanner (`audit.blood`, `main.blood`, `audit_tests.blood`); `0` lint findings, `6/6` tests passing, release binary scans multi-GB logs at `~1.1 GB/s` |
| **Slice 1:** `bcomp filter` `<1 ms` shell/test/diff output compressor + `bcomp run --` + `filter-bench` | Next | Targets #1 measured leak (`Bash` + `exec` outputs) across Claude & Codex with 0 dropped errors + raw-log escape hatch |
| **Slice 2:** `bcomp pack` `<15 ms` hard-budgeted task capsule compiler + duplicate-read blocker + MCP | Planned | Targets #2 measured leak (`Read` / `code_read` + repeated same-file reads) |
| **Slice 3:** Just-In-Time rule injector (`bcomp rules`) + slim Turn-0 + replay benchmark (`bcomp bench`) | Planned | Targets #3 measured leak (Claude Turn-0 gap) while preserving `96%+` prompt cache hits |

## Slice 0 Summary (`bcomp audit`)

### Implemented
- **Streaming JSONL scanner (`audit.blood`):**
  - Read-only recursive discovery for Claude (`~/.claude/projects/**/*.jsonl`) and Codex (`~/.codex/sessions/**/*.jsonl`) with `--claude-dir`, `--codex-dir`, `--days N`, `--limit N`, and `--json`.
  - Streams each file through one reusable 256 KB buffer (`std.sys.Fs.open` + `read_some` + `Bytes.consume`) and parses each line with zero-copy `std.json.Cursor`.
  - Deduplicates Claude multi-block `assistant` records by `message.id` (counting usage once while still scanning all `tool_use` blocks) and Codex dual `token_usage_record` + `event_msg:token_count` emissions (preferring `token_usage_record` with deduplicated `token_count` fallback).
  - Computes Turn-0 footprint percentiles (`p50`, `p90`, `p95`, `max`, `mean`), total/uncached/cache-create/cache-read/output tokens, cache-hit %, compaction & context-limit stop counts, top-15 tools by estimated output token volume, and per-session repeated-file-read waste (`Read`, `read_file`, `code_read`).
  - Inventories local static config & hook sizes/counts (following symlinks for config files/skills) without ever reading or printing secrets or file contents.
- **CLI (`main.blood`) & Tests (`audit_tests.blood`):**
  - `bcomp audit`, `--version`, `--help`, human-readable report, and `@derive(std.Json)` `--json` output.
  - Synthetic fixture tests covering Claude & Codex Turn-0 stats, dedup, cache math, tool volume, repeated reads, compactions, malformed lines, `--limit`, top-15 truncation, symlinked config/hooks, secret non-leakage, and JSON round-trip.

### Key Takeaways Driving Slice 1 & Slice 2
- Live 14-day profiling confirmed the exact waste profile predicted in `DESIGN.md`:
  - **High Turn-0 static context** (especially when large instruction files, many hooks, and full tool schemas load upfront) dominates initial session footprint.
  - **Shell & file-read tool outputs** dominate per-turn context growth (`Bash` / `exec` and full-file `Read` calls account for the vast majority of tool-result token volume).
  - **Repeated same-file reads within a single session** waste millions of tokens across a substantial share of sessions.
- This directly motivates **Slice 1 (`bcomp pack`)** to replace repeated full-file exploration with a compact symbol/outline capsule and **Slice 2 (`bcomp rules` + `bcomp filter`)** to shrink Turn-0 overhead and noisy shell outputs while preserving prompt-cache stability.
