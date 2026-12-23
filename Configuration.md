# Configuration

Since v4.5.0, new installations use a short setup wizard and existing entries
have a settings menu under **Settings > Devices & services > TP-Link Deco**.

## Open the integration options

For an existing installation, open **Settings > Devices & services >
TP-Link Deco** and choose the options for your mesh. The following menu layout
applies from v4.9.0. After editing, choose **Save changes** or **Back without
saving**. Saving only updates the selected section.

| Menu section | Guide |
| --- | --- |
| Connection and security | [HTTP, HTTPS and certificates](#connection-settings) |
| Wi-Fi and optimization | [Scan and optimize](#experimental-wi-fi-optimization), [Guest and IoT switches](#experimental-wi-fi-switches), [automations](#wifi-scan-and-optimization-automations) |
| LED control | [LED status and per-Deco control](#deco-leds) |
| Clients and DHCP | [Trackers](#device-and-entity-settings), [DHCP reservations](#dhcp-reservations), [blocking](#show-experimental-client-blocking-controls), [renaming](#show-experimental-client-renaming-controls), [Device naming](#name-prefixes-and-postfixes) |
| Mesh and satellites | [Ethernet uplinks](#mesh-topology) and [optional CPU and memory sensors](#satellite-performance) |
| Updates and logs | [Polling intervals, presence and timeouts](#polling-settings), [syslog forwarding](Syslog#configure-the-entry) |

The new installation wizard asks for the connection and basic polling settings.
You can show advanced polling during setup or change it later. Since v4.6.3,
setup also offers optional mesh topology settings when a wired satellite has no
reported uplink. The
Wi-Fi owner account and SSH settings appear only when enabling experimental
Wi-Fi controls; receiver fields appear only when enabling syslog.

## Mesh topology

Since **v4.6.3**, you can choose an upstream Deco for a wired satellite whose
uplink is unknown. This setting changes the displayed topology only; it does not
change the Deco configuration or the network.

1. During setup, choose **Set Ethernet uplink** when offered. For an existing
   integration, open the correct mesh's options and choose **Mesh topology**.
2. Select the wired satellite, then the upstream Deco in that same mesh. Leave
   it unset if the path is unknown or both nodes connect to a shared switch with
   no clear upstream Deco.
3. In the integration options, select **Save changes** to apply the choice.
   To remove it later, select the same satellite and enable **Remove saved uplink**.

A link reported by the Deco always takes priority. A manual link is not used
if the satellite is on Wi-Fi, either endpoint is offline, or the link would
create a loop. The existing [Deco Lovelace card](https://github.com/dkwolf1/ha-tplink-card)
can show the link without a card update.

## Connection settings

Choose **HTTPS (encrypted)** or **HTTP (legacy)** first. Only the HTTPS form
offers certificate choices. A connection that stays on HTTP is not encrypted.
For an existing entry, the menu shows the stored connection method and labels
the other choice as a switch. Opening it does not change anything, and its
address starts blank. The confirmation shows the saved and proposed methods
and whether the HTTPS fingerprint will be retained, replaced, or removed.
If you change nothing, the review shows **No changes** and has no save button.
No reinstall, reset, or re-enrollment is required for an existing connection.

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

<a name="verify-ssl-certificate-is-valid"></a>

### Standard HTTPS verification

Use standard verification when Home Assistant trusts the certificate and the
address matches it. For self-signed HTTPS, pin an independently verified
fingerprint. If neither is practical, see
[HTTPS without certificate verification](#https-without-certificate-verification).

### HTTPS certificate fingerprint

For a self-signed certificate, use an independently verified SHA-256 pin rather
than leaving HTTPS unverified. Enter the direct HTTPS address of the main Deco.
Choose whether to retrieve the fingerprint or enter one you have verified.

1. Select **HTTPS** and choose **Retrieve HTTPS fingerprint** or **Enter HTTPS
   fingerprint manually**.
2. Compare the full SHA-256 value with one obtained from a trusted copy of the
   Deco server certificate. The manual field accepts 64 hexadecimal characters
   with or without colons.
3. Confirm the fingerprint. The integration tests the pinned connection before
   saving. For an existing entry, review the proposal and select **Save changes**.

Retrieval only opens a TLS connection and does not send an HTTP request or
credentials. The confirmation shows the saved and retrieved fingerprints and
whether confirming will replace the old pin. Independently verify the retrieved
fingerprint before trusting it; first-use retrieval alone does not establish
the identity of the router. Once confirmed, the integration checks the pin
instead of the normal certificate authority and hostname checks. A mismatch
stops the connection before login.

To clear the pin, choose another connection method, confirm the applicable
warning, and save. A failed pin check never falls back to HTTP or unverified
HTTPS. If a changed certificate is genuine, independently verify
its replacement before confirming it. The HTTPS fingerprint is separate from
the SSH fingerprint used for experimental Wi-Fi controls.

#### Recover when the main Deco certificate changes

Since **v4.9.1**, open **Settings > System > Repairs** and select the main
Deco HTTPS certificate repair. This also works when Home Assistant is
retrying setup (`setup_retry`) and the integration options cannot open.
Compare the saved and current SHA-256 fingerprints. Verify the replacement
independently before confirming it. The repair tests a pinned, read-only
connection before replacing the pin. A failed test leaves the saved pin in
place. On success, the existing integration entry reloads without changing
its entity IDs or turning off pin verification.

Confirmed on a BE25 with Home Assistant 2026.12.3: all 284 existing entity
IDs were retained and polling recovered on all four nodes. See
[the test report](https://github.com/dkwolf1/ha-deco/issues/73#issuecomment-7967802248).

### HTTPS without certificate verification

Available from v4.6.1. Use this only on a trusted local network when standard
certificate verification and a stable fingerprint are impractical. HTTPS
encrypts traffic, but without verification Home Assistant cannot confirm that
it is talking to your Deco.

1. Open the integration options and choose **Connection and security > HTTPS**.
   Keep the main Deco's direct HTTPS address.
2. Select **No certificate verification (less secure)** and confirm the warning.
   Home Assistant does not attempt login in this mode before you confirm.
3. Review the change and select **Save changes**. An existing fingerprint is
   removed only on save; **Back without saving** keeps it.

Existing entries are not switched automatically. You can later select standard
verification or set an independently verified fingerprint again without
removing the integration. On one BE65 in AP mode, polling continued through
a certificate replacement with this option enabled; see [issue #49](https://github.com/dkwolf1/ha-deco/issues/49#issuecomment-7613183416).

<a name="experimental-wi-fi-optimization-v420-beta1"></a>

## Experimental Wi-Fi optimization

Available since v4.2.0. The feature is experimental and off by default.
Open **Wi-Fi and optimization** in the entry's settings to configure it.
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

<a name="wifi-scan-and-optimization-automations"></a>

### Wi-Fi scan and optimization automations

Since v4.4.0, Home Assistant automations can use `tplink_deco.scan_wifi` and
`tplink_deco.optimize_wifi`. In the Deco entry options, first configure
experimental Wi-Fi controls, then enable **Allow Wi-Fi scans and optimization via
automations**. Leave it off to use only the manual buttons.

Choose the same Deco entry in both actions. Continue only when the scan returns
`can_optimize: true`, then pass its short-lived, one-time `scan_id` to the
optimization action. If the Deco does not confirm the scan or does not recommend
optimization, stop without making changes.

**Warning:** An opted-in automation can change channels and briefly disconnect
devices without a second confirmation. Consider testing a scan-only automation
first. The manual optimization button still requires a second press from the
same administrator within 30 seconds. Do not mix manual and automated scans in
the same run: a new scan invalidates the previous scan ID.

#### Import the Wi-Fi optimization blueprint

[Import the blueprint in Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdkwolf1%2Fha-deco%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fscheduled_wifi_optimization.yaml)

Create an automation from the blueprint and select your Deco mesh, scan days
and time. It defaults to Monday and Thursday at 04:00, in scan-only mode.
Enable **Apply confirmed recommendations** to let it optimize your Wi-Fi.

To get a notification after a measured change, select at least one channel
sensor from the same mesh and add a notification action. Use
`{{ deco_notification_title }}` for the title and
`{{ deco_notification_message }}` for the message. Sensors and notification
actions are optional. If the Deco does not confirm the optimization or no
change can be measured, the notification action does not run.

#### Scheduled optimization with a notification

This example runs **Monday and Thursday at 04:00**, in Home Assistant's local
time. It only sends a notification after the Deco acknowledges optimization,
reports optimal channel quality, and at least one available channel or channel
width reading changes. The notification shows the before and after readings.

In the YAML editor for a new automation, replace `YOUR_DECO_CONFIG_ENTRY_ID`,
both channel sensor entity IDs, and `notify.mobile_app_phone`. Use the 2.4 GHz
and 5 GHz **channel** sensors of your main Deco, not the channel-width sensors.
To find the config entry ID, select your Deco in the **Scan Wi-Fi** action in
Developer Tools and switch to YAML mode without running it. If your firmware
does not expose the channel sensors, this example cannot verify changes for the
notification.

```yaml
alias: Optimize Deco Wi-Fi on Monday and Thursday
mode: single

triggers:
  - trigger: time
    at: "04:00:00"

conditions:
  - condition: time
    weekday: [mon, thu]

variables:
  deco: "YOUR_DECO_CONFIG_ENTRY_ID"
  channel_24: sensor.main_deco_wifi_channel_2_4_ghz
  channel_5: sensor.main_deco_wifi_channel_5_ghz_1

actions:
  - action: homeassistant.update_entity
    target:
      entity_id: "{{ channel_24 }}"
  - variables:
      before: >-
        {{ [states(channel_24) | int(-1), state_attr(channel_24, 'channel_width_mhz') | int(-1),
            states(channel_5) | int(-1), state_attr(channel_5, 'channel_width_mhz') | int(-1)] }}
  - action: tplink_deco.scan_wifi
    data:
      config_entry_id: "{{ deco }}"
    response_variable: scan
  - condition: template
    value_template: "{{ scan.get('can_optimize') == true and scan.get('scan_id') }}"
  - action: tplink_deco.optimize_wifi
    data:
      config_entry_id: "{{ deco }}"
      scan_id: "{{ scan.scan_id }}"
    response_variable: result
  - condition: template
    value_template: >-
      {{ result.get('outcome') == 'advice_cleared'
         and result.get('acknowledged') == true }}
  - variables:
      after: >-
        {{ [states(channel_24) | int(-1), state_attr(channel_24, 'channel_width_mhz') | int(-1),
            states(channel_5) | int(-1), state_attr(channel_5, 'channel_width_mhz') | int(-1)] }}
  - condition: template
    value_template: >-
      {% set ns = namespace(changed=false) %}
      {% for old, new in zip(before, after) %}
        {% if old > 0 and new > 0 and old != new %}
          {% set ns.changed = true %}
        {% endif %}
      {% endfor %}
      {{ ns.changed }}
  - action: notify.mobile_app_phone
    data:
      title: Deco Wi-Fi optimized
      message: |-
        {% macro show(value) -%}
          {{ value if value > 0 else 'unknown' }}
        {%- endmacro %}
        Deco advice: optimization recommended → optimal.
        2.4 GHz: channel {{ show(before[0]) }} → {{ show(after[0]) }}, width {{ show(before[1]) }} → {{ show(after[1]) }} MHz.
        5 GHz: channel {{ show(before[2]) }} → {{ show(after[2]) }}, width {{ show(before[3]) }} → {{ show(after[3]) }} MHz.
```

#### SSH fingerprint changes

If a key changes unexpectedly, do not accept it. Verify the address and reason
for the change first. Since **v4.9.1**, a detected change opens a separate
repair under **Settings > System > Repairs**. It shows the saved and current
SSH fingerprints and tests the replacement with a read-only request after
you confirm it. Canceling or a failed test leaves the saved key unchanged.
You can still use **Retrieve and confirm the SSH fingerprint again** in
the integration options. This key is separate from all HTTPS fingerprints.
Wi-Fi optimization commands are not retried automatically by the repair.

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

## Satellite performance

Since **v4.8.0**, Home Assistant can read CPU and memory directly from
compatible satellites over HTTPS. This is optional per node and separate
from the main Deco's existing performance readings.

1. Open **Mesh and satellites > Satellite performance (experimental) > Fetch HTTPS fingerprints**
   in the integration options. Select one or more available satellites.
2. Verify each shown SHA-256 HTTPS certificate fingerprint independently.
   The initial retrieval sends no login credentials; it does not prove a
   satellite's identity. Do not use the main Deco's or the SSH fingerprint.
3. Confirm the fingerprints and select **Save changes**. The CPU and memory
   sensors appear under **Diagnostics** on each selected satellite.

**Enter manually or disable** lets you supply a verified fingerprint for a
single node or remove its saved enrollment. Since **v4.9.1**, if a satellite
presents a changed HTTPS certificate, its own repair under **Settings >
System > Repairs** shows both fingerprints. Only confirm a replacement you
have independently verified. Home Assistant tests a pinned CPU/RAM read
before saving it. A login rejection is reported separately and does not
replace a pin. Other Deco readings continue independently.

Satellite readings refresh about once a minute when polling is enabled.
Readings were verified on X50 and M4R; certificate recovery was also
confirmed on two [XE75 satellites](https://github.com/dkwolf1/ha-deco/issues/71#issuecomment-7971991862)
with firmware `1.5.0 Build 20260603 Rel. 14401`. Other firmware may differ.

## Deco LEDs

Since **v4.9.0**, open **LED control** in the integration options and enable
**Show experimental LED status**. This feature reuses the saved TP-Link
owner account and verified **SSH** fingerprint from Wi-Fi optimization.
Keep that feature configured and enabled; there is no need to run a scan.

The **LED mode** diagnostic sensor appears on supported Decos. It shows the
configured mode, not the physical LED's current state. **Follows main Deco**
is read-only. Where available, it also shows the main Deco's mode and times.

To change one Deco, first enable **individual LED control** in the Deco app
and make sure the Deco already has its own profile. As an
administrator, open **Developer Tools > Actions** and use one of:

- **Turn Deco LED on or off (experimental)** for Always on or Always off.
- **Set Deco LED schedule (experimental)** for Scheduled off. Enter
  both start and end times. Schedules crossing midnight are supported.

Select one Deco and explicitly confirm. The integration checks the other
individual profiles after writing. Changing the main Deco also affects any
nodes that follow it; it does not change the profiles of independently
controlled satellites. If verification fails, check the Deco app before
retrying. There is no mesh-wide action. The schedule is saved on the Deco.
Tested on X50 satellites in AP mode; an M4R follower was read-only.

## DHCP reservations

Since **v4.7.0**, ha-deco can read a compatible Deco's IPv4 DHCP reservation
table and, if explicitly enabled, add a reservation for a connected client.
Since **v4.8.0**, the same opt-in permits removing a reservation.
These are reservations managed by the Deco, not static IP settings on the client.

### Operating mode

The main Deco's **Operating mode** diagnostic sensor reads the firmware's
`sysmode` field. Each reservation action checks the mode again before writing;
it does not rely on the last value shown by the sensor.

| Operating mode | Can Home Assistant add or remove a reservation? |
| --- | --- |
| Router | Yes, if the Deco provides DHCP, the firmware supports the action, and the experimental option is enabled. |
| Access point | No. Manage reservations on the router that provides DHCP for the network. |
| Unknown | No. If the firmware does not return a usable mode, the action stops without writing. |

### View existing reservations

- On the main Deco's device page under **Diagnostics**, **DHCP address
  reservations** shows the count. Its attributes include the reservation
  table and, when reported, the maximum number of entries. The table lists
  the reserved IPv4 address, MAC address and known client name.
- On a Deco client tracker, `reserved_ip` is the address the Deco should
  assign to that client. It is not necessarily the address the client is
  using right now. A tracker may pick up a changed reservation on its next
  update.
- Reading does not require the experimental write option. If the firmware
  does not expose a readable table, the reservation sensor may be absent.
  An absent sensor does not mean there are zero reservations. In access
  point mode, an empty table says nothing about your main router's
  reservations.

### Reserve a client's current IP

> **Warning:** Adding a DHCP reservation can briefly interrupt Wi-Fi. Test at
> a time when a short interruption is acceptable.

1. In **Settings > Devices & services > TP-Link Deco**, open the options for
   the mesh. Under **Clients and DHCP**, enable **Allow DHCP reservation
   changes (experimental)** and save. This option is off by default.
2. As a Home Assistant administrator, open **Developer Tools > Actions >
   Reserve current client IP (experimental)**. Select an online client's
   Deco tracker, not a Deco node. The integration uses the current IPv4
   address reported by the Deco; you do not enter an address yourself.
3. Run the action. The integration reads the table back to confirm the
   reservation. A new entry returns `changed: true` and `reserved_ip`.
   If the same reservation already exists, it returns `changed: false`
   without writing a duplicate.

The action does not overwrite a different reservation for the same client
or use an IP already reserved for another client. It does not choose an
arbitrary IP, edit a reservation in place, or manage an external DHCP server.
Use the Deco app to edit a reservation. If a write cannot be confirmed, check
the app before retrying.

### Remove a DHCP reservation

> **Warning:** Removing a reservation can briefly interrupt Wi-Fi. The
> client may keep its current IP until its DHCP lease renews.

1. Enable **Allow DHCP reservation changes (experimental)** in the mesh options.
2. As a Home Assistant administrator, open **Developer Tools > Actions >
   Remove DHCP reservation (experimental)**. Select the client's Deco tracker,
   enable **Confirm removal**, and run the action.
3. A verified removal returns `changed: true` and the former `removed_ip`.
   If the reservation was already absent, the action does not write and
   returns `changed: false` and `removed_ip: null`.

The action only removes the reservation for that client. It cannot change
reservations on another DHCP server. Jan confirmed removal and a no-op on
repeat on his [X55/XE75 mesh in router mode](https://github.com/dkwolf1/ha-deco/pull/51#issuecomment-7728798428).

### Confirmed hardware

- [Jan Vilhuber's X55/XE75 mesh](https://github.com/dkwolf1/ha-deco/pull/51#issuecomment-7703576673):
  X55 firmware 1.11.1 in router mode, four XE75 satellites, Home Assistant
  2026.12.2. Two reservations were added successfully; repeating the action
  did not create a duplicate. Wi-Fi clients briefly disconnected, including
  when the equivalent operation was performed in the Deco app.
- **X50 in access point mode:** the local read returned `sysmode: AP`.
  This confirms mode detection on that setup, not reservation writing.

Other models and firmware may report the mode differently or omit the table.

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
