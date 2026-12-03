# Technical feasibility notes

## Known PMCA flow

The public Sony-PMCA-RE reverse-engineering notes describe the camera-side app-store components:

- `ScalarAMarket`: a WebKit wrapper that loads the legacy Sony app-store page using a camera-specific User-Agent.
- `ScalarAInstaller`: decrypts an SPK container and installs the APK payload through the camera package manager.
- The store flow uses an XPD descriptor to provide package location/metadata; the package is an SPK container.

The Windows Wi-Fi installer reports that it resolves the store hostname locally, serves an installation page, transfers an SPK through the legacy browser interface, and invokes the camera's native installer. Its documented physical validation is one Sony A7R II, not α6000.

## iOS feasibility gates

### Gate A — can the iPhone host serve the camera?

A normal iOS app can run a local HTTP server while active in some circumstances, but reachability from a Personal Hotspot client and background lifetime must be tested. Do not assume the camera can reach an arbitrary listener on the iPhone.

### Gate B — can the app redirect the camera's DNS?

Apple's DNS Proxy APIs describe DNS traffic generated on the device. They do not establish that hotspot-client DNS traffic is delivered to the iPhone app's DNS Proxy extension. This is the primary blocker to the proposed hotspot-only architecture.

### Gate C — can an alternate route avoid DNS interception?

Investigate, without assuming availability:
- whether the camera lets the user configure a proxy or DNS server;
- whether the legacy store page can be opened at a direct local URL;
- whether the store browser accepts a redirect from an accessible page;
- whether a separate Wi-Fi router with configurable DHCP/DNS could be used for testing (not an iPhone-only solution).

### Gate D — can the camera install a package?

Confirm the exact XPD/SPK format, required HTTP response headers, installer JavaScript/API and package compatibility. Start with an open-source PMCA app, not Smart Remote Control.

## Decision rule

Do not build the full installer UI until Gates A and B (or a documented alternative route) are demonstrated. If iOS Personal Hotspot cannot expose the required DNS/HTTP interception, report that limitation clearly and propose a different topology rather than pretending an IPA can overcome it.
