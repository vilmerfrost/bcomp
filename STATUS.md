# bcomp Status

- **Toolchain:** Blood `0.0.23`
- **Status:** Bootstrapped — ready for **Slice 0 (`bcomp audit`)**

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & 4-layer architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bcomp audit` read-only Claude/Codex session & Turn-0 token profiler | Next | Measure exact Turn-0, exploration, repeated-read, and tool-output waste |
| **Slice 1:** `bcomp pack` `<15 ms` hard-budgeted task capsule compiler + MCP | Planned | `pkg/tree_sitter` + `pkg/graph` + `pkg/git` + `pkg/bsqlite` + `pkg/mcp` |
| **Slice 2:** Just-In-Time rule injector (`bcomp rules`) + `<1 ms` output compressor (`bcomp filter`) | Planned | Cache-safe tail injection + zero dropped errors |
| **Slice 3:** Historical replay benchmark (`bcomp bench`) & rollout behind `BCOMP_OFF=1` | Planned | Prove token drop + higher rule adherence across 50 real tasks |
