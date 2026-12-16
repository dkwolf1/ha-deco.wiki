# Supported Devices and Firmware

The following models have been reported working with at least one hardware and firmware combination:

- Deco BE22
- Deco M4
- Deco M5
- Deco M9 Plus
- Deco P7
- Deco P9
- Deco PX50
- Deco S4
- Deco S7
- Deco X20
- Deco X50
- Deco X60
- Deco X68
- Deco X73-DSL
- Deco XE75
- Deco X90
- Mercusys Halo H70X
- Mercusys Halo H80X

This list is not a guarantee for every regional firmware, hardware revision, or operating mode. TP-Link can use different local API behavior under the same marketing model name.

## Known firmware notes

### Deco BE22

Community-tested as the main Deco on hardware **BR/1.6** (label; the API
reported `hardware_ver` as `1.0`) with firmware
`1.3.5 Build 26111212 Rel. 60341`. LuCI login, device and client lists,
per-client speeds, performance data, and logout worked.
See [discussion #67](https://github.com/dkwolf1/ha-deco/discussions/67).

### Deco S7

The documented S7 firmware `1.3.0 Build 20220609 Rel. 64814` uses a legacy encrypted local web session over HTTP. The integration supports its authentication and numeric string responses, but manual system-log download and automatic syslog forwarding are unavailable for this legacy transport. Enabling forwarding results in one warning, then forwarding stops until the integration is reloaded.

Hardware **1.0** with firmware `1.6.3 Build 20260327 Rel. 7218` was
[community-tested](https://github.com/dkwolf1/ha-deco/discussions/67) by
connecting directly to an S7 wired satellite in a BE22 mesh. The LuCI key
request returned HTTP 401, then legacy login, device and client lists, and
performance data worked. Logout returned HTTP 200 with an empty body.
[PR #66](https://github.com/dkwolf1/ha-deco/pull/66), released in v4.9.0,
keeps the session ID out of that debug message.

Both reports were read-only tests on commit `f740646`. They do not confirm
support for optional controls or other hardware and firmware combinations.

### System-log feature coverage

Basic tracking support does not imply support for every optional endpoint. The manual download implementation was live tested by its contributor on an X50-5G. The maintainer also tested manual download, UDP/TCP forwarding, restart recovery and disabling forwarding on their own mesh for v3.15.0. These results are not a guarantee for all models listed above.

### Client access

Blocking and unblocking were live-tested on a Deco X50 with v4.0.0. Other models and firmware versions have not been verified for this feature. Legacy encrypted local web sessions do not support it. Basic tracking support does not imply client access support. See [Client Access](Entities-and-Actions#client-access-experimental).

### Client renaming

The v4.1.0 rename action and device controls were live-tested on a Deco X50.
Renaming requires the local firmware to accept and verify name changes while
preserving the existing client type. It is not supported over legacy encrypted
sessions. See [Client Renaming](Entities-and-Actions#client-renaming-experimental).

<a name="experimental-wi-fi-controls-v420-prereleases"></a>

### Experimental Wi-Fi controls

| Model and firmware | Wi-Fi optimization | Guest Wi-Fi | IoT Wi-Fi |
| --- | --- | --- | --- |
| Deco X50, hardware 1.0, firmware 1.11.1 Build 26081714 Rel. 32981 | Maintainer tested | Maintainer tested on 2.4 and 5 GHz together | Maintainer tested on 2.4 GHz only |
| Deco XE75 mixed mesh: 3 x hardware V1.0 (including the main Deco), firmware 1.5.1 Build 26090212 Rel. 23251; 1 x hardware V3.0, firmware 1.5.0 Build 20260603 Rel. 14401 | [Community tested on this mixed mesh](https://github.com/dkwolf1/ha-deco/discussions/29#discussioncomment-19932364) | Not tested | Not tested |
| Deco XE75 Pro, firmware 1.50.0 Rel 15804 (as reported); hardware revision not provided | [Community tested by @iceman73](https://github.com/dkwolf1/ha-deco/discussions/29) | Not tested | Not tested |

The XE75 reports cover manual optimization only. They do not confirm the v4.4.0
automation actions or support on other firmware.

These optional features are off by default. Support is not guaranteed on other
models, hardware revisions, or firmware builds. See
[setup and limitations](Configuration#experimental-wi-fi-switches).

### Deco X20

Some firmware has been reported to briefly interrupt wireless backhaul while processing `device_list`. Configure a longer Deco status interval or use `0` for startup-only status polling.

### Deco X50 V1.2

Firmware `1.4.5 Build 20240828 Rel. 84587` was confirmed to return an incorrect client list in both the Deco app and Home Assistant in one reported environment. TP-Link beta firmware `1.8.5 Build 26082813 Rel. 27740` corrected the issue. Contact TP-Link support for firmware availability in your region.

### Deco X55

Firmware `1.8.0 Build 25102213 Rel. 43970` was confirmed working after updating the integration to v3.13.0 or newer.

## Models not listed

An unlisted model may still work when its local web interface uses a supported protocol. Before opening a compatibility issue:

1. Update the integration.
2. Confirm local web access.
3. Try the correct HTTP or HTTPS address.
4. Use owner credentials and username `admin`.
5. If the Deco uses a self-signed HTTPS certificate, follow the
   [HTTPS fingerprint guide](Configuration#https-certificate-fingerprint).
6. Provide diagnostics and sanitized debug logs.

Avoid claiming that an entire model family is incompatible until the exact main-node model, hardware revision, and firmware are known. Mixed meshes use the main Deco's web API behavior.
