# MQTT Manager Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves changes to the documentation, translations, or text.

- Add configuration for Shelly 1PM Gen4
- Best practices for managing MQTT authentication during backup #55
- Fixed an issue where messages were lost when multiple payloads arrived in rapid succession on the same topic during a cycle (the pending batch is now sent before being overwritten). This notably fixes zwavejs-ui sensors of the Shelly Wave Door/Window type (Door state / Door state (simple)).
- Fixed a bug related to password initialization that required refreshing the page during the first installation
- Bug fixes
- Code and Performance Optimization

# 01/12/2025

- Fix for battery status reporting in MQTT Link mode

# 16/05/2025

- Added the She template - MIO MQTT board

# 25/11/2024

- Plugin compatible with Debian 11 and later

# 07/10/2024

- Fixed an issue where some messages could be processed twice

# 01/10/2024

- Fixed a bug that occurred when applying certain templates

# 22/09/2024

- Fixed a warning that occurred when starting the daemon
- Bug fix for Node.js 20
- If a command is of binary or numeric type and Jeedom receives an array or object, the value is ignored (fixes an issue with Shelly 2.5)
- Fixed a bug related to battery management for devices linked to Jeedom

# 09/09/2024

- Implementation of optimization measures for managing devices via Jeedom 4.5
- Added a safeguard to prevent a thread used by a plugin from being placed in the root thread
- Added a wizard to easily link two Mosquitto devices to Jeedom
- Added the ability to send information to the Jeedom cloud to enable two Jeedom systems to communicate over the internet (not available to users at this time)
- Auto-discovery is enabled by default (can be disabled under Plugin -> Programming -> MQTT Manager)
- Fixed a bug related to creating a command that indicates the status of a remote Jeedom (via the Jeedom monitor device in the virtual plugin)
- Added the SYS topic (to retrieve internal MQTT information)
- Added a mosquitto.sys template to retrieve information about the broker (total messages received/sent, messages received/sent in 1 min, 5 min, and 15 min, memory usage, etc.)
- Check the listener every time the daemon starts

# 20/08/2024

- Add an online and offline message when the daemon starts or stops (whether intentionally or not) in topic_racine/state
- If you have a jeedom::monitor device from the virtual plugin, the plugin will automatically add the state command (online or offline); if you already have this device, you'll need to restart the discovery process
- Fixed a bug related to transmitting the actual equipment type (when transferring equipment between Jeedom instances)
- Fixed a bug related to the duplication of the event listening task
- For exported devices, if the source plugin exists on the target Jeedom, Jeedom will display the plugin's icon
- No errors in the logs when sending commands (prevents Jeedom from crashing if the daemon is stopped)
- Improved handling of orphaned commands
- Fixed a bug related to the execution of message-type commands

# 12/08/2024

- Fixed a bug related to sending devices from the configuration window
- Add a button to view Mosquitto logs (if it is in local broker mode)
- Documentation update to better explain how to synchronize topics between two Mosquitto instances

# 10/08/2024

- Fixed a bug related to sending batteries (non-static call method)

# 09/08/2024

- Improvements to the configuration window display for transmitted devices
- Fixed a bug related to orphaned commands during transmission via MQTT

# 08/08/2024

- For devices that transmit data via MQTT, the plugin now sends the battery level every night
- The plugin for managing the battery level transmitted between Jeedom devices
- Proper handling of refresh commands on widgets for devices communicated between Jeedom
- When sending the discovery request between Jeedom devices, the command values are also transmitted (no need to wait for a value update to receive it on the target device). Requires resending the discovery request
- When transferring devices between Jeedom, the plugin now handles the actual device type to ensure compatibility with mobile apps. Requires resending the discovery request
- Add a global configuration window for device transmission between Jeedom devices

# 05/08/2024

- With Jeedom 4.4.8 or later, you can choose to send only certain devices to the MQTT broker instead of all of them (to be configured in the advanced settings of the device to be transmitted)
- Bug fixes (including PHP 8 compatibility)
- Discovery between Jeedom devices (to enable two Jeedom devices to communicate with each other via MQTT)
- Option to cancel a plugin subscription from the plugin's configuration page

# 22/03/2024

- Fixed an issue in PHP 8
- Bug fix for Debian 12

# 23/02/2024

- Removing a check for a launchable daemon (this is done when the daemon starts in any case)

# 15/01/2024

- Preparing for Jeedom 4.4
- Improvements to Mosquitto management in Docker

# 27/10/2023

- Fixed a bug related to the daemon's status (showing as running when it wasn't)

# 05/10/2023

- Fixed a bug related to the broker's status

# 02/10/2023

- Option to adjust the default QoS
- Bug fixes
- Start of auto-discovery system implementation
- Improvements to Mosquitto management in local mode

# 22/03/2023

- Bug fixes

# 07/03/2023

- Added an auto-discovery system for certain modules in beta (esphome, tasmota, and shelly)
- Adding images of the modules
- Fixed a bug related to the client ID (if there are multiple Jeedom instances on the same broker)
- Support for a sub-level in equipment topics
- Bug fix

# 23/12/2022

- Fixed a bug related to the maximum allowed time for installing dependencies
- Addition of a device template system (beta)

# 18/11/2022

- Added a message prompting users to restore folder permissions before installing Mosquitto if the error **No SSL folder found** occurs

# 13/11/2022

- Added a button to uninstall a local Mosquitto broker on the plugin's general configuration page
