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

## Slice 0 — Read-Only Session & Turn-0 Token Auditor (`bcomp audit` — NEXT)
**Goal:** Build a blazing-fast pure-Blood read-only profiler (`bcomp audit`) that reads local Claude (`~/.claude/projects/**/*.jsonl`) and Codex (`~/.codex/sessions/**/*.jsonl`) transcripts + local hook/rule sizes and outputs an exact, actionable breakdown of where tokens actually burn.

### 0.1 Streaming JSONL Session Scanner (`audit.blood`)
- Walk session directories (`--claude-dir`, `--codex-dir`, `--days N`, `--limit N`, `--json`) cleanly and read-only.
- Parse real Claude and Codex JSONL event records in Blood (handling large multi-MB transcripts cleanly without blowing RAM):
  - **Turn-0 footprint:** `input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens` on first turn per session (p50, p90, p95, max).
  - **Per-turn growth & total session spend:** total input/cache/output tokens, turns per session, and sessions hitting context compaction or context-limit stops.
  - **Tool-call bloat breakdown:** aggregate exact character/estimated-token volume by tool name (`Read`, `Bash`, `Grep`, `Glob`, `Edit`, MCP tools, etc.) and identify the top waste sources (e.g., giant file reads, noisy shell outputs, repeated reads of the same file in one session!).
  - **Repeated-read waste detector:** count how many times the exact same file path is read multiple times inside a single session.
  - **Static config/hook inventory:** measure sizes of local instruction files (`CLAUDE.md`, `AGENTS.md`, skills count, hook count per lifecycle event) without printing secrets or file contents.

### 0.2 Verification & Live Audit Report
- `blood check`, `blood test` (unit tests with synthetic Claude + Codex JSONL fixtures covering Turn-0, cache tokens, tool outputs, repeated file reads, malformed lines), and `blood build --release`.
- Run `./bcomp audit --days 14` live on real local transcripts (keep any personal output out of git; summarize anonymized aggregate numbers cleanly in the run report).

---

## Slice 1 — `<15 ms` One-Shot Task Capsule Compiler (`bcomp pack` + MCP)
**Goal:** Replace 10–25 turns of raw file exploration with one hard-budgeted (`--budget N`) ~3k–5k token Blood capsule usable immediately across Claude, Codex, Gemini, Muse, and Droid.

- Use `pkg/tree_sitter` + `pkg/graph` + `pkg/git` + `pkg/bsqlite` to build a cached repo symbol/import/test graph.
- Given `--repo PATH --task "..." --budget 4000` (and optional `--files ...`):
  - Rank relevant files, extract function/class signatures (not full bodies), direct callers/callees, covering test files, and last 3 git commits touching those files.
  - Pack strictly within `--budget` tokens with deterministic priority ordering.
- Expose `bcomp_pack` over `pkg/mcp` (`mcp.stdio`) so any agent can call it with zero edits to target repos or T3 Code.

---

## Slice 2 — Just-In-Time Rule Injector (`bcomp rules`) & `<1 ms` Output Compressor (`bcomp filter`)
**Goal:** Shrink Turn-0 rule/hook bloat while raising rule adherence, and compress noisy test/diff/build outputs by 80–95%.

- **JIT Rule Engine (`bcomp rules`):**
  - Declarative rule index (`rules.toml` / markdown frontmatter: `id`, `globs`, `commands`, `priority`, `body`).
  - Sub-1ms matcher invoked from `PreToolUse` / `UserPromptSubmit` injecting ONLY the 2–4 matching rules right before the action (with per-session dedup so the same rule isn't re-injected 10 times).
- **Output Compressor (`bcomp filter`):**
  - Specialized `<1 ms` Blood compressors for `unittest`/`pytest`, `git diff`/`git status`, `blood check`/`cargo`/`tsc`, and generic noisy logs — always saving full raw output to a temp path and preserving 100% of error lines.

---

## Slice 3 — Historical Replay Benchmark (`bcomp bench`) & Live Rollout
**Goal:** Prove measurable token reduction, fewer `context_limit` stops, and higher rule adherence across 50 real historical tasks before enabling by default behind `BCOMP_OFF=1`.
