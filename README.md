# bloodbench

A tiny [hyperfine](https://github.com/sharkdp/hyperfine) clone written in [Blood](https://blood-lang.org/),
the pre-alpha systems language. Built on 2026-12-30 against **Blood
0.0.28**. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodbench [OPTIONS] 'COMMAND' ['COMMAND'...]
  --runs N      timed runs per command (default 5)
  --warmup N    untimed warmup runs per command (default 1)
  -h, --help    this help
  -V, --version version
```

```sh
bloodbench 'sleep 0.1'
bloodbench --runs 10 --warmup 2 'grep -r TODO src' 'rg TODO src'
```

Each command runs through the host shell with output captured and
discarded. Reports runs, min, mean, median, max, and population
stddev; with several commands it also prints how many times faster
the fastest mean is than each other command. Exit code is 1 if any
timed run exited nonzero (the timings are still shown).

All statistics are computed in integer nanoseconds — no floating
point anywhere. Stddev scales deviations down by 1024 before squaring
to avoid `u64` overflow, so it is accurate to about a microsecond.

## Limits

- No `--prepare`/`--cleanup`, parameter scans, export formats
  (JSON/CSV/Markdown), or outlier detection like hyperfine.
- Shell startup time is included in every measurement.
- Timings include process spawn; for sub-millisecond commands the
  numbers mostly measure the shell.

## Build

```sh
blood check && blood test && blood build   # produces ./bloodbench
```

MIT licensed; see `LICENSE`.
