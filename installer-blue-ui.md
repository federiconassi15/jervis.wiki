# Installer: Installation Control Deck (historical Jervis 7.x)

> **Historical Jervis 7.x documentation.** This page may describe earlier interfaces. For Jervis 8 use [installation](getting-started-installation), [CLI reference](reference-cli), or [8.0.1 release notes](https://github.com/federiconassi15/jervis/blob/main/docs/releases/8.0.1.md).


**Jervis 8 note:** This page documents the old fullscreen installer, which is no longer the default. See [current installation](getting-started-installation) and [installer overview](installer-overview) for Jervis 8 numbered terminal prompts.

## Purpose

Jervis 7.3.1 upgrades the installer presentation into a terminal-oriented **Installation Control Deck** while preserving the same cross-platform transactional install engine.

The design deliberately uses Unicode lines, rails, boxes, status glyphs, and compact animation rather than a graphical desktop installer. It should feel native to a terminal without becoming difficult to read.

## Header

    ┌─ SYSTEM BOOTSTRAP // JERVIS 7.3.1 ─┐

    ◐   ╭──────────── J  E  R  V  I  S ────────────╮
        │        INSTALLATION CONTROL DECK         │
        ╰──────────────────────────────────────────╯

## Stage rail

Completed stages use ✓, the active stage uses boxed markers, and future stages use a dot.

    ✓01 MODE ── ╢02 BRAIN╟ ── ·03 AUDIO ── ·04 IDENTITY

The compact-terminal test remains part of CI so framing cannot silently overflow the supported 100×30 test surface.

## Major states

Important transitions use explicit framed status for systems ready, subsystem switches, installation, attention/rollback, OpenClaw sign-in, and completion.

## Security

The visual layer must never expose passphrases, provider secrets, voiceprints, private transcripts, or machine-specific personal data.

## Related pages

- [Installer index](installer-index)
- [Banter & terminal cues](installer-banter)
- [Transaction model](installer-transaction-model)
- [Rollback](installer-rollback)
