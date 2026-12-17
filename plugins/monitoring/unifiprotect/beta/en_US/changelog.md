# Ubiquiti Unifi Protect Changelog

# Camera Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 17/12/2026

- The connection to UniFi Protect now uses an API key. Enter it before restarting the device search.
- Motion, doorbells, and sensor alerts are received in real time. After an outage, the connection resumes automatically without any delay.
- The “Disable Live Events” option has been removed: events are now routed through the official Protect subscription and remain active.
- Smart zone detection indicates the type detected (`person`, `vehicle`…) even when Protect does not transmit it until after the event has begun.
- The models, available illustrations, and part numbers for compatible commands are retained.
- Existing devices are migrated only when you manually initiate a device scan; they are never migrated via the daily automatic synchronization. Check your scenarios before initiating the scan. Commands for recording mode and status, score, last communication, and NVR telemetry are no longer available.

# 16/12/2026

- Fixed the issue where the connection to Unifi Protect would drop every ~4 hours: the session is now renewed every time it expires, not just the first time ([#16](https://github.com/jeedom/plugin-unifiprotect/issues/16))
- If an error occurs while retrieving information, the HTTP code is displayed in the log, and a new session is opened the next time the page is refreshed

# 24/08/2026

- Adding new cameras

# 29/07/2026

- Added the ability to change the **recording mode** on G4 & G5 cameras. The following settings are available if supported by your system: *Always*, *Never*, *Scheduled*, *Detections*, *Adaptive*; see the Ubiquiti documentation for details. If you have other compatible camera models, please let us know.
- Fixed a bug that occurred when saving a device
- Overview of the plugin's configuration page

# 29/06/2026

- Added support for UCG Max
- Added support for the G5 Turret Ultra
- Correction: The configuration displayed the default port “443,” but actually used port “8443.” With Protect 7.1, port “443” must be used. Therefore, check the plugin’s configuration and force port “8443” if your installation requires it.
- Minor fixes and optimizations
- Reviews of machine translations

# 28/09/2024

- Support for Unifi Protect 4.1 and 5.0

# 05/08/2024

- Added support for the UVC G4 Doorbell Pro PoE and UP Chime PoE

# 15/01/2024

- Preparing for Jeedom 4.4

# 05/06/2023

- Add UDM PRO SE
- Add UVC G5 Pro

# 26/04/2023

- Unifios 2.3.10 Support
- Add a site (for UDM PRO SE)

# 11/12/2021

- Support for new cameras
