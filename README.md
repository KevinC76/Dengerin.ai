# dengerin.ai

> *Dengerin* (Indonesian, informal): "listen to it."

**dengerin.ai** is an open-source, local-first desktop app that records your meetings, transcribes them (live and after the meeting), and turns the conversation into clear **Minutes of Meeting (MOM)**: summary, decisions, and action items with owners and due dates.

Built with [Tauri v2](https://v2.tauri.app/) — a TypeScript UI on top of a Rust core — for **macOS, Windows, and Linux**.

[![License: Apache-2.0 OR MIT](https://img.shields.io/badge/license-Apache--2.0%20OR%20MIT-blue.svg)](#license)
![Status: design phase](https://img.shields.io/badge/status-design%20phase-orange.svg)

---

## Why

Most AI note takers send your audio to someone else's cloud and charge per seat. dengerin.ai keeps everything on your machine by default and lets **you** choose the AI:

- **Fully local** — open-source models (whisper.cpp for speech-to-text, Ollama / llama.cpp for summarization). Works offline.
- **Bring your own key** — OpenAI, any OpenAI-compatible endpoint, or Anthropic. You pay the provider directly; keys stay in your OS keychain.
- **Mix and match** — e.g. local transcription + cloud summarization.

## Planned features

| Area | Capability |
|------|------------|
| Recording | Microphone **and** system audio (Zoom, Meet, Teams…), pause/resume, crash-safe |
| Transcription | **Live** transcript while you talk, plus a higher-quality **post-meeting** pass |
| Languages | English, Bahasa Indonesia, and mixed (code-switching) conversations |
| MOM | Templates (General, Stand-up, 1:1, Client), editable output, regenerate |
| Library | Searchable history of meetings, transcripts, and action items |
| Export | Markdown, PDF, DOCX, clipboard |
| Privacy | Local SQLite storage, no account, no telemetry by default |

## Status

The project is in the **design phase**. Start with the documentation:

- [User Requirements](docs/01-user-requirements.md) — what we build and for whom
- [Functional Design](docs/02-functional-design.md) — how it works inside
- [Design System](docs/03-design-system.md) — how it looks and feels
- [Architecture Decision Records](docs/adr/) — why we chose what we chose

See the [docs index](docs/README.md) for the recommended reading order.

## Contributing

Contributions are very welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## A note on consent

Recording conversations may require the consent of all participants depending on your jurisdiction. dengerin.ai reminds you before every recording, but **you** are responsible for complying with applicable law.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
