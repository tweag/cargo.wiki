`cargo package --workspace` and `cargo publish --workspace` won't do what you expect when run on a fresh workspace that hasn't been published before. For any inter-workspace dependencies, Cargo expects to be able to pull down the dependent crate from the registry, ignoring any path dependency. See https://github.com/rust-lang/cargo/issues/10948.

@jneem and @torhovland are trying to fix this issue. It is part of a bigger issue: https://github.com/rust-lang/cargo/issues/1169. If all goes well, we'll proceed with other tasks there.

Our work is in this branch: https://github.com/tweag/cargo/tree/package-workspace.

# How to reproduce the issue

```bash
cargo test package_workspace
```