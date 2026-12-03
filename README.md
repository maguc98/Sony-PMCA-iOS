# Sony PMCA Installer for iOS

An experimental iOS companion for investigating installation of compatible PlayMemories Camera Apps (PMCA) packages on Sony cameras, initially targeting the Sony ILCE-6000 (α6000).

> **Status: research / feasibility phase.** No iOS installer or working iPhone-only installation path exists yet. Do not treat this repository as an installable app.

## Goal

Investigate whether an iPhone can provide the local services needed by the camera's legacy PMCA store flow, so that a compatible Sony `.spk` package can be installed without a Windows PC.

## Important constraints

- The known Wi-Fi installation flow uses the camera's built-in PMCA store/browser and native installer.
- The community Windows Wi-Fi installer has been validated on one Sony A7R II setup, not on the α6000.
- iOS Network Extension APIs provide DNS proxy, DNS settings, VPN and Wi-Fi configuration capabilities, but Apple documents restrictions on each capability. A DNS proxy is not evidence that an app can intercept DNS requests made by devices connected to the iPhone's Personal Hotspot.
- iOS apps cannot simply turn Personal Hotspot into a general-purpose configurable access point or guarantee inbound traffic handling for hotspot clients.
- HTTPS, certificate validation, host routing, legacy browser behavior, SPK packaging and camera firmware compatibility all need independent verification.

## Non-goals for the first milestone

- Do not modify camera firmware.
- Do not erase or replace existing camera apps.
- Do not bypass package signatures or distribute paid/proprietary Sony apps.
- Do not claim α6000 compatibility until tested on the actual camera.

## Milestones

1. **Protocol research:** document the PMCA store request sequence, hostnames, HTTP endpoints, XPD/SPK structure and native installer handoff from public source code.
2. **iOS networking feasibility:** determine whether a normally signed iOS app can receive or redirect traffic from a camera connected to iPhone Personal Hotspot. Record entitlement and platform restrictions.
3. **SPK implementation:** port only the documented packaging logic and test against known-good open-source PMCA packages.
4. **Local web service:** serve a minimal camera-compatible installation page and package only if milestone 2 is viable.
5. **SwiftUI app:** build status, package selection, connection guidance and diagnostics.
6. **Device validation:** test with Sony α6000 and a harmless, compatible open-source PMCA app before attempting Smart Remote Control.

## Reference implementations

- [Sony PMCA Wi-Fi Installer](https://github.com/dadalangx/sony-pmca-wifi-installer) — experimental Windows implementation, validated by its maintainer on one A7R II setup.
- [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) — reverse-engineering documentation and USB installer.
- [Sony PMCA app installation protocol](https://github.com/ma1co/Sony-PMCA-RE/blob/master/docs/AppInstallation.md)
- [Apple NetworkExtension documentation](https://developer.apple.com/documentation/networkextension)

## Development environment

The iOS app requires Xcode and an Apple signing environment to build and sign. GitHub Actions can run Xcode builds on macOS runners, but signing an installable IPA requires suitable signing assets and provisioning configuration. Never commit certificates, private keys, provisioning profiles, passwords or API tokens.

## Safety

This is an unofficial research project and is not affiliated with Sony. Camera compatibility and installation behavior are not guaranteed. Prefer reversible tests with open-source packages, keep the camera battery charged, and stop if the camera reports an unexpected firmware or storage error.
