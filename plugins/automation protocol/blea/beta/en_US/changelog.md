# Bluetooth Advertisement Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 14/12/2026

- New model: Xiaomi LYWSD03MMC with alternative firmware (atc1441 or pvvx) (measurements received via advertising, without a bind key)
- New model: Triones RGB LED strip
- New model: BeeWi BBW200 temperature/humidity sensor (Otio)
- New model: Schneider Wiser Odace roller shutter

# 11/12/2026

- Fixed the **Add Command** button in the Commands tab
- Fixing the battery reading on the Xiaomi LYWSD02

# 23/05/2025

- Fixed the memory leak in Debian 11
- Disabling the daemon's automatic restart at night

# 22/09/2024

- Fixed an issue where the daemon might not always restart correctly when restarting at night

# 02/09/2024

- Added a nightly daemon restart (to minimize memory issues)

# 29/06/2024

- Fixed a bug in the AJAX exception handling function.

# 06/04/2021

- Removal of the bluepy version check

# 20/11/2020

- General optimizations
- New layout for the list of objects
- Added the "V4 Compatibility" tag

# 30/08/2019

- Addition of exception handling

# 22/08/2019

- Adding the Divoom Tivoo
- Minor improvements

# 19/08/2019

- Added a note reminding you to adjust the API level in Jeedom if you're using antennas
- Added support for certain DIVOOM devices (note: this requires a dependency refresh). I’m not adding this to the dependency check because these are just specific dependencies for those devices, so there’s no need to force everyone to refresh their dependencies.
- Adding a battery level indicator to the Cleargrass
- Minor improvements

# 30/07/2019

- Fixed a bug in Dotti related to the transition to Python 3

# 29/07/2019

- Minor fixes
- Separation of unknown devices on the equipment page
- Option to delete all unknown devices with a single click (only those not assigned to an object)
- Fixed a bug with the "Unknown" selective scan
- Overall Improvements

# 20/07/2019

- Change in method for the entire PlayBulb lineup (a single configuration and set of visuals); no longer dependent on different versions (now, upon inclusion, the addresses for the different methods are retrieved)
- Added the V2 scale with weight and impedance (and a whole bunch of calculated measurements). User management for calculations (in the "Advanced Settings" button)
- V1 version update (users will need to be recreated), but we gain some additional information
- For Playbulbs, I recommend re-adding all devices
- Fixed a bug in the network graph in wireless mode
- Fixed a bug related to the regeneration of on-demand commands
- Upon pairing, the transmit and receive antennas are automatically set to the antenna used for pairing.
- Change to the concept of "presence" (no longer requires "repetition," "return state," or "return state time"); now there is one "presence" command per antenna and room, and one "presence" command that depends on the others
- You can now set the scan interval and the number of scans after which a device is marked as absent if it is not visible (improved detection of presence and, especially, absence)
- Ability to update all antennas with a single click
- Ability to restart all antennas with a single click
- When the plugin is updated, the antennas are updated and restarted (this may sometimes fail)
- Switches to passive scanning mode except during the "learn" process (using the Jeedom configuration memory to identify devices)
- Migration to Python 3
- Custom modification by bluepy, with improved error handling (may reduce crashes on ProxMOW and VMware)
- Added a connection timeout within BluePy itself to prevent connection attempts from looping indefinitely
- If the Local daemon is in NOK status, then local presences are set to 0
- If an antenna has not communicated for more than one minute, the presence counts for that antenna are set to 0
- Added the ability to retrieve new configurations without updating the plugin
- Add a passive or active mode for scanning
- Reorganization of the Equipment Page
- Added an option to specify the number of scans to consider as "absent" for a specific device (if defined, this will override the global setting for that device)
- Added the ability to assign all devices to an antenna or a room with a single click
- Option to select exactly which product types to include during a scan (with the option to select all)

# 26/06/2019

- Adding the Xiaomi Cleargrass
- Adding the Xiaomi lywsd02
- Start of dynamic model management
- Beginning of the rewrite of the PlayBulb product line to eliminate differences based on firmware versions
- Bug fix for daemon status in certain cases
- Unlocking the refresh and delay functions: each user can do as they please (but be careful)
- Note: No need to refresh Xiaomi HT and Miflora devices anymore—this saves battery life, improves port, and reduces data usage. I recommend not enabling forced refresh, as it is no longer necessary unless your device appears to be advertising incorrectly.

# 22/05/2019

- Upgrade of the equipment page to V4 compliance.
- Improvements to the Xiaomi hygrothermograph (no longer requires a connection for data) Thanks @kipk
- Miflora improvements (no longer requires a connection for data)

# 09/03/2019

- Added automatic daemon management for the antennas.
- Sub-zero temperature control
- Fix for NUTs refresh (battery info)

# 16/01/2019

- Fixed an issue with the maximum value for a command

# 07/06/2018

- Improvements to the dependencies script.
- Removed the dependency check, which will remain green regardless for now (be sure to run the dependencies during installation)

# 06/04/2018

- Probable fix for a notification refresh bug on Hygrothermograph and Miflora (likely requires restarting dependencies for affected users)

# 28/03/2018

- Add DreamScreen configuration
- Modification of the daemon to specify the logs
- Change to MI_SCALE V1 recognition
- Watchdog bluepy-helper (in testing)

# 10/02/2018

- Fixed a bug in the network graph modal if a device did not have an object

# 01/03/2018

- Added configuration for the Xiaomi thermometer/hygrometer with display
- Added some Awox Mesh configurations
