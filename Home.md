Welcome to the rad-rust wiki!

# Build Instructions

Use a partial clone to avoid absolutely destroying your disk space:

```bash
git clone --recurse-submodules --shallow-submodules --filter='blob:none' git@github.com:rad-rust/rust.git
```

See build instructions in [Rust docs](https://rustc-dev-guide.rust-lang.org/building/how-to-build-and-run.html). When setting up your build, make sure to select `Compiler` during `./x setup`, and make sure that this line is in your `bootstrap.toml`:

```toml
[llvm]
download-ci-llvm = false
```