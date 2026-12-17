# AGENTS.md

- Do not preserve backward compatibility. Remove obsolete paths instead of adding compatibility layers, fallbacks, or migrations.
- Choose the simplest implementation that fully meets the current requirements. Avoid speculative abstractions, configuration, and indirection.
- Grow the system in layers. Start from the smallest version that works end to end, and add each new capability on top of a product that already works. Never trade a working product for unfinished complexity.
- Keep components modular and concerns clearly separated.
- Prefer established, well-maintained libraries when they reduce overall complexity or improve reliability. Do not reimplement common functionality without a clear reason.
- Lean on the dependencies already in the project before writing your own implementation or adding packages. Do not assume a library lacks a capability without checking its documentation and types.
- Make architectural decisions for the long term. Do not accept a stopgap that only works for now and is meant to be replaced later.

## Commands

Local gate before a pull request:

```bash
npx --yes @taplo/cli@0.7.0 fmt --check
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo clippy -p corx -p corx-worker --target wasm32-unknown-unknown -- -D warnings
cargo test --workspace --all-features
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --all-features
cargo deny check
```

Black-box conformance suite (same cases against both editions; the
worker run needs Node and uses wrangler 4.164.0 through `npx`; the
wrangler build installs the pinned worker-build into `target/worker-build`):

```bash
crates/corx-conformance/run.sh native
crates/corx-conformance/run.sh worker
```

`docs/` is local-only and gitignored; never commit it.

Run the URL corpus against a deployment (reports only, never gates):

```bash
just corpus <base-url>
```

Fuzz one target locally (needs the pinned nightly toolchain and cargo-fuzz):

```bash
cargo +"$(cat .github/nightly-toolchain)" fuzz run <target> --target aarch64-apple-darwin -- -max_total_time=60
```

TOML is formatted by taplo (`.taplo.toml`, aligned `=`); keep `taplo fmt --check` green.
