# Rust Frontend Notes

- Build and install `brew-rs` through `./bin/brew vendor-install brew-rs`.
- Keep the vendored binary at `Library/Homebrew/vendor/brew-rs/brew-rs`.
- `brew.sh` should stay a thin gate and dispatch layer.
- Prefer reusing existing Homebrew Ruby and Bash behavior for correctness in v1 instead of mirroring complex logic in Rust.
- Respect existing Homebrew cache, Cellar, Caskroom, logs, temp, and metadata paths.
- Keep Rust command entrypoints in `src/commands/` with one file per command where practical.
- Before running `rake`, prepend `Library/Homebrew/vendor/portable-ruby/current/bin` to `PATH` and install `rake` there if it is missing.
- Run `./bin/brew vendor-install brew-rs` to vendor the binary locally.
- Run `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, and `cargo test --locked` from `Library/Homebrew/rust/brew-rs`.
- Use `BREW_RS_STAGE_REPOSITORY=/path/to/Homebrew rake stage` to stage into another checkout.
- Use `rake benchmark` for Ruby vs Rust benchmarks.
- Use `rake benchmark:check` for the CI benchmark gate.
- Run `./bin/brew typecheck` and `./bin/brew lgtm` for repo-wide verification.
- Outside the default prefix, benchmarks should cover read commands and skip mutating commands.
