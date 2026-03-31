Welcome to the bux2 wiki!

This wiki details the usage and configuration for the `bux2` cli and `bux2.toml` config format.

- [About the project](https://github.com/kaden126/bux2/wiki/Home/#project)

- [Links](https://github.com/kaden126/bux2/wiki/Home/#links)

- [Install](https://github.com/kaden126/bux2/wiki/Home/#install)

# Project
Some information about what `bux2` is.

`bux2` is a lightweight wrapper for the [`build2`](https://build2.org) build system. More specifically, the C++ `build2` build system. While `build2` supports C, and has extensions for `rust`, `bash`, and more, `bux2` focuses on just C++.

## Why is this a thing?
`bux2` is written because `build2` has potential to be the `cargo` that C++ has been missing for *a long time*. Built-in module support (even `import std;`!), package management, and testing make `build2` an enticing alternative to long-time industry standards like `cmake`. 

However, `build2` has one feature that acts as a roadblock for many would-be users: the configuration language.
`build2`'s `buildfile` language is concise, cross-platform, and descriptive, at the cost of readabillity. 

Configuration is also split across several files, which causes repetition of information. Problems arise when configurations aren't changed across every file.

`bux2`'s `bux2.toml` unifies and simplifies the interface, generating many `build2` files from a single TOML file.

# Links

Some helpful `bux2` related links:
- [crate](https://crates.io/crates/bux2)

- [repository](https://github.com/kaden126/bux2)

- [this wiki](https://github.com/kaden126/bux2/wiki/Home)

- [releases + binaries](https://github.com/kaden126/bux2/releases)

> Coming soon: docs.rs!

# Install
Install bux2 from source with [cargo](https://github.com/rust-lang/cargo):
```
cargo install bux2 --locked
```
Install prebuilt binary with [cargo-binstall](https://github.com/cargo-bins/cargo-binstall):
```
cargo binstall bux2
```
Or, download a prebuilt binary from the [releases](https://github.com/kaden126/bux2/releases) page.