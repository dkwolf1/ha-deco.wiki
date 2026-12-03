# Configuration

Configuration and reconfiguration are performed from **Settings > Devices & services > TP-Link Deco**.

## Connection settings

### Host

Enter the complete local address used to open the main Deco web interface:

```text
http://192.168.68.1
```

or:

```text
https://192.168.68.1
```

Do not enter the Deco cloud address, an app-only address, or the IP address of an unrelated gateway. If HTTP redirects to HTTPS, use the final HTTPS address directly.

### Username and password

- Username: `admin`
- Password: the Deco **owner** account password

Manager credentials do not work. Leading or trailing characters introduced by copy and paste can also cause `invalid_auth`.

### Verify SSL certificate is valid

Leave this enabled only when the Deco presents a certificate trusted by Home Assistant. Disable it when the browser reports a self-signed or untrusted local certificate.

Disabling verification does not change HTTPS encryption. It disables validation of the certificate's trust chain, which is commonly required for local router certificates.

<a name="experimental-wi-fi-optimization-v420-beta1"></a>

## Experimental Wi-Fi optimization

Available since v4.2.0. The feature is experimental and off by default.
To turn it off again, disable the experimental Wi-Fi option for that Deco entry.
Regular polling and read-only Wi-Fi status sensors continue to work separately.
Live scanning and optimization were tested on the Deco X50 (hardware 1.0,
firmware 1.11.1 Build 26081714 Rel. 32981). Community members also reported
successful manual optimization on both a mixed Deco XE75 mesh and a Deco XE75 Pro.
See the [reported hardware and firmware](Supported-Devices-and-Firmware#experimental-wi-fi-controls).
Support is not guaranteed on any other model, hardware revision, or firmware.

1. As a Home Assistant administrator, open **Settings > Devices & services > TP-Link Deco** and open the options for your Deco entry.
2. Enable **Enable experimental Wi-Fi optimization** and enter the TP-Link owner account email. The integration reuses the configured owner password. The first setup may need internet access to install its pinned dependency.
3. Submit the form. Home Assistant retrieves the main Deco's public SSH key without logging in. Verify that the displayed local address is your main Deco and confirm its fingerprint only on a trusted network. Compare with a previously verified fingerprint when available. No terminal is required.
4. Open the main Deco device. Press **Scan Wi-Fi** under **Controls**. Find the advice, channels, and channel widths under **Diagnostics**.
5. If the Deco recommends optimization, press **Optimize Wi-Fi** under **Configuration** twice within 30 seconds, using the same administrator account. Wi-Fi may briefly disconnect. Check the advice and channels again after reconnecting.

A scan acknowledgement does not by itself prove that a complete scan was
observed. The advice is a Deco verdict, not a list of neighboring networks.
There is no automatic background optimization unless you explicitly enable and
configure your own automation.

### Wi-Fi scan and optimization automations

Since v4.4.0, Home Assistant automations can use `tplink_deco.scan_wifi` and
`tplink_deco.optimize_wifi`. In the Deco entry options, first configure
experimental Wi-Fi controls, then enable **Allow Wi-Fi scans and optimization via
automations**. Leave it off to use only the manual buttons.

Use the [automation example](https://github.com/dkwolf1/ha-deco#schedule-wi-fi-scans-and-optimization)
or build it in the automation editor: choose the same Deco entry in both
actions, save the scan response in a variable, and continue only if it returns
`can_optimize: true`. Pass its short-lived, one-time `scan_id` to the optimization
action. Without an observed completed scan and a recommendation, do not optimize.

**Warning:** An opted-in automation can change channels and briefly disconnect
devices without a second confirmation. Consider testing a scan-only automation
first. The manual optimization button still requires a second press from the
same administrator within 30 seconds. Do not mix manual and automated scans in
the same run: a new scan invalidates the previous scan ID.

If a key changes unexpectedly, do not accept it. Verify the address and reason
for the change first. After an intentional replacement or reset, use
**Retrieve and confirm the SSH fingerprint again** to review the new key.
Canceling the confirmation leaves the saved settings unchanged.

> **Access Point mode:** One Deco X50 V1.0 mesh on firmware 1.11.1 Build
> 26081714 Rel. 32981 [refused the local connection on TCP port 20001](https://github.com/dkwolf1/ha-deco/issues/37).
> If your Deco refuses this connection, Wi-Fi optimization and the Guest and
> IoT Wi-Fi switches cannot be enabled. Regular HTTPS polling still worked on
> the reported setup. Support on other AP-mode setups has not been established.
> Since v4.3.0, the integration reports an explicit error when the Deco
> refuses this connection.

<a name="experimental-wi-fi-switches-v420-beta2"></a>

## Experimental Wi-Fi switches

The switches reuse the confirmed fingerprint and owner credentials from
[Experimental Wi-Fi optimization](#experimental-wi-fi-optimization).
The normal Wi-Fi status sensors work independently and remain read-only.

1. Configure and enable the experimental Wi-Fi option as described above.
2. Under **Settings > Devices & services > Entities**, show disabled entities and enable **Guest Wi-Fi** and/or **IoT Wi-Fi 2.4 GHz** for the main Deco.
3. Open the main Deco and use the switches under **Configuration** as a Home Assistant administrator. Compare the result with the Deco app.

Both switches were tested on a Deco X50 (hardware 1.0, firmware 1.11.1 Build
26081714 Rel. 32981). Guest Wi-Fi controls the two tested guest bands together.
For IoT Wi-Fi, keep the app set to **2.4 GHz only**. The switch does not change
the selected bands or security and will not write if 5 GHz IoT is active.
The XE75 and XE75 Pro optimization reports do not cover these switches.

> **Security warning (including Deco X50):** The Deco IoT network is a separate
> Wi-Fi name (SSID), not a separate IP subnet or VLAN. Turning on the IoT Wi-Fi
> switch does not isolate IoT devices from the main LAN. Treat both SSIDs as
> part of the same network unless you have explicitly configured and verified
> isolation. On supported firmware, [Device Isolation](https://www.tp-link.com/us/support/faq/3968/)
> is a separate setting in the Deco app and can affect local Home Assistant
> discovery and control. For subnet-level separation, use a dedicated VLAN or
> subnet with firewall rules that restrict traffic to the main LAN.

Switching off a network disconnects its clients. Use the Deco app for other
band combinations or if a change is unverified. The switches do not retry
an unconfirmed write automatically.

## Polling settings

### Polling interval

Controls regular performance, client, and optional endpoint updates.

- 10 seconds
- 30 seconds (default)
- 60 seconds
- 120 seconds

Short intervals provide fresher data but increase load on the Deco's embedded web server.

### Deco status polling interval

Controls `device_list` separately from client and performance polling.

- Minimum automatic interval: 10 seconds
- `0`: query `device_list` only during startup or a manual refresh

Use a longer interval or `0` when `device_list` briefly interrupts wireless backhaul on affected firmware. Client tracking and performance polling continue when automatic Deco status polling is disabled. Press **Refresh Deco status** after topology changes or adding a node.

### Consider home

How long a missing client remains home before its tracker changes to not home. Increase this when clients briefly disappear between polls.

### Timeout seconds

Maximum time to wait for a router request. Increasing this can help slow firmware, but the Deco may enforce its own timeout first.

### Timeout error retry count

Number of retries after a request timeout. Higher values can improve tolerance but also extend a slow polling cycle and increase router load.

## Device and entity settings

### Link client trackers to devices by MAC address

Enabled by default. Home Assistant may combine a Deco client tracker with a device from another integration when both expose the same MAC address.

Disable this option to keep client trackers separate. Existing combined devices may need to be removed manually after disabling it.

### Enable trackers for new clients

Default: off. Turn this on for a Deco integration entry to enable newly registered client trackers by default. Existing trackers keep their enabled or disabled state, and trackers for the Deco nodes themselves are unaffected. Home Assistant's **Disable new entities** setting still takes precedence.

### Show WiFi network names

Adds SSID attributes to the read-only WiFi status sensors. Passwords are never read. The attribute may be omitted when firmware does not expose a name.

### Name prefixes and postfixes

Optional prefixes and postfixes can be applied independently to clients and Deco nodes. Changing them changes displayed names; avoid repeatedly changing them when stable names are important to dashboards.

### Disable new entities by default

Open the integration menu, select **System options**, and disable **Enable newly added entities**. This is useful on networks with many transient clients.

## Runtime controls

- **Polling** switch: pauses or resumes all integration polling
- **Polling interval** select: changes the regular interval
- **Refresh Deco status** button: immediately refreshes `device_list`
- `tplink_deco.pause_polling` and `tplink_deco.resume_polling`: equivalent actions for automations

Each entry has an independent polling switch. Its unique ID is scoped to the entry, and migration preserves the existing switch entity ID. With multiple entries, use the individual switches: the pause/resume actions do not expose an entry selector and should not be treated as reliable per-mesh targeting.

Successful entry unload/reload stops coordinator activity before a best-effort logout. If a platform refuses to unload, runtime state is retained. A full HA restart is not itself proof that a router logout request was sent.

### Show experimental client blocking controls

Default: off. Enable this in the options for the Deco integration entry you want
to manage. If Home Assistant can read that mesh's block list, the controls appear
under **Controls** on the main Deco device. Disabling this option hides the
device controls; it does not remove existing Deco block rules or disable the
administrator-only action. See [Client Access](Entities-and-Actions#client-access-experimental) for instructions.

### Show experimental client renaming controls

Default: off. Available since v4.1.0. This adds a client selector, a draft name
field, and an Apply button to the main Deco device. Enable it independently of
client blocking. Disabling it hides the controls without reverting names or
disabling the administrator-only action. See [Client Renaming](Entities-and-Actions#client-renaming-experimental).

## Syslog forwarding

Available since v3.15.0 and disabled by default. Configure each entry independently.

| Option                                         | Default | Meaning                                                |
| ---------------------------------------------- | ------- | ------------------------------------------------------ |
| Forward the Deco system log to a syslog server | Off     | Enables background downloads and forwarding            |
| Syslog server host                             | Empty   | Receiver IP address or hostname; required when enabled |
| Syslog server port                             | 514     | Receiver port, from 1 to 65535                         |
| Syslog protocol                                | UDP     | UDP datagrams or newline-framed TCP                    |
| Minimum system log level to forward            | ALL     | Router-side severity filter                            |
| Syslog forwarding interval in seconds          | 300     | Independent download interval; minimum 60 seconds      |

Enter a host without `http://` or `https://`. Match the receiver's protocol and port exactly. Forwarding pauses with the entry's polling switch; a request already running may finish.

System-log downloads share the Deco API session and can delay other polling. Each poll sends at most the newest 1,000 new lines; older excess lines are discarded. Transport is unencrypted and logs are not redacted. See [[Syslog]] before enabling.
