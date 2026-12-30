# Philips Hue Changelog

# Philips Hue plugin Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 30/12/2026

- Fixed a PHP 8 error 500 that prevented rooms from updating when a light returned invalid color coordinates

# 11/12/2026

- Fixed a 500 error that occurred when synchronizing a light without a brightness value
- Sensors: Removal of PHP warnings and command updates with an empty value when the bridge does not send the data
- Added image of the TRADFRI Driver 30W

# 22/09/2024

- Fixed a warning that occurred when starting the daemon
- Fixed an issue with Node.js 20
- Warning correction

# 13/08/2024

- Fixed a bug related to detecting the daemon's status
- Improvements to sensor activation/deactivation commands
- Managing modules with multiple instances of the same service (such as modules with dual relay outputs)
- Daemon Optimization

# 28/02/2024

- Improved handling of cases where two scenes have the same name
- Added missing images for the modules

# 10/02/2024

- Bug fixes

# 07/02/2024

- Fixed a bug that changed the configuration of commands for rooms, light groups, and zones during synchronization

# 25/01/2024

- Improving transition management

# 24/01/2024

- Fixed a bug that, in certain cases, could cause events to be duplicated.

# 19/01/2024

- Workaround to fix the brightness bug when enabling Hue's API v2

# 17/01/2024

- Restores the previous brightness level when turned on
- Adding transitions to zones, rooms, and grouped lights
- Complete overhaul of command creation: you no longer need to configure your lamp to have the right commands—everything comes from the bridge
- Add the "alert" command
- IMPORTANT: For those with smart plugs, you may encounter a synchronization error. To resolve this, remove the "status" command from the smart plugs and restart synchronization.

# 16/01/2024

- Added product images for HUE (LTV001, LTA011, LTA009, 5047431P6, 929003479601)

# 15/01/2024

- Improved transition management
- LTC002 (Hue Ambiance Ceiling)

# 10/01/2024

- Support for scenes in zones

# 08/01/2024

- Complete rewrite of the plugin to use the Hue 2.0 API
- Requires resynchronization to work
- ATTENTION: The commands for the sensors have changed completely, so you'll need to review your scenarios.
- IMPORTANT: Certain commands will no longer be available in this new version, including alerts, the rainbow effect, and animations.
- IMPORTANT: Scenes are now of the "other" action type, so there is a "not scene" command
- VERY IMPORTANT: Only the v2 bridge is compatible. If you are using the v1 bridge, do not update under any circumstances, as Philips Hue has not ported the v2 API to the v1 bridge.


# 04/10/2021

- Add a module
- Bug fixes

# 16/06/2021

- Corrected "adaptive_light" to "adaptive_lighting"

# 07/06/2021

- Adding an adaptive_light animation
- Fixed an issue with scene discovery on the second Hue bridge

# 15/03/2021

- Added the Hue White Bulb A67 E27 1600lm
- Optimizations and bug fixes
- Interface Upgrade
- Image optimization
- Adding the new Hue Dimmer Switch
- Added the smart plug (on/off only; no status feedback at this time)

# 11/12/2020

- Fixed a CPU overload issue that occurred when disabling a sensor (you must restart the daemon after the update to apply the fix)

# 25/06/2020

- Support for multiple bridges (2 at this time)

# 11/05/2020

- Added a command to check whether the light bulb is reachable or not

# 02/01/2020

- Added images for generic light bulbs

# 10/10/2019

- Fixed an issue where the lamp's status was reset to 0 when it was turned back on

# 23/09/2019

- Bug fixes
- Optimizations

# 01/08/2019

- Support for the Feller EDIZIOdue colore
- Improvements to synchronization logs

# 24/04/2019

- Add a button to delete a command
- Fixing configurations for IKEA light bulbs (note: you must remove them from Jeedom and resync)

# 20/04/2019

- Support for the SML002
- Support for status feedback from OSRAM SMART outlets (note: requires re-adding the device)

# 17/01/2019

- Adding the LTC016 lamp
- Added a synchronization button to the device management page

# 16/01/2019

- Added configuration for generic colored and non-colored lights
- Support for Niko 4-button switches
- Bug fix

# 15/01/2019

- Documentation Update
- Fixed a bug related to button states when restarting the bridge
- Add Hue Outdoor Light Strip

# 16/10/2018

- Fixed a bug related to presence inversion for the motion sensor (for those already created, you'll need to check the inversion box on the "Presence" command line)

# 12/10/2018

- Fixed a bug related to room status (on/off) when there are no colored lights in the room
- Add RB 145
- Add LPT003

# 09/07/2018

- Adding the Living White Plug

# 27/06/2018

- Bug fixes (thanks @mixman68)

# 31/05/2018

-	LTC001 (Hue Ambiance Ceiling)

# 14/04/2018

- Correcting the time of sensor readings
- FLOALT WS 30x90 Panel
- TRADFRI E14 WS Opal Bulb, 400 lm
-	TRADFRI E27 WS Opal 980 lm
-	TRADFRI E27 Color 600 lm

# 23/02/2018

-	TRADFRI E27 W Opal Bulb, 1000 lm
-	TRADFRI GU10 WS 400 lm Bulb
-	TRADFRI E27 Opal Bulb, 1000 lm

# 21/01/2018

- Transition to the new documentation system
- Added model MWB001
- Added the ltw010 model
- Added the OSRAM model
- Added the TRADFRI GU10 W 400lm bulb model

# 20/11/2017

- Addition of the LCT015 model

# 28/03/2017

- Added sunrise and sunset animations (note: all
(Lamps may not necessarily be compatible.)

# 21/01/2017

- Support for Hue Motion
- Support for Hue Tap
- Editing scenes
- Color Offset Correction
- Adding images of the modules
- Support for more modules
- Added color temperature control
