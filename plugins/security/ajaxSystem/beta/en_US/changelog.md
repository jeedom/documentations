# Ajax Systems Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 16/12/2026

- Removal of the "Night Mode" command from groups: Ajax does not support night mode on a per-group basis (it applies to the entire control panel), so this command would consistently fail. Use the "Night Mode" command on the hub instead. Be sure to update any scenarios that used it ([#58](https://github.com/jeedom/plugin-ajaxSystem/issues/58))

# 10/12/2026

- Support for two-factor authentication (2FA) for Ajax accounts during login
- The Ajax password is no longer transmitted in plain text (SHA-256 hash, as required by the Ajax API)
- Message in the message center when the Ajax session expires (7 days without two-factor authentication, 1 year with it)
- Fixed an issue where the hub's battery level was displayed as 1% after a refresh
- Improved group management in multi-hub systems
- Fixes for real-time updates to groups and their migration on multi-hub installations
- Synchronization continues even if a device or hub is unreadable, and the invalid response is logged
- Synchronization runs in the background and waits 60 seconds when the Jeedom cloud limits the number of requests, instead of failing
- Fixed Ajax session refresh during concurrent requests and after a session token rejection
- Improved diagnosis of connection errors, without displaying tokens in the logs

# 15/04/2026

- Dual-device control (type of double switch)

# 12/01/2026

- Bug fix
- Improved synchronization of devices

# 25/11/2025

- Adding the Fire Protect 2
- Addition of the Fire Protect 2 Plus

# 02/07/2025

- Add the Superior Hub Hybrid (4G)

# 17/06/2025

- Adding the Waterstop
- Improved management of cloud requests
- Adding event codes to the remote control (Space Control)
- Adding FireProtect2PlusSb
- Adding KeypadTouchscreen

# 07/09/2024

- Minimal version of Core 4.4
- Bug fix for certain device configurations

# 01/09/2024

- Improved cleaning of SIA commands
- Improved event management (alarm-type events are now reported to the hub)

# 10/08/2024

- Fixed an issue with the Ajax login window, which sometimes appeared below the plugin's configuration window

# 07/08/2024

- Improved event handling (if the source is the user and not the hub)
- Removal of the SIA component (too complicated to maintain and works too rarely)
- Added support for the MotionCamPhod module

# 06/01/2024

- Fixed an issue with installing dependencies

# 03/01/2024

- Preparing for Jeedom 4.4
- Improvements to SIA Management
- Bug fix

# 06/06/2023

- Add Fibra hub

# 23/08/2022

- Added group management
- Improved support for multi-transmitter systems

# 09/06/2022

- Disable the automatic hourly refresh of information to limit the number of Ajax requests and prevent exceeding the quota

# 21/02/2021

- Fixed a bug with the SIA protocol

# 05/01/2021

- Fixed an issue with Socket

# 04/01/2022

- Optimizing the Installation of Outbuildings
- Fixed color management for devices
- Addition of the Dual Curtain Outdoor
- Add Wall Switch

# 11/12/2021

- Color management for modules to display the correct image (requires resynchronization)
- Fixed an issue with the DoorProtect external inputs (requires deleting the devices and resynchronizing)
- Fixed an issue with the SIA daemon
- Documentation Update

# 02/12/2021

- Add on/off commands for relays
- Add a SIA daemon for local retrieval of certain information (be sure to read the documentation carefully for configuration)
- Adding compatible devices

# 19/08/2021

- Randomly offset the refresh cron job to try to fix the "You have exceeded the limit of 100 requests per minute" issue

