# JeeZigbee Changelog

>**IMPORTANT**
>
>If there is no information about the update, it means that the update only involves documentation, translations, or text.

- Configuration: The **Ember** type is now specified for any controller running EmberZNet firmware version 7.4 or higher, and a message explains when to use Ember instead of the EZSP driver (which has been deprecated by Zigbee2MQTT). EZSP remains the default type for boxes ([#84](https://github.com/jeedom/plugin-z2m/issues/84))
- Documentation: Add an “EZSP or Ember” section with instructions for switching to Ember
- The **Refresh** command no longer requests values from Zigbee2MQTT that cannot be read on demand (prevents "No converter available" errors)
- Fixed **Stop Inclusion**, which would reopen the Zigbee network for 180 seconds instead of closing it (Zigbee2MQTT 2.x)
- Fixed an issue with the firmware update button, which was not visible in Ember mode
- Added an option to fix the bootloader if the firmware update on Luna failed

# 11/04/2026

- No changes to the plugin; this update is solely for testing a new translation and documentation management system.
- Bug fixes

# 09/04/2026

- Modification to the daemon status check to prevent false positives

# 17/03/2026

- Bug fix on Luna; the plugin forced a rollback to version 1.42.0 of zigbee2mqtt

# 16/03/2026

- Automatic plugin configuration on official boxes *(Jeedom 4.5.3 mini)*

# 11/03/2026

- Fixed a bug where receiving an empty action_code would prevent the command from being updated

# 29/12/2025

- Typo
- Added the option NODE_OPTIONS=--max_old_space_size=1536 for starting zigbee2mqtt
- Improvements to the installation process

# 25/11/2025

- Improvements to firmware updates
- Correction of a translation issue

# 18/11/2025

- Feedback on the Zigbee firmware update for the Luna

>**IMPORTANT**
>
>It is now possible to install Zigbee2MQTT 2.X (currently 2.6.0) on a Luna, but you must first update the firmware (via the plugin settings, then the firmware update button) and then switch from EZSP to Ember (also via the iZigbee plugin settings). If you encounter any issues, please don’t hesitate to contact support.

# 22/10/2025

- Fixed a firmware update issue for certain Luna devices

# 17/09/2025

- Fixed an issue that occurred when updating the Luna's firmware

# 16/09/2025

- Improved rights management when launching the daemon
- New firmware (8.0.3.0) released for the Luna

>**IMPORTANT**
>
>It is now possible to install Zigbee2MQTT 2.X (currently 2.6.0) on a Luna, but you must first update the firmware (via the plugin settings, then the firmware update button) and then switch from ezsp to ember (also via the jeezigbee plugin settings).

# 24/06/2025

- Default version of zigbee2mqtt is 2.4 (except for Luna devices)
- Fixed a visual issue with the inclusion in z2m 2.3 or later

# 14/01/2025

- Documentation Update

# 07/01/2025

- The default version of zigbee2mqtt is now 1.42.0
- Support for installing version 2.0.X of zigbee2mqtt (please note that while installation is currently possible, we cannot guarantee that everything will work, even though initial tests are encouraging)
- Bug fix

# 16/12/2024

- Documentation Update
- The firmware update button is hidden if you are in remote mode
- Improvements to the daemon startup
- By default, the plugin is in local mode (instead of waiting for configuration)
- The default version of zigbee2mqtt is 1.41 (temporarily, until version 2.0 is released)
- Removal of the firmware update button on Luna devices (temporary)

# 27/09/2024

- Minimum version requirements have changed: Core 4.4 and Debian 11 OS required

# 24/09/2024

- Added a link on the device page that redirects to the device's zigbee2mqtt page for more information

# 10/09/2024

- On routers equipped with Elelabs dongles, it is possible to flash the Ember firmware (this is experimental; it may completely brick your dongle and will not be covered by the warranty or support).
- Fixed a bug that occurred if the root topic was not "zigbee2mqtt"

# 05/08/2024

- Improved image management
- Baud rate correction on Deconz
- Fixed a bug that caused the node configuration window to display incorrectly if a device was deleted while it was being used in a binding with another device

# 16/07/2024

- Fixed an error indicating a zigbee2mqtt update when the version is already up to date
- Added the Ember key type
- Fixed an issue with the daemon's first startup related to permissions on the log file
- Fixed an issue with some images

# 22/04/2024

- Fixed a bug related to command duplication (in scenes)
- Fixed a bug with sliders that had negative values

# 03/04/2024

- Fixed a bug in the image for the latest version of zigbee2mqtt

# 20/03/2024

- Fixed a bug with the refresh command

# 13/03/2024

- Limiting the Zigbee firmware update to Luna on Luna boxes (prevents the Zigbee chip from being damaged if the wrong option is selected)

# 26/02/2024

- Fixed an issue with the MQTT installation
- Change to the subtopic (it is now a configuration field specific to the command); be sure to update your commands if you have used it.
- The syntax of the `logicalId` field for actions has been updated (now uses JSON mode). For details on the new syntax, please refer to the plugin documentation.
- Adding the /dev/ttyAMA0 port for raspbee2 on RPi
- Bug fix
- Add a button to disable inclusion mode
- Improvements to inclusion mode detection
- Bug fix (the plugin now ignores empty values for commands)

# 19/02/2024

- Fixed an issue with the MQTT installation


# 17/01/2024

- Improvements to the firmware update process on Luna
- Improved port management on Luna
- Simplifying the port list
- Option to send a message to a subtopic of the "set" command: arm_mode/mode::arming_stay
- Bug fixes
- Status Feedback Management for Groups

# 26/12/2023

- Improvements to the Zigbee2MQTT daemon shutdown
- Bug fixes

# 21/12/2023

- Removal of the concept of an instance
- Ability to initiate an inclusion directly on a router module
- Added support for the Conbee 3
- Added support for the Raspberry Pi 2

# 08/12/2023

- Added an option: "Do not allow messages if the device has not been detected for more than (s)" (For advanced users only)

# 05/12/2023

- Support for the Zigbee firmware update on Luna (beta)
- Support for long logicalIDs in commands
- You can create a "refresh" command (add a command, select "Action/Default" as the type, and enter "refresh" in the "Logical ID" field)
- Option to add a cron job that requests an update of the values (note: there is no guarantee that the module will actually update them; it must support this feature)
- Bug fix in the latest version of Zigbee2MQTT


# 06/11/2023

- Fixed a bug related to group management
- Code optimization
- Fixed bugs during plugin installation (Error 500)

# 22/09/2023

- Option to choose the version of Zigbee2MQTT

>**IMPORTANT**
>
>For those experiencing issues with modules becoming unreachable following the previous updates, you’ll need to perform the Restoration of a Jeedom backup from before the update and then run the update again. I sincerely apologize for this bug, which is affecting some of you; it stems from an unexpected behavior in Zigbee2MQTT that I haven’t encountered in my various test environments.

# 20/09/2023

- Bug fix for the Zigbee2MQTT version

# 19/09/2023

- Fixed a bug related to updating dependencies (Zigbee2MQTT) if you have performed a Restoration of Jeedom

# 08/09/2023

- Fixed a bug that prevented commands from being created correctly

# 04/09/2023

- Option to configure the Zigbee2MQTT listening port
- Fixed an issue with color-type commands
- Fixed an issue with command generation that might not have worked in certain cases
- Improved command naming
- Atlas boxes with Elelabs-type controllers can update their firmware via Jeedom

# 03/07/2023

- Fixed an issue when sending a positioning command (type: shutter)

# 27/06/2023

- Fixed an issue with detecting certain modules (including Profalux)

# 30/05/2023

- Initial version
