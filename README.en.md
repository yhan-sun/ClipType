<div align="center">

<img src="assets/branding/cliptype-primary.svg" width="112" alt="ClipType" />

# ClipType

**Deliver clipboard text to the current destination through controlled native input.**

Local · Privacy-first · Native input · Windows / macOS · Rust

[简体中文](README.md) · [English](README.en.md)

[Releases](https://github.com/yhan-sun/ClipType/releases) · [Quick Start](#quick-start) · [Input Modes](#input-modes) · [Safety & Privacy](#safety--privacy) · [Documentation](docs/README.md)

[![Release](https://img.shields.io/github/v/release/yhan-sun/ClipType?include_prereleases&label=release)](https://github.com/yhan-sun/ClipType/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/yhan-sun/ClipType/ci.yml?branch=main&label=CI)](https://github.com/yhan-sun/ClipType/actions/workflows/ci.yml)
[![Rust](https://img.shields.io/badge/Rust-1.98-orange?logo=rust)](rust-toolchain.toml)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

</div>

---

## What is ClipType?

ClipType is a local, privacy-first desktop utility for one explicit action:

> deliver the text currently on the user's clipboard to the destination that was active when ClipType was triggered.

Copy text, focus the destination, then trigger ClipType. It reads the **current clipboard** only after that explicit action and delivers the text through bounded native keyboard input or one guarded ordinary paste.

ClipType is not a clipboard manager, key logger, macro recorder, remote automation service, or privilege-bypass tool.

> [!IMPORTANT]
> The current public prerelease is **v0.2.0-beta.9**.  
> Windows x86_64 is the primary Beta channel. macOS Apple Silicon arm64 remains a Testing Preview.

## At a glance

| Capability | Behavior |
| --- | --- |
| **Explicit trigger** | Clipboard text is read only after a user command |
| **Target protection** | Destination evidence is captured before clipboard work and revalidated before dispatch |
| **Unicode input** | ASCII, CJK, emoji, combining characters, line breaks and Tab |
| **Four modes** | Keyboard / Clipboard / Code / Auto |
| **Controlled pacing** | Real chars/s, bounded jitter and optional corrected typo simulation |
| **Independent cancel** | Remaining input can be cancelled between safe boundaries |
| **Privacy first** | No clipboard history, plaintext persistence, upload, window-title logging or focused-field reads |
| **Conservative failure** | Partial or progress-unknown native input is never blindly retried |
| **Unprivileged** | One normal user process; no automatic elevation or security-boundary bypass |
| **Verifiable releases** | SHA-256 manifests, build metadata, dependency inventory and provenance |

## Quick Start

### Windows

Windows 11 x64 is the recommended client platform.

1. Open [GitHub Releases](https://github.com/yhan-sun/ClipType/releases).
2. Download the latest `ClipType-*-windows-x86_64.zip`.
3. Extract it and run `install.ps1` for a per-user installation, or run the portable executable directly.
4. Configure Trigger / Cancel shortcuts and an input mode.
5. Copy text → focus the destination → press Trigger.

The default installation does not require administrator privileges.

### macOS

The current macOS build is an **Apple Silicon arm64 Testing Preview**:

- ZIP / DMG assets;
- ad-hoc signed;
- no Developer ID or notarization yet;
- no Intel, Rosetta, or Universal 2 support claim.

Accessibility permission is required for system-level input. Follow the matching Release notes and [Compatibility](docs/COMPATIBILITY.md).

## Input Modes

### Keyboard

Delivers bounded Unicode-oriented native keyboard actions.

It supports Unicode text, line breaks, Tab, real characters-per-second pacing, bounded jitter and optional corrected typo simulation. Cancellation, target and modifier checks remain active throughout the session.

### Clipboard

Uses the user's **already-current clipboard** and sends one ordinary paste command.

ClipType records a content-blind clipboard revision and verifies it immediately before dispatch. It does not write, replace, clear, cache or restore clipboard contents.

### Code

A keyboard-only plan for source code and structured text.

It cooperates with common editor auto-indent and auto-pair behavior for `()`, `{}`, `[]`, `""` and `''`, while keeping strict FIFO action ordering and bounded settle barriers.

Code mode does not read editor contents, DOM values, selections or caret-adjacent text. It is an input plan, not editor automation, and it never falls back to Paste.

### Auto

Chooses one proven backend before dispatch based on payload shape, payload size and current capabilities, then freezes that choice for the session.

For non-ASCII text such as CJK, emoji and combining sequences, Auto prefers revision-guarded paste when available. Explicit Keyboard / Clipboard / Code modes never silently fall back.

## Safety & Privacy

ClipType intentionally treats clipboard text as sensitive data.

It does not:

- keep clipboard history;
- persist or transmit clipboard/injected text;
- read focused-field contents;
- log window titles;
- persist prefixes, suffixes, hashes, fingerprints or samples of user text;
- auto-elevate;
- bypass Windows integrity or macOS Accessibility boundaries;
- blindly retry partial or progress-unknown input.

The destination is captured before clipboard acquisition and revalidated before native dispatch. ClipType does not follow focus to a new target during an active session.

Clipboard reads, modifier waits, native actions, cancellation checks, worker lifetime and shutdown are bounded.

> [!WARNING]
> Clipboard text may contain secrets or operational commands. Review it before triggering ClipType in terminals, administrative tools or other targets with side effects.

See [Security & Privacy](docs/SECURITY_PRIVACY.md).

## Platform Status

| Platform | Status | Notes |
| --- | --- | --- |
| Windows 11 x64 | **Beta / recommended** | Primary client platform |
| Windows 10 22H2 x64 | Best effort | API-compatible with OS lifecycle/security caveats |
| Windows Server 2022 / 2025 | CI reference | Mechanism/build evidence, not broad physical-client certification |
| macOS Apple Silicon arm64 | **Testing Preview** | Flutter + AppKit + Rust; ad-hoc signed, not notarized |
| Windows ARM64 | Not shipped | Outside current release scope |
| 32-bit Windows | Unsupported | Outside current release scope |
| Intel / Universal 2 macOS | Not claimed | Current preview is arm64 only |
| Linux | Unsupported | No product release today |

See [Compatibility](docs/COMPATIBILITY.md) for the exact support contract.

## Architecture

ClipType uses a Ports & Adapters architecture around a platform-independent Rust core.

```text
                    cliptype-core
                    /          \
                   ↓            ↓
          cliptype-platform    policy
                   ↓
              cliptype-app
             /            \
            ↓              ↓
 cliptype-windows     cliptype-macos
       ↓                    ↓
 Windows App         Swift/AppKit + Flutter
```

Key boundaries:

- `cliptype-core` never imports platform APIs;
- platform adapters do not choose product policy;
- presentation does not implement injection policy;
- release workflows own reproducible artifacts, source identity and provenance.

See [Architecture](docs/ARCHITECTURE.md).

## Repository Map

```text
apps/
├── cliptype/                  Windows product root and controlled harnesses
└── cliptype-flutter/          macOS Apple Silicon Flutter front end

crates/
├── cliptype-core/             platform-independent policy, state, limits and plans
├── cliptype-platform/         native-neutral ports and result contracts
├── cliptype-app/              coordinator and persistent settings boundary
├── cliptype-windows/          Win32 clipboard / target / input / tray / hotkey
├── cliptype-macos/            macOS clipboard / target / input / permission / hotkey
├── cliptype-flutter-bridge/   fixed C ABI from Flutter/Swift to Rust
└── cliptype-ui/               Windows presentation dependency

docs/                         architecture, security, compatibility, testing and ADRs
packaging/                    installation and packaging
release/                      release metadata
qa/                           QA / evidence
scripts/                      CI, verification and release tooling
```

## Development

Rust is pinned by `rust-toolchain.toml`.

Native-neutral checks:

```bash
cargo fmt --all -- --check

cargo check --locked --all-targets \
  -p cliptype-core \
  -p cliptype-platform \
  -p cliptype-app

cargo test --locked \
  -p cliptype-core \
  -p cliptype-platform \
  -p cliptype-app

cargo clippy --locked --all-targets \
  -p cliptype-core \
  -p cliptype-platform \
  -p cliptype-app \
  -- -D warnings
```

Full Windows workspace gate:

```bash
cargo check --workspace --all-targets --locked
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo build --release --locked -p cliptype
```

Controlled E2E harnesses are opt-in because they temporarily put generated fixtures on the current clipboard.

## Testing & Release Engineering

The repository separately validates:

- Rust fmt / check / test / Clippy;
- native-neutral policy;
- Windows controlled E2E;
- Windows Server 2022 / 2025 compatibility;
- package install / run / uninstall;
- backend benchmarks;
- macOS Apple Silicon build / install / launch smoke;
- ASan / UBSan native contracts;
- exact-source SHA;
- privacy sentinels;
- release checksums;
- Sigstore / GitHub provenance.

Hosted CI evidence is kept separate from real physical-machine and named-application evidence.

See [Testing](docs/TESTING.md) and [Release Process](docs/RELEASE.md).

## Documentation

- [Documentation Index](docs/README.md)
- [Product](docs/PRODUCT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Injection Engine](docs/INJECTION_ENGINE.md)
- [Security & Privacy](docs/SECURITY_PRIVACY.md)
- [Compatibility](docs/COMPATIBILITY.md)
- [Testing](docs/TESTING.md)
- [Release Process](docs/RELEASE.md)
- [Roadmap](docs/ROADMAP.md)
- [ADRs](docs/adr/README.md)

## Contributing

Issues and pull requests are welcome.

Changes involving native input, security boundaries, privacy, shortcuts, settings migration or releases should start with:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [AGENTS.md](AGENTS.md)
- [SECURITY.md](SECURITY.md)

When the platform cannot provide enough evidence to act safely, ClipType prefers to stop rather than guess.

## License

ClipType is dual-licensed under:

- Apache License 2.0
- MIT License

You may choose either license. See [`LICENSE-APACHE`](LICENSE-APACHE) and [`LICENSE-MIT`](LICENSE-MIT).

---

<div align="center">

**ClipType — Clipboard text in. Controlled native input out.**

[Releases](https://github.com/yhan-sun/ClipType/releases) · [Issues](https://github.com/yhan-sun/ClipType/issues) · [Documentation](docs/README.md)

</div>
