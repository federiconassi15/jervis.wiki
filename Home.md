# Jervis Wiki

Welcome to the **Jervis 8.0** documentation. The Jervis 8.0.1 patch fixes Linux/macOS bootstrap security and temporary-file cleanup.

**Simple by Default:** `jervis` and `jervis home` open a plain terminal menu. `jervis install` uses numbered prompts with defaults, cancellation and a final review. The old fullscreen Control Deck is opt-in via `jervis legacy-tui`.

Read the [8.0.1 release notes](https://github.com/federiconassi15/jervis/blob/main/docs/releases/8.0.1.md) or visit [GitHub Releases](https://github.com/federiconassi15/jervis/releases) for verified downloads.

## Jervis 8.1 — Evolve development preview

The next feature line is being implemented in [draft PR #3](https://github.com/federiconassi15/jervis/pull/3). The stable release remains **8.0.1**.

Read the [complete Evolve overview](evolve-index) and its nine feature pages: [HyperCore](evolve-hypercore), [Adaptive Dialogue](evolve-local-dialogue), [Voice](evolve-voice-engine), [Self-Healing](evolve-self-healing), [Better CLI](evolve-better-cli), [Control Center](evolve-control-center), [Offline Commands](evolve-offline), [Plugins](evolve-plugins), [Companion](evolve-companion) and [Encrypted Backups](evolve-encrypted-backups). These pages describe development functionality and outstanding release gates, not claims of a shipped 8.1 version.

## Start here

- [Installation](getting-started-installation)
- [Getting Started](getting-started-index)
- [CLI Reference](reference-cli)
- [Installer](installer-index)
- [Voice & Speech](voice-index)
- [OpenClaw integration](openclaw-index)
- [Control Deck (legacy)](control-deck-index)
- [Troubleshooting](troubleshooting-index)
- [Development](development-index)

## Useful commands

```text
jervis
jervis home
jervis install
jervis run
jervis doctor
jervis status
jervis update-check
jervis legacy-tui
```

## All sections

- [Getting Started](getting-started-index)
- [Architecture](architecture-index)
- [Audio](audio-index)
- [Voice & Speech](voice-index)
- [Identity](identity-index)
- [OpenClaw](openclaw-index)
- [Control Deck (legacy)](control-deck-index)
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

## Canonical documents

- [Architecture](https://github.com/federiconassi15/jervis/blob/main/docs/ARCHITECTURE.md)
- [Installer Specification](https://github.com/federiconassi15/jervis/blob/main/docs/INSTALLER_SPEC.md)
- [Cross-platform Compatibility](https://github.com/federiconassi15/jervis/blob/main/docs/CROSS_PLATFORM.md)
- [Privacy](https://github.com/federiconassi15/jervis/blob/main/docs/PRIVACY.md)
- [Roadmap](https://github.com/federiconassi15/jervis/blob/main/docs/ROADMAP.md)

## Documentation history

Many subsystem pages were originally written for Jervis 7.x. They remain useful as *historical technical references*, but may describe interfaces no longer used by default. Consult Installation, CLI Reference, and Versioning for the current 8.0 behavior.

## Product rules

Jervis is one product for Linux, Windows and macOS, with Desktop and Server deployment modes. Never publish credentials, private paths, logs, device identifiers, voiceprints or other personal state. Maintenance stays within the existing major/minor version line.
