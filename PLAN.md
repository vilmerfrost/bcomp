# bcomp — Master Execution Plan (Slice 0 -> Slice 3)

> **Purpose:** Self-contained, agent-executable build plan for `bcomp` so any fresh session can pick up the next slice immediately with zero missing context.
>
> **Companion docs:** [DESIGN.md](DESIGN.md) · [STATUS.md](STATUS.md)

---

## Non-Negotiable Rules (Every Slice)
1. **Measure before compressing:** Never guess where tokens go — every optimization must be backed by real transcript measurements from `bcomp audit`.
2. **Protect prompt caching:** Never mutate the static prefix mid-thread; dynamic capsules and JIT rules append at the tail.
3. **Zero dropped errors:** Output compression must preserve 100% of errors, failing assertions, stack traces, and non-zero exit codes, plus emit a raw-log escape hatch path.
4. **Instant kill switch:** `BCOMP_OFF=1` disables all hooks/filtering cleanly.
5. **Public-repo hygiene:** Keep committed code, docs, tests, and fixtures free of private client names, private hostnames, secrets, or personal absolute paths.

---

## Slice 0 — Read-Only Session & Turn-0 Token Auditor (`bcomp audit` — DONE — `c303efd`)
- [x] Pure-Blood streaming JSONL scanner (`audit.blood`) scanning 4.24 GB / 1,559 sessions in `3.95 s` (`~1.07 GB/s`, `0` malformed lines, `6/6` tests, `0` lint findings).
- [x] Real 14-day data proved the exact #1/#2/#3 leaks:
  1. **`Bash` + `exec` shell outputs** (largest raw tool-output sink across both Claude and Codex),
  2. **`Read` / `code_read` full-file reads + duplicate same-file reads**,
  3. **Claude Turn-0 static bloat** (~3x larger than Codex, while keeping `96%+` cache hits intact).

---

## Slice 1 — `<1 ms` Shell / Test / Diff Output Compressor (`bcomp filter` — NEXT)
**Goal:** Attack the #1 measured token leak (`Bash` + `exec` outputs) across both Claude and Codex with a `<1 ms` pure-Blood compressor that strips 80–95% of noisy passing/boilerplate lines while preserving **100% of errors, failing tests, non-zero exit codes, and changed code**, plus a saved raw-log escape hatch path and instant `BCOMP_OFF=1` bypass.

### 1.1 Streaming Blood Output Compressors (`filter.blood`)
- Implement `bcomp filter [--kind auto|test|git|build|json|snapshot|search|mcp|generic|vitest|tsc|ci|docker|blood] [--max-lines N] [--save-raw-dir PATH] [--cmd "..."]` (reads stdin or `--file`, outputs compact result to stdout, preserves exact semantics):
  - **Auto-classifier** (inspects `--cmd` hint + first lines of output):
    - **`test` (`unittest` / `pytest` / `blood test` / `cargo test` / `vitest` / `jest`):** collapses passing test dots/lines & progress chatter into a 1-line summary (`ok: N passed, M failed`), keeps **100%** of failing test names, assertion diffs, tracebacks, `LIVE-FAIL` lines, and final summary.
    - **`git` (`git status` / `git diff` / `git log`):** groups untracked/clean noise, preserves every changed file header + hunk headers + added/removed lines with bounded context, truncates giant lockfile/generated/minified hunks cleanly with exact byte/line counts.
    - **`build` (`blood check` / `tsc` / `rustc` / `cargo` / `clang` / `eslint` / `ruff`):** strips compile progress lines (`Compiling ...`, `Downloading ...`), deduplicates identical cascaded diagnostics, preserves **100%** of unique error/warning file:line:col messages and code snippets.
    - **`json` / `jsonl`:** collapses giant repeated arrays/records into schema + count + head/tail sample while preserving any error/status fields.
    - **`generic`:** strips ANSI escape codes, carriage-return progress bars (`\r`), consecutive duplicate lines (`x47`), and keeps head + all error/warn/fail/exception/panic/traceback/denied/EPERM lines + tail.
