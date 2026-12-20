# Power Guard for macOS

Power Guard for macOS is a native menu-bar application and background protection engine for Intel and Apple silicon Macs. It can request an orderly shutdown when a monitored external power input is disconnected or when the physical lid is closed.

The macOS edition is maintained independently from the [Power Guard for Linux repository](https://github.com/cahl/power-guard).

> **Important:** Power Guard is an operational safeguard, not a substitute for full-disk encryption, physical security, or organisational procedures. FileVault (or equivalent full-disk encryption) is strongly recommended.

## Features

- Native SwiftUI menu-bar app (no Dock icon).
- Independent power-removal and physical lid-close protection.
- Configurable power-removal grace period from 0 to 3600 seconds. Zero requests immediate orderly shutdown.
- Select **Any power source** or an individually identified USB-C / MagSafe 3 connector where the Mac exposes a reliable mapping.
- Menu-bar P-shield reflects the protection engine's actual armed state:
  - **Green:** both protections are armed.
  - **Yellow:** exactly one protection is armed.
  - **Red:** neither protection is armed.
  - **Grey:** the protection service is unavailable.
- Optional shutdown countdown window.
- Activity log viewer backed by macOS Unified Logging.
- Universal installer and binaries for x86_64 (Intel) and arm64 (Apple silicon).

Physical lid closure requests immediate shutdown. The configurable grace period applies only to loss of external power.

## Compatibility and validation

The app requires macOS 13 or later and is distributed as a universal package.

Runtime testing has been performed on:
- MacBook Pro 15-inch 2018 (MacBookPro15,1), Intel x86_64, macOS Sequoia 15.8.3.
- A 2026 MacBook Pro with Apple M6 silicon.

Full protection-engine validation has been completed on the tested Intel Mac. The M6 has passed app-level and settings-workflow testing, and its three USB-C plus MagSafe 3 connector inventory has been inspected; per-connector controller mapping on that model still requires runtime diagnostic validation. These results do not establish compatibility with every Mac model or macOS release.

Lid detection and per-connector power detection use undocumented Apple I/O Kit and battery properties. If a reliable per-connector mapping cannot be established, the app withholds individual-connector selection and **Any power source** remains available.

## Install

Download the latest installer from the [Power Guard for macOS releases](https://github.com/cahl/power-guard-mac/releases/latest).

The installer and app are intentionally **unsigned and not notarized**. macOS Gatekeeper may block the installer. If you choose to proceed, Control-click (or right-click) the package in Finder and choose **Open**; if necessary, approve that specific installer under **System Settings → Privacy & Security**. Do not disable Gatekeeper globally. Verify the published SHA-256 checksum and install only a package you trust.

The installer places the app in `/Applications/Power Guard.app` and installs the protection engine as a system LaunchDaemon. Fresh installs leave both protections disabled. Open the app, configure the desired protections and power input, and verify behaviour safely before relying on it.

## Build from source

On a Mac with Xcode command-line tools installed:

```sh
bash src/build-agent.sh
bash src/build-control.sh
bash src/build-app.sh
bash packaging/build-installer.sh
bash packaging/verify-package.sh
```

The installer build produces a universal package under `build/`.

## Uninstall

```sh
sudo "/Library/Application Support/Power Guard/uninstall.sh"
```

Preferences are preserved by default. To explicitly remove them, use `--purge-preferences`.

## Security notes

- Fresh installs leave power and lid protection disabled; configure and verify the app before relying on it.
- Power Guard does not enable or manage FileVault.
- The package is unsigned and not notarized. Do not disable Gatekeeper globally.
- The privileged XPC interface exposes constrained status and settings operations to the active console user; it does not authenticate a signed application identity.
- Apple clamshell and per-connector metadata are undocumented and may vary by hardware or macOS release.

## Reporting issues

Please include your Mac model, chip, macOS version, what you expected, what happened, and relevant Power Guard activity logs with personal information removed.

## Project separation

This repository contains the macOS application, its packaging, tests/diagnostics, documentation, release automation, and website. Linux code, Linux packages, and Linux releases live in the separate [Power Guard repository](https://github.com/cahl/power-guard).
