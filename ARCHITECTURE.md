# Power Guard for macOS architecture

## Platform boundary

This repository is the independent macOS edition of Power Guard. The Linux application, packages, services, and release process are maintained in [cahl/power-guard](https://github.com/cahl/power-guard). This repository contains only the macOS app, privileged engine, diagnostics, packaging, documentation, release automation, and website.

## Runtime architecture

The protection engine runs as a root LaunchDaemon, independently of the UI. The native SwiftUI menu-bar app is installed at /Applications/Power Guard.app; LSUIElement suppresses a Dock icon.

The app invokes an unprivileged fixed-purpose control client. The client communicates with the daemon over cloud.eth0.powerguard.control, an XPC Mach service advertised in the LaunchDaemon plist. The daemon accepts only status and typed settings requests, validates booleans and grace range (0–3600 seconds), compares the peer EUID with the active console user's UID, writes only supported preferences, and asks the engine to reload.

No arbitrary command, path, preference key, or shutdown operation is exposed. This authenticates the active console user, not a particular app binary. Any process running as that user can invoke the same constrained interface. Stronger signed-app identity validation is deferred until a Developer ID signing identity is established.

## Configuration and lifecycle

System preference domain: cloud.eth0.powerguard. Fresh installs default both protections off and grace to 15 seconds. The plist is root-owned, mode 0600. Upgrades preserve values; ordinary uninstall preserves settings; explicit --purge-preferences removes them.

The menu-bar app and control client are independent of the protection engine. Quitting the UI does not stop protection.

## Power and lid behaviour

IOPowerSources notifications detect AC/battery transitions in Any power source mode; AC reconnection cancels a grace timer. An optional per-connector mode reads AppleSmartBattery PortControllerInfo and polls the selected controller for power presence. IOKit AppleHPM services identify USB-C and MagSafe 3 connectors and expose IOAccessoryPrimaryDevicePort values. Because Apple does not include a controller identifier in the battery array entries, the implementation orders connector services by that value and correlates them with the controller array only when counts agree and identifiers are unique. This ordering is observed behaviour, not a documented Apple contract. If properties are unavailable, malformed, or cannot be mapped one-to-one, individual-connector selection remains unavailable and the UI directs the user to select Any power source. Unknown samples cancel an active countdown and disarm rather than being treated as a confirmed disconnection. Power protection remains disarmed at startup until the configured source has first been observed powered.

On the test MacBookPro15,1, four controllers were dynamically discovered. An integrated diagnostic-mode test confirmed that selecting an individual connector reports its initial powered state, detects disconnection and starts the configured grace period, then detects reconnection and cancels the countdown. This validates the full per-port monitoring cycle on that specific machine only.

On the same Mac, IOKit sleep callbacks observed AppleClamshellState=YES and Last Sleep Reason=Clamshell Sleep for physical lid close, versus NO and Software Sleep for Apple menu Sleep. The engine requires both observations to agree. A separately gated experiment confirmed orderly shutdown on that Mac on lid close.

The clamshell, AppleHPM connector metadata, and USB-C/MagSafe controller mapping properties are undocumented. Full engine behaviour has been validated on one Intel Mac. The menu-bar app has also been run on an M6 Apple silicon Mac, and its three USB-C plus MagSafe 3 connector inventory has been inspected; per-connector monitoring still requires diagnostic validation on that model. These results do not establish compatibility with other Macs or macOS versions.

## Current development status

The target Intel Mac has passed engine diagnostics, independent power/lid setting tests, grace-period tests, integrated per-port USB-C monitoring, and package build, verification, install, upgrade, preference preservation, uninstall, and reinstall tests. The native menu-bar app and XPC interface have also been interactively validated.

The package is universal (x86_64 and arm64), unsigned, and not notarized. The app requires macOS 13+. The stable 0.1.7 release is published from this repository. Broader compatibility testing, signed-app identity enforcement, signing/notarization, and additional Mac model validation remain future work.
