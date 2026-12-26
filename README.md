<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bcomp" height="56">
</picture>

bcomp profiles and compiles context windows for AI coding agents in a single native [Blood](https://blood-lang.org) binary, without forking any IDE, CLI, or harness. It audits where agent tokens actually burn, compresses noisy tool outputs with zero dropped errors, packs hard-budgeted task capsules, and injects rules just-in-time while keeping prompt-cache prefixes intact.

Early work: the read-only streaming session and Turn-0 token auditor (`bcomp audit`) is in place (Slice 0). Output compression (`bcomp filter`), task capsule packing (`bcomp pack`), and just-in-time rules (`bcomp rules`) are next.

## Slice 0 numbers

Median of 5 rounds on Apple Silicon macOS with a 587 KB release binary (Blood 0.0.23) scanning a 230 MiB synthetic 50-session Claude JSONL corpus, read-only. Shorter bars are better. Each panel uses its own scale.

<!-- picture -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/numbers-dark.svg">
  <img src="docs/numbers-light.svg" alt="230 MiB JSONL audit (50 sessions): bcomp 176 ms (1.3 GiB/s), python3 562 ms (410 MiB/s). Peak memory (RSS): bcomp 2.8 MiB, python3 15.2 MiB." width="760">
</picture>
<!-- end picture -->

`bcomp audit` ran 3.2× faster at 1.3 GiB/s with 5.4× lower peak memory than an equivalent streaming `python3` (`json.loads`) scanner, using one reusable 256 KB buffer and zero-copy JSON scanning. Against a 4.24 GB multi-provider archive (1,559 sessions), it scanned end-to-end in 3.95 s (~1.07 GB/s) with zero malformed lines. Output compression and capsule benchmarks follow in Slices 1–2.

## Build

```sh
blood check && blood test          # needs Blood 0.0.23
blood build --release -o bcomp     # builds a ~590 KB native binary
```

Run `./bcomp audit` to profile local Claude (`~/.claude/projects`) and Codex (`~/.codex/sessions`) transcripts read-only, or `./bcomp --help` for options (`--days`, `--limit`, `--json`, `--claude-dir`, `--codex-dir`).

[Architecture](DESIGN.md) · [Plan](PLAN.md) · [Status](STATUS.md)

## License

[MIT](LICENSE).
