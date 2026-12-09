# TP-Link Deco for Home Assistant

This wiki documents installation, configuration, entities, actions, diagnostics, and troubleshooting for the TP-Link Deco custom integration.

See the [latest stable release](https://github.com/dkwolf1/ha-deco/releases/latest) for current downloads and release notes. On supported Deco firmware, administrators can [block and unblock clients](Entities-and-Actions#client-access-experimental) since v4.0.0 and [rename connected clients](Entities-and-Actions#client-renaming-experimental) since v4.1.0. Both sets of device controls are opt-in and can be enabled independently.

The integration connects to the **local Deco web administration interface** and polls Deco nodes and connected clients. Support can vary between models and firmware versions because TP-Link does not provide a stable public API for these endpoints.

## Start here

1. Read [[Installation]] before adding the integration.
2. Use the **Deco owner password** with username `admin`. Manager credentials do not work.
3. Choose HTTPS or legacy HTTP and enter the matching local Deco address.
4. For a self-signed HTTPS certificate, use a
   [verified certificate fingerprint](Configuration#https-certificate-fingerprint).
5. Use the [settings menu](Configuration#open-the-integration-options) for
   polling, client controls, Wi-Fi and syslog.
6. To troubleshoot a slow or unresponsive node, run a
   [Mesh Health Check](Entities-and-Actions#mesh-health-check).

## Optional Lovelace dashboard card

The [TP-Link Deco Lovelace card (ha-tplink-card)](https://github.com/dkwolf1/ha-tplink-card) displays mesh topology, connected clients, throughput, Wi-Fi status, and API diagnostics in your Home Assistant dashboard. It is a separate download and uses data from your configured Deco integration.

Follow the [card's installation guide](https://github.com/dkwolf1/ha-tplink-card#installation) to install it through Marketplace, HACS, or manually.

## Wiki pages

- [[Installation]] - Marketplace, HACS, manual installation, and first setup
- [[Configuration]] - every configuration option and recommended defaults
- [[Entities-and-Actions]] - trackers, sensors, controls, and actions
- [[Syslog]] - receiver setup, UDP/TCP testing, limits, and security
- [[Troubleshooting]] - common errors and firmware-specific behavior
- [[Diagnostics-and-Bug-Reports]] - diagnostics, debug logs, and useful issue reports
- [[Supported-Devices-and-Firmware]] - reported models and firmware notes
- [[FAQ]] - short answers to common questions

## Important security notes

- Never post passwords, cookies, tokens, `stok` values, encryption keys, or complete HTTP headers.
- Home Assistant diagnostics redact known credentials and replace client and Deco identifiers with generated IDs, but review the file before sharing it.
- Files created by `tplink_deco.download_system_log` and forwarded syslog messages contain the router's own log and are **not automatically redacted**. They can include authentication-related protocol data, not just device names and addresses. Review and sanitize them before uploading.

## Getting help

Search existing [issues](https://github.com/dkwolf1/ha-deco/issues) first. When opening a new issue, include the integration version, Home Assistant version, Deco model, hardware version, firmware version, diagnostics, and the relevant sanitized log section.
