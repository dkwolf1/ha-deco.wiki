# Installation

## Requirements

- Home Assistant 2025.12 or newer
- Local network access from Home Assistant to the main Deco
- Access to the Deco's local web administration page
- The Deco **owner** account password
- Username `admin`

Manager accounts are intended for the mobile app and do not authenticate against the local web API used by this integration.

## Marketplace or HACS

Add the repository below as a custom integration repository under **Settings > Marketplace** (Home Assistant 2026.11 and newer) or **HACS > Integrations** (older versions). Install the integration, then restart Home Assistant.

Repository URL:

```text
https://github.com/dkwolf1/ha-deco
```

## Manual installation

1. Open the Home Assistant configuration directory containing `configuration.yaml`.
2. Create `custom_components` if it does not exist.
3. Copy the complete `custom_components/tplink_deco` directory from the release into:

   ```text
   <config>/custom_components/tplink_deco
   ```

4. Confirm that this file exists:

   ```text
   <config>/custom_components/tplink_deco/manifest.json
   ```

5. Restart Home Assistant completely.

Do not copy only `__init__.py`, and do not create an extra nested directory such as `custom_components/tplink_deco/tplink_deco`.

## Switching from the original repository

Both repositories use the same integration domain and the same `custom_components/tplink_deco` directory. Do not install or manage both copies at once. Create a Home Assistant backup before switching.

**Marketplace (Home Assistant 2026.11):** If the original repository is installed and Marketplace shows **TP-Link Deco is in use**, cancel the uninstall prompt. Marketplace requires the existing Deco configuration to be removed before it will uninstall that download. It also blocks installation from the new repository while the original owns the directory. There is no supported in-place switch through that prompt that preserves your setup.

- To keep your existing configuration, devices, and entity IDs, do not select **Delete and uninstall** or delete the Deco entry under **Devices & services**. You can stay on the original installation if you prefer not to use the workaround below. Follow [Home Assistant Core #190454](https://github.com/home-assistant/core/issues/190454) for progress on a supported way to switch.
- If you are intentionally starting over, back up Home Assistant and note your settings and entity IDs first. Remove the old Deco setup and its Marketplace download, install `dkwolf1/ha-deco`, fully restart Home Assistant, and configure Deco again. Check automations and dashboards afterward; do not assume all entity IDs are preserved.
- If there is no existing Deco setup or download to migrate, use the normal [Marketplace installation steps](#marketplace-or-hacs) above.

**Advanced workaround (not officially supported):** If Marketplace reports that the `tplink_deco` directory belongs to the old repository, [a ha-deco user reported switching successfully](https://github.com/dkwolf1/ha-deco/issues/15#issuecomment-7106816875) without deleting their existing Deco integration by following [these steps](https://github.com/home-assistant/core/issues/190454#issuecomment-6772565967). The workaround edits Marketplace's repository metadata in `.storage`, not the Deco configuration. Make a full Home Assistant backup before attempting it. Do not select **Delete and uninstall** to resolve the conflict if you want to keep your existing Deco setup.

**Older HACS installations:** If HACS lets you remove only the old download, do that without removing the configured Deco integration. Install the latest stable release from `dkwolf1/ha-deco` as a custom repository, then fully restart Home Assistant. Verify the source repository, installed version, existing devices and entities, and polling. If the uninstall prompt also requires deleting the Deco configuration, cancel it and keep the existing installation.

## Add the integration

1. Open **Settings > Devices & services**.
2. Select **Add integration**.
3. Search for **TP-Link Deco**.
4. Choose **HTTPS (encrypted)** or **HTTP (legacy)** and enter the main Deco's
   matching address, for example `https://192.168.68.1` or `http://192.168.68.1`.
5. Leave the username as `admin` and enter the Deco owner password.
6. For HTTPS, use standard certificate verification or follow the
   [HTTPS fingerprint guide](Configuration#https-certificate-fingerprint) for a
   self-signed certificate. The HTTP form has no certificate controls.
   If neither HTTPS verification method is practical, see the
   [unverified HTTPS option and its risks](Configuration#https-without-certificate-verification).
7. Once connected, select the client polling interval and the default for new
   client trackers. Open advanced polling only to change the additional defaults.
8. Finish setup. To enable optional features later, use the
   [integration settings menu](Configuration#open-the-integration-options).

## Recommended account arrangement

Using the owner account in the Deco app or browser can invalidate the integration's active session. A stable arrangement is:

- reserve the owner credentials for Home Assistant;
- create a separate manager account for normal use of the Deco mobile app;
- remain signed out of owner sessions while diagnosing authentication problems.

## Integration does not appear after installation

Check all of the following:

- Home Assistant was fully restarted, not only reloaded;
- the directory is exactly `custom_components/tplink_deco`;
- `manifest.json` is directly inside that directory;
- the downloaded integration version is current;
- Marketplace or HACS does not show a pending restart or update;
- the Home Assistant log does not contain an import or requirements error.

For manual installations, compare the version in `manifest.json` with the release you intended to install.

## Updating an existing installation

Back up Home Assistant before updating. Use the current stable release unless a maintainer asks you to test a specific prerelease.

- For Marketplace/HACS, install the update and fully restart Home Assistant.
- For manual updates, back up the old integration folder and replace all files with the complete folder from the same release, including new Python modules and translations. Fully restart Home Assistant afterward.
- Do not delete the configured integration, its devices, or registry files merely to update the code.
- Verify the loaded version on the integration page. A reload alone does not replace already-imported Python modules.
- If an open browser session still shows a technical field name or a translation
  error after the restart, close the settings dialog and refresh the browser.

Updating an existing installation of `dkwolf1/ha-deco` from v4.0.0 to v4.1.0 does not require migrating configuration or recreating entities. [Client renaming controls](Entities-and-Actions#client-renaming-experimental) are off by default, and existing blocking settings are preserved. This is separate from [switching from the original repository](#switching-from-the-original-repository).

Historical beta releases remain available for reference. Use the [latest stable ha-deco release](https://github.com/dkwolf1/ha-deco/releases/latest) for normal use.
