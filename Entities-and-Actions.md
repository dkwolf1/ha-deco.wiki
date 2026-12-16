# Entities and Actions

Entity availability depends on model, firmware, reported data, and whether optional entities are enabled.

## Device trackers

### Deco trackers

One tracker is created for each discovered Deco node. Attributes can include model, hardware and firmware versions, online state, connection type, BSSIDs, backhaul information, signal data, and parent Deco information.

When an upstream Deco is known, the tracker exposes `deco_mac` and
`deco_device`. Since v4.6.3, `uplink_source` is `reported` for an
automatically resolved link or `manual` for a configured Ethernet fallback.
When no link is known, these attributes are omitted; the tracker can still
report Ethernet and be online. See [Mesh topology](Configuration#mesh-topology).

The main Deco also has an **Operating mode** diagnostic and, on supported
firmware, a **DHCP address reservations** sensor. See [DHCP reservations](Configuration#dhcp-reservations).

### Client trackers

One tracker is created for each known client. Attributes can include:

- MAC and IP address
- connection type and network interface
- current upload and download rate
- connected Deco name and identifier
- `reserved_ip` when the reservation table is available, separate from the
  current IP address

Last descriptive attributes can be retained after a client disconnects.
The disconnected client's rate is excluded from throughput totals. Since
v4.4.0, if per-node replies disagree, an online Wi-Fi report wins over a
competing wired report. If equally plausible replies point to different nodes,
the tracker does not report a specific connected Deco.

### Notify when a client tracker is created

To notify when Home Assistant registers a new Deco tracker, use the
`entity_registry_updated` event. This fires when the entity is created, not
every time a client connects or roams. Replace the example notify action
with your own.

```yaml
alias: Notify about a new Deco tracker
triggers:
  - trigger: event
    event_type: entity_registry_updated
    event_data:
      action: create
conditions:
  - condition: template
    value_template: >-
      {% set id = trigger.event.data.entity_id %}
      {{ id.startswith('device_tracker.') and id in integration_entities('tplink_deco') }}
actions:
  - action: notify.mobile_app_phone
    data:
      message: "New Deco tracker: {{ trigger.event.data.entity_id }}"
```

## Sensors

Depending on available data, the integration creates:

- total and per-Deco upload/download rates
- connected client count
- IP address
- 2.4 GHz and 5 GHz BSSID
- backhaul type, speed, and maximum speed
- CPU and memory usage, raw and smoothed, on the main Deco
- [CPU and memory usage per satellite](Configuration#satellite-performance)
  after optional HTTPS fingerprint enrollment, on supported firmware (v4.8.0)
- [LED mode](Configuration#deco-leds) per supported Deco (v4.9.0)
- mobile data usage on supported cellular Deco firmware
- Deco and client coordinator response times
- last successful update timestamps
- client timeout count and query mode
- last Deco and client errors
- last mesh check timestamp and per-node results (v4.6.0)
- [Operating mode](Configuration#operating-mode) on the main Deco: Router,
  Access point, or Unknown (v4.7.0)
- [DHCP address reservations](Configuration#view-existing-reservations) on the
  main Deco: reservation count and a read-only table on supported firmware
  (v4.7.0)

Most technical sensors appear in the device's **Diagnostics** section. Many
diagnostic entities are disabled by default; enable the ones you need in the
entity registry.

## Binary sensors

- Deco online
- Internet online
- Main WiFi status (disabled by default)
- Guest WiFi status
- IoT WiFi status

WiFi status sensors are read-only and do not switch networks on or off. The
optional switches introduced in v4.2.0 are separate entities.

### Wi-Fi channels and advice

Under **Diagnostics**, supported firmware can expose per-band channel and
channel width (MHz). The optional Wi-Fi advice sensor shows the Deco's verdict
after an on-demand request. See [Experimental Wi-Fi optimization](Configuration#experimental-wi-fi-optimization) for setup and [Supported Devices and Firmware](Supported-Devices-and-Firmware#experimental-wi-fi-controls) for the X50, XE75, and XE75 Pro test results.

For automations, use `tplink_deco.scan_wifi` and `tplink_deco.optimize_wifi`
instead of calling the manual buttons. Both require opt-in per Deco entry.
See [Wi-Fi scan and optimization automations](Configuration#wifi-scan-and-optimization-automations).

## Controls

- `switch.deco_polling` - pause or resume polling for one config entry
- `select.polling_interval` - select 10, 30, 60, or 120 seconds
- `button.refresh_deco_status` - refresh nodes and topology immediately
- **Check mesh health** - run a manual reachability check for one mesh (v4.6.0)

Entity IDs can differ when Home Assistant resolves naming conflicts. Use the entity registry instead of assuming an exact entity ID.

**Device page change in v4.2.0:** Polling, polling interval, blocking and
renaming move to **Configuration**. Existing entity IDs remain unchanged.
**Scan Wi-Fi** appears under **Controls**; **Optimize Wi-Fi** is
under **Configuration** when enabled. The **Guest Wi-Fi** and
**IoT Wi-Fi 2.4 GHz** switches also appear there after you enable them.
See [setup and limitations](Configuration#experimental-wi-fi-switches).

Since v3.15.0, polling switches use entry-specific unique IDs. The legacy registry entry is migrated for its owning entry so its entity ID is retained.

### Mesh Health Check

On the main Deco's device page, choose **Controls > Check mesh health**. Home
Assistant sends five ICMP requests to the last known address of each known Deco
in that mesh. Under **Diagnostics**, open **Last mesh check** and view its
attributes for the total, replies, and per-node details. This is separate from
the normal Deco status and does not change any network settings.

Since v4.7.1, the last check time and per-node results are restored after
Home Assistant restarts or the integration reloads. These are the previous
results, not a fresh measurement. Run a new check to update them.

| Result | What it means |
| --- | --- |
| Replies | How many requests got an answer. One missed reply is a snapshot, not proof of a fault. |
| Average response time | Round-trip time in milliseconds, averaged over the replies that arrived. It does not measure internet speed. |
| Connection | The last reported LAN (Ethernet) or Wi-Fi bands. Two bands means both were reported, not that the ping used both. The main Deco does not normally report a backhaul. |
| No reply | Home Assistant sent the requests but received no answer. This does not prove that the Deco is offline. |
| No address / probe unavailable | Home Assistant had no usable address, or could not perform the measurement. Neither means packet loss. |

Compare several checks under similar conditions before drawing conclusions
about occasional packet loss or high response times. This check measures
reachability from Home Assistant to the Decos; it does not measure internet
speed, client connectivity, or Wi-Fi interference.

The [mesh health action](#check-deco-mesh-health) returns the same report. The
button and action were tested on a mixed X50/M4R mesh, including with a satellite
disconnected. Some setups may block ICMP or not report the connection type.

### Reboot buttons (v4.3.0)

Both buttons are disabled by default. Go to **Settings > Devices & services >
Entities**, show disabled entities, and enable the buttons you need. Open the
Deco device page and find them under **Configuration**.

- **Reboot Deco** targets only the selected Deco.
- **Reboot mesh** is on the main Deco of a multi-node entry. It targets all
  online nodes in that entry and is unavailable when fewer than two are online.
  It cannot reboot nodes from another config entry.

Only a signed-in Home Assistant administrator can use the buttons. The first
press states how many nodes will restart. Press the same button again within
30 seconds with the same administrator account to confirm. If the target list
changes, confirm again. The network may temporarily disconnect.

If the command is not confirmed, it might already have reached the Deco.
Wait for reconnection before trying again. The integration checks status
afterward but does not automatically repeat the reboot.
The [existing reboot action](#reboot-deco-nodes) remains available.

### Client access (experimental)

Available in v4.0.0 and later on supported firmware. Tested on the Deco X50;
legacy encrypted sessions are not supported.

1. As a Home Assistant administrator, open **Settings > Devices & services > TP-Link Deco**, then open the options for your Deco entry.
2. Turn on **Show experimental client blocking controls** and save.
3. Open the **main Deco** device. Under **Configuration** (or **Controls** before v4.2.0), use **Client access: 1. Select client**. Check the name and MAC address before proceeding.
4. Press **Client access: 2. Block** or **Client access: 3. Unblock**. Only test with a device you can safely disconnect. Do not select Home Assistant or the device you need to recover access.
5. Use **Client access: 4. Refresh block list** after changes in the Deco app. A successful Home Assistant write is verified against the block list.

The numbered labels are new in v4.1.0. On v4.0.0, look for **Client access**,
**Block client**, **Unblock client**, and **Refresh client block list**. In
Dutch, the v4.1.0 controls start with **Blokkering**.

Blocking requires a known Deco client. Blocked clients remain selectable even
if they disappear from the online list. The displayed status describes the
router rule, not a test of connectivity: a local service may remain reachable
depending on how the firmware enforces the rule. Ordinary polling and tracker
settings do not need to change.

### Client renaming (experimental)

Available in v4.1.0 and later on supported firmware. The maintainer tested the
action and device controls on a Deco X50. Legacy encrypted sessions do not
support renaming.

1. As a Home Assistant administrator, open the options for the intended Deco entry.
2. Enable **Show experimental client renaming controls** and save.
3. Open the **main Deco** device. Under **Configuration** (or **Controls** before v4.2.0), use **Client rename: 1. Select client** to select a connected client. This selection is separate from blocking.
4. Enter the name in **Client rename: 2. New name** and press Enter to save the draft.
5. Press **Client rename: 3. Apply** to send the change to the Deco.

In Dutch, these controls start with **Clientnaam**. The name must be printable,
nonempty, and at most 32 UTF-8 bytes. Selecting another client or clearing the
selection discards the draft. The Deco name is verified after the write, and
Home Assistant can pick up the changed display name during normal polling.
Entity IDs do not change.

## Actions

### Check Deco mesh health

```yaml
action: tplink_deco.check_mesh_health
data:
  config_entry_id: YOUR_DECO_CONFIG_ENTRY_ID
response_variable: deco_mesh
```

Omit `config_entry_id` only when there is one loaded Deco entry. The response
includes `checked_at`, `nodes_total`, `nodes_responding`, and `nodes`.
Each node includes a `connections` list (empty when unknown), the original
`backhaul` when reported, and a status. Packet counts and response time are
available when the probe ran; response time is null if there were no replies.
The action returns `running` if a check for that mesh is already in progress.

### Reserve current client IP (experimental)

`tplink_deco.reserve_current_ip` takes the `entity_id` of an online Deco
client tracker. It can return `changed` and `reserved_ip` after verification.
It requires administrator access, explicit opt-in, and Deco router mode.
See [Reserve a client's current IP](Configuration#reserve-a-clients-current-ip)
for setup, supported behavior and the Wi-Fi interruption warning.

### Remove DHCP reservation (experimental)

`tplink_deco.remove_dhcp_reservation` takes the `entity_id` of a Deco client
tracker and requires `confirm: true`, administrator access, explicit opt-in,
and Deco router mode. It can return `changed` and `removed_ip` after verification.
See [DHCP removal](Configuration#remove-a-dhcp-reservation) for the Wi-Fi warning
and details about active leases.

### Deco LEDs (v4.9.0)

The sensor with translation key `led_mode` is attached to each supported
Deco. Its states are `always_on`, `always_off`, `scheduled_off` and
`follows_main`. Optional attributes are `off_from` and `off_until` (HH:MM)
and `main_mode` for followers. A true `can_control` attribute indicates a
Deco eligible for the actions; each action revalidates the target.

| Action | Required fields |
| --- | --- |
| `tplink_deco.set_deco_led` | `device_id`, `mode` (`always_on` or `always_off`), `confirm: true` |
| `tplink_deco.set_deco_led_schedule` | `device_id`, `off_from`, `off_until`, `confirm: true` |

Use the Home Assistant device registry ID, not an entity ID or MAC. These
experimental actions require a signed-in administrator and one online
Deco with a supported individual profile. Followers reflect changes to the
main Deco. A verified result can return `changed` and
`other_profiles_unchanged`; the latter refers to independently stored
profiles. See [LED setup](Configuration#deco-leds).

### Scan and optimize Wi-Fi (v4.4.0)

| Action | Required data | Optional response |
| --- | --- | --- |
| `tplink_deco.scan_wifi` | `config_entry_id` | `outcome`, `advice` and `acknowledged` when available, plus `can_optimize`. A `scan_id` is returned only when optimization can proceed. |
| `tplink_deco.optimize_wifi` | Same `config_entry_id` and a fresh `scan_id` | `outcome`, `advice`, and `acknowledged` when available. |

Both require the experimental Wi-Fi controls and the automation opt-in for
that Deco entry. Direct calls from a signed-in user require an administrator.
These actions are separate from the manual buttons. In scripts and
automations, capture the scan response with `response_variable` and stop
unless `can_optimize` is true. The scan ID expires after five minutes, is valid
for one use, and is invalidated by a new scan. Wi-Fi can briefly disconnect
during optimization. See the [setup guide](Configuration#wifi-scan-and-optimization-automations)
and [YAML example](https://github.com/dkwolf1/ha-deco#schedule-wi-fi-scans-and-optimization).

### Set client blocked (experimental)

In **Developer tools > Actions**, administrators can call
`tplink_deco.set_client_blocked` without enabling the optional device controls.

```yaml
action: tplink_deco.set_client_blocked
data:
  mac: "02:00:00:00:00:01"
  blocked: true
```

Replace the example MAC with the client's MAC. Set `blocked: false` to unblock.
Select the Deco entry (the `config_entry_id` field) when more than one is loaded.
The optional response contains `blocked` (the verified rule state) and
`changed` (whether the action changed the rule).

### Rename client action (experimental)

In **Developer tools > Actions**, administrators can call
`tplink_deco.rename_client` without enabling the device controls.

```yaml
action: tplink_deco.rename_client
data:
  mac: "02:00:00:00:00:01"
  name: "Living room display"
```

Replace the example MAC with the connected client's MAC. Select the Deco entry
(`config_entry_id`) when more than one entry is loaded. The optional response has
`name` and `changed`; if the name was already correct, no write is sent and
`changed` is false. If the Deco cannot verify a change, check the Deco app
before retrying.

### Pause and resume polling

Since v4.6.2, these actions target one loaded Deco mesh. With one mesh you can
omit `config_entry_id`. With more than one, select the Deco entry in the
action editor or set the ID explicitly in YAML. The **Polling** switch still
controls its own entry.

```yaml
action: tplink_deco.pause_polling
```

```yaml
action: tplink_deco.resume_polling
data:
  config_entry_id: YOUR_DECO_CONFIG_ENTRY_ID
```

### Reboot Deco nodes

```yaml
action: tplink_deco.reboot_deco
data:
  device_id:
    - 0123456789abcdef0123456789abcdef
```

Select actual Deco nodes, not client devices. Since v4.6.2, all selected nodes
in a single action call must belong to the same loaded mesh. To restart nodes
in separate meshes, use a separate action call for each mesh. This does not
change the behavior of the device-page reboot buttons.

### Download the Deco system log

```yaml
action: tplink_deco.download_system_log
data:
  config_entry_id: 01JABCDEF0123456789ABCDEFG
  filename: deco.log
  log_level: WARNING
response_variable: system_log
```

Files are saved under:

```text
<config>/tplink_deco_logs
```

`config_entry_id` is optional when exactly one TP-Link Deco entry is loaded and required when multiple entries are loaded. A filename cannot contain a directory path.

In **Developer tools > Actions**, select `tplink_deco.download_system_log` and use the form to choose the entry. The YAML above is a script/automation action; omit `response_variable` in the interactive action editor. The response contains `path` and `line_count`.

Omitting `filename` uses `deco-<timestamp>.log`. An existing file with the same name is overwritten. This action downloads the router log; it is not the redacted Home Assistant diagnostics download.

The action is unavailable on legacy encrypted sessions such as the currently documented Deco S7 firmware. Router system logs are not automatically redacted; inspect them before sharing.

## Automatic syslog forwarding

Forwarding is configured in the integration options, not through a new sensor or download action. It is disabled by default and supports UDP or TCP. The first successful download establishes a starting position without sending old history. See [[Syslog]] for setup, limits and tests.
