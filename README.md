<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bcomp" height="56">
</picture>

bcomp profiles and compiles context windows for AI coding agents in a single native [Blood](https://blood-lang.org) binary, without forking any IDE, CLI, or harness. It audits where agent tokens actually burn, compresses noisy tool outputs with zero dropped errors, packs hard-budgeted task capsules, and injects rules just-in-time while keeping prompt-cache prefixes intact.

## What it does

| Command | What you get |
|---|---|
| `bcomp run -- <cmd>` | Runs a command and prints compressed output. Error lines and the exit code are kept. |
| `bcomp filter` | Compresses test, git, build, JSON, search, snapshot and MCP output from stdin or a file. Plain pipes pass through verbatim unless you add `--boundary tool-result`. |
| `bcomp pack --task "..."` | Packs the files, callers, tests and commits a task needs into a hard token budget (4,000 by default). |
| `bcomp rules match` | Prints only the rules that match the file or command at hand. |
| `bcomp read-check` | Tells an agent when a file it already read has not changed. |
| `bcomp audit`, `bcomp bench` | Show where the tokens in your local transcripts went. Read-only. |
| `bcomp hook`, `bcomp mcp` | Plug the same features into Claude Code hooks or any MCP client. |

`bcomp run` stays out of the way when it should:

- Pack ranking adds 125 points for two distinct exact basename tokens or 250 for three or more, before test and documentation penalties. Directory and extension matches do not count toward this bonus.
- **Machine output.** Within the capture limit, stdout passes through verbatim for a JSON object or array, NDJSON (two or more nonblank object or array lines), or data containing a NUL byte or the command has `--json` or `--porcelain`. `--force-compress` turns this off.
- **Memory is capped.** Each stream keeps at most 32 MiB in RAM. Set `--max-capture-bytes N` to change it. The head and tail are kept and the command still runs to the end.
- **A read-only `TMPDIR` is fine.** The raw log is skipped, with no extra noise, and the exit code is unchanged. Where raw logs can be saved, secrets are redacted and the file mode is `0600`.
- **`BCOMP_OFF=1`** passes the wrapped command through untouched.

`./bcomp torture-check --all` runs 15 adversarial checks on these promises (`15/15` pass).

## Audit numbers

Median of 5 rounds on Apple Silicon macOS with a 587 KB release binary (Blood 0.0.23) scanning a 230 MiB synthetic 50-session Claude JSONL corpus, read-only. Shorter bars are better. Each panel uses its own scale.

<!-- picture -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/numbers-dark.svg">
  <img src="docs/numbers-light.svg" alt="230 MiB JSONL audit (50 sessions): bcomp 176 ms (1.3 GiB/s), python3 562 ms (410 MiB/s). Peak memory (RSS): bcomp 2.8 MiB, python3 15.2 MiB." width="760">
</picture>
<!-- end picture -->

`bcomp audit` ran 3.2× faster at 1.3 GiB/s with 5.4× lower peak memory than an equivalent streaming `python3` (`json.loads`) scanner, using one reusable 256 KB buffer and zero-copy JSON scanning. Against a 4.24 GB multi-provider archive (1,559 sessions), it scanned end-to-end in 3.95 s (~1.07 GB/s) with zero malformed lines. [Status](STATUS.md) has the compression and capsule numbers.

## Build

```sh
blood check && blood test          # needs Blood 0.0.25
blood build --release -o bcomp     # builds a ~2.4 MB native binary
```

Run `./bcomp audit` to profile local Claude (`~/.claude/projects`) and Codex (`~/.codex/sessions`) transcripts read-only, or `./bcomp --help` for options (`--days`, `--limit`, `--json`, `--claude-dir`, `--codex-dir`).

[Architecture](DESIGN.md) · [Plan](PLAN.md) · [Status](STATUS.md)

## License

[MIT](LICENSE).
