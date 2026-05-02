Welcome to the rad-rust wiki!

# Build Instructions

See [Rust docs](https://rustc-dev-guide.rust-lang.org/building/how-to-build-and-run.html). When setting up your build, make sure to select `Compiler` during `./x setup`, and this is in your `bootstrap.toml`:

```toml
[llvm]
download-ci-llvm = false
```