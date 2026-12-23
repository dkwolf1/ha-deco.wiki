# Troubleshooting

Start by updating the integration, restarting Home Assistant, and confirming the Deco web interface is reachable from the same network as Home Assistant.

## Quick error guide

| Symptom or log message                     | Most likely cause                                                       | What to do                                                                                                      |
| ------------------------------------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Integration is not found                   | Incorrect manual directory or no restart                                | Verify `custom_components/tplink_deco/manifest.json` and restart Home Assistant                                 |
| `Cannot connect to host`                   | Wrong IP, missing scheme, wrong protocol, routing, or firewall          | Open the same full `http://` or `https://` address in a browser and use the main Deco address                   |
| `CERTIFICATE_VERIFY_FAILED`                | Home Assistant does not trust the HTTPS certificate                      | Use an independently verified [HTTPS fingerprint](Configuration#https-certificate-fingerprint) for a self-signed certificate |
| `invalid_auth`, `-5003`, or login rejected | Manager credentials, wrong owner password, copy/paste error, or lockout | Use username `admin`, the owner password, and sign out owner sessions                                           |
| HTTP 401 or 403 after login                | Stale or displaced owner session                                        | Update the integration, close owner app/browser sessions, reload, and capture the retry sequence if it persists |
| Repeated timeouts                          | Slow or overloaded Deco firmware                                        | Reboot the mesh, increase timeout cautiously, increase polling interval, and inspect diagnostics                |
| Clients show zero or are missing           | Client endpoint failure or incorrect Deco app data                      | Compare with the Deco app and local web UI; update firmware and integration                                     |
| Extra devices are linked                   | Another integration exposes the same MAC address                        | Disable MAC linking in options or accept Home Assistant's combined device                                       |
| Startup is slow                            | Old integration waiting for initial client refresh                      | Update to v3.14.2 or newer                                                                                      |
| Duplicate polling switch                   | Old multi-entry unique ID                                               | Update to v3.15.0 or newer and restart; migration preserves the old entity ID                                   |

## Unexpected error during setup

An "Unexpected error" message is only the frontend summary. The useful reason is in **Settings > System > Logs**.

Check, in order:

1. Use the main Deco's exact local web address, including the scheme.
2. Use username `admin` and the owner password.
3. For self-signed HTTPS, verify and store the
   [certificate fingerprint](Configuration#https-certificate-fingerprint).
4. Confirm the password works in a private browser window.
5. Sign out the owner account from the mobile app and other browser sessions.
6. Restart Home Assistant and reproduce once with debug logging.

If the log says `unexpected character, expected a JSON value`, the selected address may be returning an HTML page, redirect, proxy page, or other non-API response. Verify the final browser URL and protocol.

## HTTPS fingerprint mismatch

The integration refuses to log in. Check that the HTTPS address still points
to your main Deco. In v4.9.1 and later, open **Settings > System > Repairs**
and follow the [main Deco HTTPS repair](Configuration#recover-when-the-main-deco-certificate-changes).
It also works in `setup_retry`, when integration options are unavailable.
Verify the replacement fingerprint through a trusted method before
confirming. Do not remove and re-add the entry or switch to HTTP merely to
clear the error.
If the Deco repeatedly regenerates a self-signed certificate, see
[HTTPS without certificate verification](Configuration#https-without-certificate-verification)
for the optional trade-off. The integration never changes verification modes
automatically.

If only satellite CPU/RAM sensors are affected, use the named satellite's
[HTTPS repair](Configuration#satellite-performance). For LED and Wi-Fi
optimization errors after an SSH key change, use the separate
[SSH key repair](Configuration#ssh-fingerprint-changes).

## Authentication and session conflicts

If setup returns HTTP 403 after an apparently successful login, manually type the local username `admin` (lowercase, no spaces) and your Deco owner password instead of using password-manager autofill. Some Deco firmware can return HTTP 200 and issue a session cookie and token at login, then reject the first device-list request. See [issue #32](https://github.com/dkwolf1/ha-deco/issues/32#issuecomment-7212932133).

The Deco permits a limited number of local owner sessions. Logging into the app or web portal as the owner can invalidate Home Assistant's session. Use a manager account for daily app access and reserve the owner account for Home Assistant.

Current releases automatically recover from common stale-session 401/403 responses and apply bounded handling for transient HTTP 500 client endpoint failures. Persistent failures still require logs because firmware behavior differs.

## Syslog receiver shows no messages

See [[Syslog]] for the full test procedure. Check the saved host, port and protocol first: UDP and TCP listeners are separate, and a receiver on port 5514 will not receive data sent to the default port 514. The address must be reachable from Home Assistant, not just from the receiver itself.

The first successful download after enabling only records a starting position. Allow another interval and generate a normal router log event. The default interval is five minutes.

Check inbound firewall rules for the actual protocol, active network profile and HA source address. VPN software or guest-network isolation can block traffic. Do not turn off the whole firewall to test this.

A local test message confirms only the local receiver. A HA message saying it forwarded lines does not prove UDP delivery; confirm real messages from HA at the receiver.

## Forwarding only the newest 1000 of ... Deco system log lines

This warning applies to v3.15.0 through v3.15.2. If 3,322 new lines were fetched, only the newest 1,000 were sent. Since v3.15.3, the integration sends new lines oldest first in batches and saves its position after each completed batch. Check the warning timestamp and loaded version before assuming the old behavior is still active.

Use a more selective minimum log level when full detail is unnecessary. Do not automatically shorten the interval on a busy mesh: downloads occupy the shared router API session. For a one-off full log, use the manual download action and handle the result as sensitive data.

## Deprecated CONN_CLASS_CLOUD_POLL warning

Update to stable v3.15.0 or newer and fully restart Home Assistant. The declaration was removed in #658 after beta.2 was published. Check the timestamp: an old warning can remain visible after updating. Similar warnings from other integrations are not fixed by updating TP-Link Deco.

## One failed client refresh during a reload

An in-flight refresh can end with `success: False` while an options change unloads the entry. Check that setup and subsequent refreshes succeed. Persistent failures or tracebacks outside reload need investigation; do not dismiss them as expected cancellation.

## Timeouts and slow polling

A single isolated timeout followed by a successful retry is not necessarily a fault. Repeated failures require investigation.

Try these changes one at a time:

1. Reboot all Deco nodes.
2. Increase the regular polling interval.
3. Increase **Timeout seconds** modestly.
4. Keep retry count low to avoid long polling cycles.
5. Increase the Deco status interval or set it to `0` when `device_list` affects wireless backhaul.
6. Compare the client list in the Deco app and local web interface.

Some X20 firmware has been reported to briefly interrupt wireless backhaul while processing `device_list`. Startup-only Deco status polling is the preferred mitigation; client and performance polling can continue.

## Wrong or missing clients

- Confirm whether the Deco app itself shows the correct active client list.
- If both the app and Home Assistant are wrong, the problem is likely firmware-side.
- Update to the latest integration before comparing counts.
- Allow at least one full client polling cycle after startup.
- Download diagnostics and check `client_coordinator`, query mode, timeouts, backoff, and last error.

An X50 V1.2 case on firmware `1.4.5 Build 20240828 Rel. 84587` returned an incorrect client list in both the app and Home Assistant. TP-Link beta firmware `1.8.5 Build 26082813 Rel. 27740` corrected the router-side issue. Availability of that firmware may vary by region.

## Ethernet satellite is online but has no topology line

Ethernet tells you how a satellite is connected, not which Deco is upstream.
If the integration cannot resolve an upstream Deco, the card can show
**Ethernet** and **Online** without drawing a line. Since v4.6.3, you can
[choose an upstream Deco](Configuration#mesh-topology) in the integration
options when you know the link. You do not need to update the Lovelace card.

If a saved manual link is not used, check that the satellite still reports
Ethernet, the selected peer is online, and the choice would not create a loop.
A reported link always wins. In **Developer Tools > States**, check the
satellite's Deco tracker for `deco_device` and `uplink_source`.

## Trackers become unavailable after one node fails

Update first. Current releases handle per-node client failures independently, preserve known state for failed nodes, and use bounded global fallback behavior. If all trackers still become unavailable, provide diagnostics and logs showing the first failing node request.

## Extra or combined devices

Home Assistant combines devices from different integrations when they share identifiers such as a MAC address. This is expected. Disable **Link client trackers to devices by MAC address** to prevent future matching. Existing combined devices may need manual cleanup.

## Client access controls are missing or the block status is unexpected

- Check that v4.0.0 or later is installed and **Show experimental client blocking controls** is enabled for the intended Deco entry. The controls are on the main Deco device, not on the client device.
- The controls only appear after a successful block list read at setup. If the Deco was temporarily unavailable, reload the integration and check again. Legacy encrypted sessions are unsupported.
- After changing a rule in the Deco app, press **Refresh client block list**. If Home Assistant could not verify a change, check the app before retrying.
- If a client is listed as blocked but still responds locally, distinguish access over your LAN from Internet access. The integration reports the Deco rule; firmware determines which traffic it blocks.

See [Client Access](Entities-and-Actions#client-access-experimental) for the full procedure.

## Client renaming controls are missing or the rename was not verified

- Install v4.1.0 or later and enable **Show experimental client renaming controls** on the intended Deco entry. Look on the main Deco device, not on the client device. The option is separate from client blocking.
- If the client is not selectable, make sure it is connected and regular client polling is running. The controls use the existing client list.
- Press Enter in the name field before pressing **Apply**. If the action reports a failure, check the app before retrying; the Deco may have accepted a change that Home Assistant could not verify.
- Legacy encrypted firmware cannot rename clients through this integration. If the firmware does not report the existing client type, no rename is sent.

See [Client Renaming](Entities-and-Actions#client-renaming-experimental) for the full procedure.

## Firmware update broke the integration

TP-Link changes local endpoints between firmware releases. Include the exact model, hardware revision, full firmware build, and whether the local web UI and Deco app still return correct data. Do not assume that behavior from another hardware revision applies to yours.

See [[Diagnostics-and-Bug-Reports]] before opening an issue.
