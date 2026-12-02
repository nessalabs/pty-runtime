# pty-runtime

A Rust library that runs programs inside terminals (PTYs) and keeps them alive
while clients come and go. A client can leave, come back later, and pick up the
output from where it stopped. An optional headless terminal (Ghostty) keeps the
current screen, so a new client can draw it straight away.

**Status:** work in progress. No platform is supported yet. macOS arm64 and
Linux x86_64 are the candidates; macOS x86_64 and Linux arm64 are untested. See
the [platform table](docs/README.md#platform).

## Get started

You need Python 3.9+, a C compiler and Rust 1.85+.

```sh
python3 scripts/gate.py               # the full check: builds, lints, tests
cargo test --no-default-features      # quick test without the Ghostty terminal
```

The gate downloads pinned, checksum-verified Zig and Ghostty and builds the
native library into a cache the first time. To do only that step, run
`python3 scripts/native/bootstrap.py`.

## Use it

Make one `Runtime` on the main thread before you start any other threads, and
keep it for as long as its sessions should live. Start a session with
`SessionOptions::raw(size)` for bytes only, or
`SessionOptions::projected(TerminalConfig::new(size))` to also keep the screen.
[Embedding guidance](docs/usage.md) covers the rest.

## Learn more

- [State atlas](docs/state/README.md): how sessions, replay and recovery work.
- [Docs hub](docs/README.md) and [features](docs/features/README.md).
- [What we have verified](docs/verification.md).
- [Coding standards](coding_standards.md) and [AGENTS.md](AGENTS.md).
- [Experiments](experiments/README.md): early test programs, not proof the
  runtime is finished.
