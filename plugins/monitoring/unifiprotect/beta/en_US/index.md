# UniFi Protect Plugin

Jeedom connects directly to the UniFi Protect console via its [Official integration API](https://developer.ui.com/protect). The plugin detects the NVR, cameras, and doorbells. It receives camera events via WebSocket and updates the status of the devices via HTTPS.

## Update from the previous version

The username and password stored in the plugin are deleted upon update. Prepare an API key and check the scenarios that use the removed commands before running the device discovery. Existing devices are migrated only through this manually initiated discovery: the daily automatic synchronization creates new devices but does not modify those from the previous version.

During discovery, Jeedom reuses existing devices and retains the identifiers of compatible commands. The following commands are no longer available in the official API verified with Protect 7.4.119 and have been removed from the profiles.

- **Cameras** — recording status, playback, and changing the recording mode, details of the most recent event, and the last communication with Protect.
- **Doorbells** — last communication with Protect.
- **NVR** — uptime, last communication, SSH status, error code, and metrics for the processor, memory, and storage.

Per-user notification settings are no longer available.

## Setup

1. On the UniFi console, open **Protect → Integrations** or **Settings → Control Plane → Integrations**, depending on the version. Create an API key with access to Protect and copy it.
2. In the plugin settings, enter the console's local IP address or hostname, the HTTPS port (443 by default), and the API key.
3. Save, click **Search for UniFi Protect devices**, then restart the plugin daemon. Any subsequent changes to the address or API key are reflected by the daemon without requiring a restart.
4. If necessary, adjust the **refresh rate** for statuses (3 seconds by default). The event stream is independent of this interval.

## Available Information

- **NVR** — API accessibility and Protect version.
- **Cameras and doorbells** — connection status. The model and MAC address are displayed when provided by the console.
- **Camera Plugin** — if this plugin is installed, cameras are created automatically and JPEG snapshots are accessible from Jeedom.

## Live Events

The daemon receives new events, their dates, the last movement, and the last alarm. During intelligent zone detection, the **Event** command returns the first type detected, for example `person` or `vehicle`. The doorbell command is visible by default on supported doorbell models.

The WebSocket connection is local. After an interruption, the daemon automatically reconnects. Events that occurred during the interruption are not retrieved. A manual refresh updates only the statuses.
