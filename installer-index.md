# Installer

Jervis uses one native installer experience across Linux, Windows, and macOS.

## 7.3.1 Installation Control Deck

The 7.3.1 installer keeps the existing transactional install engine but presents it as a Unicode-framed terminal control deck:

1. Deployment Mode
2. OpenClaw Brain
3. Audio Matrix
4. Identity Core
5. Final Review
6. Installation Sequence

Major states use boxed terminal status panels rather than plain prose. Completion branding always uses the active Jervis version.

### Terminal-native cues

The installer uses terminal/console-generated cues, not media files:

- boot: short double cue
- install start: rising double cue
- attention/error/sign-in required: stronger three-part cue
- completion: short success chirp

Windows uses console frequency beeps when available. Linux/macOS use terminal BEL. A terminal may render BEL audibly, visually, or ignore it.

Disable cues:

    JERVIS_TERMINAL_CUES=0

Force them in a nonstandard terminal:

    JERVIS_FORCE_TERMINAL_CUES=1

## Pages

- [Overview](installer-overview)
- [Control Deck UI](installer-blue-ui)
- [Banter & Cues](installer-banter)
- [Preflight](installer-preflight)
- [OS Detection](installer-os-detection)
- [Hardware Detection](installer-hardware-detection)
- [Mode Selection](installer-mode-selection)
- [Audio Selection](installer-audio-selection)
- [Android Selection](installer-android-selection)
- [OpenClaw Install](installer-openclaw-install)
- [Config Generation](installer-config-generation)
- [Service Install](installer-service-install)
- [Transaction Model](installer-transaction-model)
- [Rollback](installer-rollback)
- [Verification](installer-verification)
- [Source Install](installer-source-install)
- [Offline Limits](installer-offline-limits)
- [Repair Mode](installer-repair-mode)
- [Troubleshooting](installer-troubleshooting)

[Back to Wiki Home](Home)
