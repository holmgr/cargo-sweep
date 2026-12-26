⚠️⚠️ Warning: `cargo-sweep` is currently unmaintained. ⚠️⚠️

The project has issues and is lacking a dedicated maintainer to contribute and/or review contributions from others.

If you're looking for a simpler alternative, check [`cargo-clean-all`](https://github.com/dnlmlr/cargo-clean-all) or [`cargo-storage`](https://github.com/ranger-ross/cargo-storage).

No handover is planned. If you want to keep working on it, fork it and publish it to crates.io under a new name (see [#153](https://github.com/holmgr/cargo-sweep/issues/153#issuecomment-7813618411)).

---

# cargo-sweep

`cargo-sweep` is a Cargo subcommand for deleting old or unused build artifacts from `target/` without doing a full `cargo clean`.

It is useful when you want to:

- shrink large `target/` directories
- avoid bloated CI caches
- clean many Rust projects at once

## Why use it?

`cargo clean` removes everything, `cargo-sweep` lets you clean more selectively.

For example, you can remove artifacts:

- older than a number of days
- not built by currently installed toolchains
- until a `target/` directory drops below a size limit

## Install

```bash
cargo install cargo-sweep
```

After installation, use it as a Cargo subcommand:

```bash
cargo sweep --help
```

## Quick examples

Clean artifacts older than 30 days in the current project:

```bash
cargo sweep --time 30
```

Limit cleanup to one build profile, including cross-compiled artifacts:

```bash
cargo sweep --all --profile release
cargo sweep --time 30 --profile debug
```

Without `--profile`, all profiles are considered. With `--maxsize`, the size
limit applies only to the selected profile.

Preview what would be deleted:

```bash
cargo sweep --dry-run --time 30
```

Clean artifacts not built by currently installed Rust toolchains:

```bash
cargo sweep --installed
```

Keep only artifacts for specific toolchains:

```bash
cargo sweep --toolchains stable,nightly
```

Shrink `target/` until it is below 10 GiB:

```bash
cargo sweep --maxsize 10GiB
```

Clean everything in a specific project:

```bash
cargo sweep --all path/to/project
```

Recursively sweep all Cargo projects under a directory:

```bash
cargo sweep --recursive --time 30 path/to/workspace-root
```

## Timestamp workflow

If you want to keep only artifacts used after a certain point in time:

```bash
cargo sweep --stamp

# run builds, tests, benches, etc.

cargo sweep --file
```

This writes a timestamp marker, then later removes artifacts older than that marker.

## Toolchain behavior

In a `rustup` environment, `cargo-sweep` can identify artifacts from installed toolchains.

If `rustup` is unavailable, it falls back to invoking `rustc` directly.

## Help

For full usage:

```bash
cargo sweep --help
```

Standalone binary help:

```bash
cargo-sweep --help
```

## Alternatives

- `cargo clean` (built-in).
- [`cargo-clean-all`](https://github.com/dnlmlr/cargo-clean-all).
