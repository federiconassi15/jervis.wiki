# Installer: Legacy Python Zipapp

> **Historical Jervis 7.x documentation.** This page may describe earlier interfaces. For Jervis 8 use [installation](getting-started-installation), [CLI reference](reference-cli), or [8.0.1 release notes](https://github.com/federiconassi15/jervis/blob/main/docs/releases/8.0.1.md).


The old `jervis-installer.pyz`, `bootstrap.py`, and root `install.py` path has been removed from the public fresh-machine flow.

Jervis 7.1 now ships self-contained native binaries plus:

- `install.sh` for Linux/macOS
- `install.ps1` for Windows
- `SHA256SUMS` for release verification

Python remains a **developer/source-install requirement only**. It is not a prerequisite for someone installing Jervis from a stable release.

See [Getting Started: Installation](getting-started-installation) and the root [Installer Specification](https://github.com/federiconassi15/jervis/blob/main/docs/INSTALLER_SPEC.md).