- **Zero-dropped-error invariant:** any line matching error/failure/traceback/assertion/denied/signal/non-zero patterns is **never** dropped; whenever output is compressed, save the full untouched raw output under `--save-raw-dir` (default temp dir) and append a 1-line footer: `[bcomp: 14,820 -> 412 tok (-97.2%) | raw: /path/to/raw.log]`.
- **Wrapper mode (`bcomp run [--session ID] -- <cmd> [args...]`):** executes `<cmd>`, captures stdout/stderr, preserves the **exact exit code**, bypasses compression immediately if `BCOMP_OFF=1`, and emits compressed output + raw log path only when output exceeds a small threshold (e.g. `> 600` chars).

### 1.2 Real-Data Replay & Zero-Loss Verification (`filter_bench.blood`)
- Implement `bcomp filter-bench [--claude-dir PATH] [--codex-dir PATH] [--days N] [--limit N]` (read-only):
  - Replays real `Bash` (Claude) and `exec` (Codex) tool outputs from local transcripts through `bcomp filter` in memory and measures:
    - exact before/after token reduction (`%` saved across all calls and per category: test/git/build/generic),
    - p50 / p95 / max latency in `µs` per compression,
    - **error-retention audit:** verifies 100% retention on a curated suite of failing test/compiler/git/runtime outputs (0 dropped failures).

### 1.3 Slice 1 Verification & Exit Gate
- Unit tests (`filter_tests.blood`) covering every compressor mode, ANSI/progress stripping, lockfile hunk collapse, zero-dropped-error invariant across 20+ real failure formats, `BCOMP_OFF=1` passthrough, and `bcomp run --` exit-code fidelity.
- `blood check`, `blood lint`, `blood test`, `blood build --release -o ./bcomp`.
- Run `./bcomp filter-bench --days 14` live on this Mac and record anonymized aggregate savings + latency in `STATUS.md`.

---

## Slice 2 — `<15 ms` One-Shot Task Capsule Compiler (`bcomp pack` + Duplicate-Read Blocker + MCP)
**Goal:** Attack the #2 measured leak (`Read` / `code_read` full-file reads + thousands of duplicate same-file reads) by replacing 10–25 turns of raw file exploration with one hard-budgeted (`--budget N`) ~3k–5k token Blood capsule usable across Claude, Codex, Gemini, Muse, and Droid.

- Use `pkg/tree_sitter` + `pkg/graph` + `pkg/git` + `pkg/bsqlite` to build a cached repo symbol/import/test graph.
- Given `--repo PATH --task "..." --budget 4000` (and optional `--files ...`):
  - Rank relevant files, extract function/class signatures (not full bodies), direct callers/callees, covering test files, and last 3 git commits touching those files.
  - Pack strictly within `--budget` tokens with deterministic priority ordering.
- Add per-session file-read cache/hash check so repeated reads of unchanged files return a 1-line "unchanged since line/turn X" pointer instead of re-dumping 6,000 tokens.
- Expose `bcomp_pack` over `pkg/mcp` (`mcp.stdio`) with zero edits to target repos or T3 Code.

---

## Slice 3 — Just-In-Time Rule Injector (`bcomp rules`), Slim Turn-0 & Live Rollout
**Goal:** Attack the #3 measured leak (Claude's ~3x Turn-0 gap vs Codex) while preserving `96%+` prompt cache hit rates and raising rule adherence, then validate end-to-end before enabling behind `BCOMP_OFF=1`.

- **JIT Rule Engine (`bcomp rules`):** declarative rule index (`id`, `globs`, `commands`, `priority`, `body`) invoked in `<1 ms` from `PreToolUse` / `UserPromptSubmit` injecting ONLY the 2–4 matching rules right at the tail of context (with per-session dedup).
- **Turn-0 Slimmer:** audit & split static instruction/skill/hook dumps while keeping the top cached prefix immutable.
- **Historical Replay Benchmark (`bcomp bench`):** prove total token drop, fewer compactions, and higher rule adherence across real tasks before rollout.
