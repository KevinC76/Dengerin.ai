# Contributing to dengerin.ai

Thanks for your interest! dengerin.ai is a community project and every contribution — code, docs, design, translations, bug reports — matters.

## Where we are

The project is currently in the **design phase**. The most valuable contributions right now are reviews of:

- [docs/01-user-requirements.md](docs/01-user-requirements.md)
- [docs/02-functional-design.md](docs/02-functional-design.md)
- [docs/03-design-system.md](docs/03-design-system.md)

Open an issue or a pull request against these files with your suggestions.

## Development setup (once the app is scaffolded)

Prerequisites:

- [Rust](https://rustup.rs/) (stable, see `rust-toolchain.toml`)
- [Node.js](https://nodejs.org/) LTS and [pnpm](https://pnpm.io/)
- Tauri v2 system dependencies for your OS: <https://v2.tauri.app/start/prerequisites/>
- Linux only: PipeWire or PulseAudio development headers (for system audio capture)

```bash
pnpm install
pnpm tauri dev
```

Running checks:

```bash
pnpm lint && pnpm test            # frontend
cargo fmt --check && cargo clippy -- -D warnings && cargo test   # Rust core (in src-tauri/)
```

## Workflow

1. For anything bigger than a small fix, **open an issue first** to discuss the approach.
2. Fork, create a branch: `feat/<short-name>`, `fix/<short-name>`, or `docs/<short-name>`.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
4. Keep PRs focused; include screenshots for UI changes.
5. Reference requirement IDs (`FR-xx`, `NFR-xx`) from the URS where relevant.
6. Significant architectural changes need an [ADR](docs/adr/) in the same PR.

## Developer Certificate of Origin

We use the [DCO](https://developercertificate.org/). Sign off every commit:

```bash
git commit -s -m "feat: add audio level meter"
```

## Licensing of contributions

dengerin.ai is dual-licensed under **Apache-2.0 OR MIT**. Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.

## Code of conduct

Be kind, assume good intent, and keep discussions focused on the work. Harassment of any kind is not tolerated.
