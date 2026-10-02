# Jervis Wiki

Welcome to the Jervis **7.3** documentation.

The current stable release is **7.3.0**. **7.3.1 hardening is in development** and adds benchmarking, live latency telemetry, installer polish, terminal-native cues, and a formal dogfood/soak-test gate before 7.4.

## Start here

- New user: [Getting Started](getting-started-index)
- Install Jervis: [Installation](getting-started-installation)
- Installer internals and UX: [Installer](installer-index)
- Voice & latency: [Voice & Speech](voice-index)
- Speaker identity: [Identity](identity-index)
- OpenClaw integration: [OpenClaw](openclaw-index)
- Control Deck: [Control Deck](control-deck-index)
- Debugging: [Troubleshooting](troubleshooting-index)
- Developer reference: [Development](development-index)

## 7.3.1 hardening

The 7.3.1 line is intentionally focused on proving the 7.3 runtime before larger 7.4 work.

Highlights:

- `jervis benchmark` for synthetic and recent live latency measurements
- runtime metrics for inference, brain routing, and command-to-reply latency
- public-install dogfood and soak-test checklist
- Unicode-framed Installation Control Deck
- terminal-native boot, attention, install-start, and completion cues
- no bundled sound assets or extra audio dependency

## All sections

- [Getting Started](getting-started-index)
- [Architecture](architecture-index)
- [Audio](audio-index)
- [Voice & Speech](voice-index)
- [Identity](identity-index)
- [OpenClaw](openclaw-index)
- [Control Deck](control-deck-index)
- [Platforms](platforms-index)
- [Installer](installer-index)
- [Security](security-index)
- [State & Memory](state-index)
- [Skills](skills-index)
- [Agents & MCP](agents-index)
- [Operations](operations-index)
- [Development](development-index)
- [Configuration](configuration-index)
- [Troubleshooting](troubleshooting-index)
- [Reference](reference-index)

## Canonical project documents

- [Architecture](https://github.com/federiconassi15/jervis/blob/main/docs/ARCHITECTURE.md)
- [Installer Specification](https://github.com/federiconassi15/jervis/blob/main/docs/INSTALLER_SPEC.md)
- [Cross-platform Compatibility](https://github.com/federiconassi15/jervis/blob/main/docs/CROSS_PLATFORM.md)
- [Privacy](https://github.com/federiconassi15/jervis/blob/main/docs/PRIVACY.md)
- [Roadmap](https://github.com/federiconassi15/jervis/blob/main/docs/ROADMAP.md)

## Product rules

Jervis is one product across Linux, Windows, and macOS. Desktop and Server are deployment modes, not separate editions.

The public build must remain generic. Never commit private IP addresses, personal filesystem paths, credentials, device serials, private transcripts, voiceprints, or machine-specific personal tailoring.

Automated maintenance stays on the current major/minor line and may only advance the patch version after validation.
