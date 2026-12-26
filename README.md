# bcomp

**Dynamic context-window compiler for AI coding agents, written in Blood.**

`bcomp` audits where agent tokens actually burn, compiles `<15 ms` hard-budgeted task capsules, injects rules just-in-time without breaking prompt caching, and compresses noisy tool outputs in `<1 ms` with zero dropped errors.

See [DESIGN.md](DESIGN.md), [PLAN.md](PLAN.md), and [STATUS.md](STATUS.md).

## Quickstart

```sh
blood check
blood test
blood build --release
```
