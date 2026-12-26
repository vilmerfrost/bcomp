# bcomp Architecture & Design

## Core Thesis

Shrink AI agent context bloat **without forking any IDE, CLI, or agent harness** — using **one `<15 ms` native Blood `0.0.23+` binary** that profiles real token waste, compiles hard-budgeted task capsules, injects rules just-in-time, and compresses noisy tool outputs while preserving **90% prompt-cache prefix stability**.

---

## The 3 Sources of Context Waste

1. **Static Turn-0 Bloat:** Full rulebooks, multi-hook startup dumps, and dozens of unused MCP tool schemas loaded before Turn 1 — burying critical rules in wallpaper and lowering rule adherence.
2. **Turns 1–10 Exploration Waste:** Agents burning 10–25 turns reading full 1,000-line files, broad greps, and docs before editing line 1 — re-sending that entire exploration pile on every subsequent turn until hitting `context_limit`.
3. **Noisy Tool Outputs:** Test runs, build logs, huge diffs, and CLI outputs injecting thousands of lines when only ~15 failing/changed lines matter.

---

## The 4-Layer Architecture

```text
  [Agent Harness / Hooks / MCP Client (Claude, Codex, Gemini, Muse, Droid)]
                                   │
                                   ▼
  ┌───────────────────────────────────────────────────────────────────────┐
  │                   bcomp (ONE Native Blood Binary)                     │
  │                                                                       │
  │  LAYER 1: Read-Only Token Autopsy (`bcomp audit`)                     │
  │    - Scans local Claude (~/.claude/projects) & Codex (~/.codex/       │
  │      sessions) JSONL transcripts + hook configs in milliseconds.      │
  │    - Breaks down exact token spend by: Turn-0 static vs cache-read    │
  │      vs exploration file reads vs tool outputs vs hook injections     │
  │      vs context_limit failures — zero guesswork.                      │
  │                                                                       │
  │  LAYER 2: One-Shot Task Capsule Compiler (`bcomp pack` / MCP)         │
  │    - Uses pkg/tree_sitter + pkg/graph + pkg/git + pkg/bsqlite (<15ms) │
  │      to pack ONLY relevant file outlines/signatures, callers, tests,  │
  │      recent commits, and matching rules under a strict `--budget N`   │
  │      token cap.                                                       │
  │                                                                       │
  │  LAYER 3: Just-In-Time Rule Injector (`bcomp rules`)                  │
  │    - Keeps the top system prompt small & 100% cache-locked (90%       │
  │      prompt cache hit rate).                                          │
  │    - Indexes rules by path glob / tool / command trigger and injects  │
  │      ONLY the 2–4 matching rules right at the bottom of context on    │
  │      PreToolUse / UserPromptSubmit (<1 ms).                           │
  │                                                                       │
  │  LAYER 4: <1 ms Output Compressor (`bcomp filter`) + Replay Bench     │
  │    - Strips 95% passing noise / progress bars / boilerplate from test │
  │      logs, diffs, and CLI output while keeping 100% of failures,      │
  │      changed hunks, and a pointer to the raw saved log.               │
  │    - `bcomp bench` replays real historical tasks side-by-side         │
  │      (stock vs bcomp) to prove token drop & higher rule adherence.    │
  └───────────────────────────────────────────────────────────────────────┘
```

---

## Hard Correctness Invariants

1. **Never break prompt caching:** Static system prefixes stay immutable across turns; dynamic capsules and JIT rules append cleanly at the tail.
2. **Never silently drop an error:** `bcomp filter` preserves 100% of error lines, failing test names, stack frames, non-zero exit codes, and saves the untouched raw output path.
3. **Read-only by default during audit/pack:** Never mutates target repos or session transcripts.
4. **Instant kill switch:** `BCOMP_OFF=1` bypasses all hooks/filters cleanly.
5. **Privacy & public-repo hygiene:** Audit reports redact secrets/tokens and keep private paths/names out of committed repo artifacts.
