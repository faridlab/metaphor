# metaphor (crate)

> Type: **`crate`**: the `metaphor` crate name on crates.io. Today it is a placeholder (`src/lib.rs` holds no API, only a smoke test); the Metaphor CLI and plugins live in their own repos (`metaphor-cli`, `metaphor-plugin-*`).

## Rules

- Do not add code here without an owner decision on what this crate is for; anything published under this name is public and permanent on crates.io.
- Keep `Cargo.toml` self-describing (pinned direct versions, no workspace inheritance) so it stays publishable on its own.
- **MUST** read the target repo's own `CLAUDE.md` before editing another repo; the more local one wins.
- Rust rules NS01 to NS12: [`docs/handbook/rust-rules.md`](https://github.com/faridlab/metaphora/blob/main/docs/handbook/rust-rules.md) in metaphora.
