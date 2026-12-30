# Rust

[Back to Build tools](README.md)

`cargo` builds, tests and manages packages, which are called crates. `rustup` installs the compiler.

| File | Is |
|---|---|
| `Cargo.toml` | What you asked for |
| `Cargo.lock` | Exact versions and checksums. **Commit it** |
| `rust-toolchain.toml` | The compiler version for this project |

`serde = "1.0.200"` means `^1.0.200`: any 1.x from there up. Only the lock file pins it.

## The CI build

```bash
cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-features
cargo build --locked --release
```

`--locked` fails if `Cargo.lock` is out of date. Without it, CI can quietly take newer crates.

## Daily commands

| Command | Use |
|---|---|
| `cargo check` | Check for errors without building. Much faster |
| `cargo run -- --port 8080` | Build and run with arguments |
| `cargo test login` | Tests with `login` in the name |
| `cargo test -- --nocapture` | Show printed output |
| `cargo build --release` | Optimised build in `target/release/` |
| `cargo add serde --features derive` | Add a crate |
| `cargo update -p serde` | Update one crate in the lock file |
| `cargo update --dry-run` | See what would change |
| `cargo tree` | Dependency tree |
| `cargo tree -i openssl-sys` | Show who brings in a crate |
| `cargo tree -d` | Crates present in several versions |
| `cargo build --timings` | Report on what is slow |
| `cargo clean` | Delete `target/`, which grows large |

## Pin the compiler

`rust-toolchain.toml`:

```toml
[toolchain]
channel = "1.97.0"
components = ["rustfmt", "clippy"]
```

`rustup` installs this version by itself when you run `cargo` in the folder.

## Release settings

In `Cargo.toml`:

```toml
[profile.release]
lto = "thin"
codegen-units = 1
strip = "symbols"
overflow-checks = true
```

`overflow-checks` is off by default in release builds, so numbers wrap round in silence. Turn it on for money, sizes and blockchain code.

## Private registry

`.cargo/config.toml`:

```toml
[registries.acme]
index = "sparse+https://nexus.example.com/repository/cargo-hosted/"

[source.crates-io]
replace-with = "nexus"

[source.nexus]
registry = "sparse+https://nexus.example.com/repository/cargo-group/"
```

```bash
export CARGO_REGISTRIES_ACME_TOKEN="$TOKEN"      # never in the file
cargo publish --registry acme --dry-run
```

In `Cargo.toml`, `publish = ["acme"]` stops a private crate from going to the public registry by mistake.

## Security checks

Install fixed versions of these tools in CI.

| Command | Does |
|---|---|
| `cargo audit` | Known vulnerabilities in `Cargo.lock` |
| `cargo audit bin target/release/app` | The same for a binary built with `cargo auditable` |
| `cargo deny check` | Vulnerabilities, licences, banned crates, allowed sources |
| `cargo auditable build --release` | Writes the crate list into the binary, so scanners can read it |
| `cargo geiger` | Counts `unsafe` code in your dependencies |
| `cargo vet` | Records which crates your team has reviewed |

`deny.toml`:

```toml
[advisories]
ignore = [
  { id = "RUSTSEC-2023-0071", reason = "Not reachable: no private key operations. SEC-210, review 2027-03-31" },
]

[licenses]
allow = ["MIT", "Apache-2.0", "BSD-3-Clause", "ISC", "Unicode-3.0"]

[bans]
multiple-versions = "warn"
wildcards = "deny"

[sources]
unknown-registry = "deny"
unknown-git = "deny"
```

- **`build.rs` and procedural macros run code on the build machine.** A bad crate can read CI secrets. Give the build step none.
- A normal release binary carries no crate list, so image scanners report **nothing** and it looks clean. Use `cargo auditable`, or scan `Cargo.lock` with `trivy fs`.
- Put `#![forbid(unsafe_code)]` at the top of crates that do not need `unsafe`.

## In a container

```dockerfile
# syntax=docker/dockerfile:1
FROM rust:1.97-slim-bookworm AS build
WORKDIR /src
COPY . .
RUN --mount=type=cache,target=/usr/local/cargo/registry --mount=type=cache,target=/src/target \
    cargo build --locked --release && cp target/release/app /app

FROM gcr.io/distroless/cc-debian12:nonroot
COPY --from=build /app /app
EXPOSE 8080
ENTRYPOINT ["/app"]
```

The copy is in the same `RUN`, because a cache mount is not part of the image.

Build and final image must use the same Debian version. For a fully static binary, build for `x86_64-unknown-linux-musl` and use `distroless/static`.

## Problem to fix

| Message | Fix |
|---|---|
| `cannot update the lock file ... because --locked was passed` | Run `cargo check`, commit `Cargo.lock` |
| `linker 'cc' not found` | Install `gcc` or `build-essential` |
| `failed to run custom build command for openssl-sys` | Install `libssl-dev` and `pkg-config`, or use the `rustls` feature and drop OpenSSL |
| `requires rustc 1.xx or newer` | Update `rust-toolchain.toml` |
| `GLIBC_2.xx not found` | Built on a newer system than it runs on. Match the images or use musl |
| `signal: 9, SIGKILL` during the build | Out of memory: `cargo build -j 2` |
| Slow CI | Cache `~/.cargo/registry` and `target/`, use `sccache`, run `cargo check` first |
