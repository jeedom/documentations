# Google Smart Home Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 15/12/2026

- JWT library update (security fix)
- Compatibility with the new Market API for Google Home setup
- Secure authentication with the Jeedom Cloud via the Core session

# 24/08/2026

- Translation Update
- Bug fixes

# 11/06/2025

- Add decoder type
- Added support for different modes on thermostat-type devices
- Bug fix for PHP 8
- Fixes to MFA management

# 06/11/2024

- Bug fix for PHP 8
- Improved mode management

# 24/10/2024

- Fixed a bug related to "mode" devices
- Fix for Thermostat-type devices
- Fixed a bug related to humidity readings

# 11/08/2024

- Toggle support

# 09/05/2024

- Bug fixes

# 29/04/2024

- Bug fix for Jeedom 4.4
- This version is only compatible with Jeedom 4.4 or later

# 03/01/2024

- Preparing for Jeedom 4.4
- Improved lighting support
- Bug fixes
- Show only active devices

# 14/10/2023

- Added the "Soundbar" type
- Fixed a bug with authentication in standalone mode (thanks @bad)
- Improvements to color temperature management (thanks @apern)
- Bug fixes

# 12/09/2022

- Fixed a bug related to sensor feedback (note: there is still no display in Google Home or voice feedback; we have to wait for Google to finish implementing this feature)
- Added Eco mode support for thermostats—thanks, @Corentin3011

# 02/06/2022

- Optimization of the API key rotation process

# 17/05/2022

- Documentation Update

# 12/05/2022

- Improved management of link graphs when a device, command, or scenario is used in Google Smart Home
- Documentation Update

# 27/09/2021

- Option to block all Google requests based on a specific condition
- Option to skip entering a code when requesting to unlock a lock

# 05/04/2021

- Upgrade to Node.js 14

# 02/03/2021

- Adding a new type of device
- Option to enable automatic rotation of the API key
- Bug fixes

# 25/09/2020

- Bug fixes related to the alarm reactivation feedback

# 21/09/2020

- Improved support for thermostats (not provided by the thermostat plugin)
- Improvements to the Google Smart Home device configuration window
- Bug fixes

# 02/08/2020

- Bug fixes

# 07/07/2020

>**IMPORTANT**
>
>You MUST resynchronize the devices and resubmit the configuration to the market from Jeedom for the plugin to work

>**IMPORTANT**
>
>This is a major update and may contain bugs despite extensive testing. We will do everything we can to fix them as quickly as possible.

- Rewrite of the plugin to support more types (note: there may be regressions that were not detected during testing)
- Addition of many types
- Added numerous actions/info

# 25/05/2020

- Fixed an issue with the response if there is a code for the command and it is incorrect
- Added an option to ask Google for confirmation when placing a command.
- Fixed a false error message that appeared during saving

# 15/05/2020

- Default activation of the local home execution environment

# 15/05/2020

- Migration to the new servers (mandatory update required to add or remove new devices)

# 07/05/2020

- Improvements to the installation of outbuildings

# 04/05/2020

- Optimizations

# 30/04/2020

- Fixed a bug related to device synchronization

# 29/04/2020

- Bug fixes

# 28/04/2020

- Bug fixes
- Various optimizations

# 23/01/2020

- Improved thermostat support (ability to select any heating/cooling/off command)
- Color temperature support
- Preparing the cache-free synchronization backend

# 11/12/2019

- Improved fan support (currently on/off only)
- Added support for range hoods
- Documentation Update

# 15/10/2019

- Automatically send the configuration to the market during installation

# 26/08/2019

- Bug fixes

# 23/08/2019

- Documentation Update

# 08/06/2019

- Documentation Update

# 03/06/2019

- Bug fixes
- Documentation Update
- Added information about the status of the voice service subscription

# 31/05/2019

- Documentation Update
- Bug fixes
- Add Type
- Option to view information about the required generic types when clicking on the NOK label
- IMPORTANT: Starting June 1, 2019, voice services will be subject to a fee. You can check your status on your profile page in the Market, under the "My Services" tab.

# 13/05/2019

- Documentation Update

# 09/05/2019

- Reversing the shutter reversal (to align with Google)
- bug fixes
- support for new types of equipment
- various improvements

# 24/04/2019

- Bug fixes

# 08/02/2019

- Support for alarm modes on the Jeedom side (doesn't work on the Google side yet...)
- Added reverse function for shutters and blinds
- Adding TVs (requires Jeedom 3.3.x or later)
- Added volume control and media commands (stop, pause, play, next, previous) for speaker types (requires Jeedom 3.3.x or later)
- Fixed an issue where transmission was not disabled when a device was turned off

# 07/01/2018

- Documentation Update
- Added an option to reverse the opening/closing of the shutters
- Adding options for the thermostat
- Support for report state
- Support for confirmation during an action (note: the validation mode has a bug on Google's end; the code mode works)
- Adding sensors (doesn't work yet; no documentation available from Google)
- Adding blinds
- Adding windows (doesn't work yet; no documentation available from Google)
- Adding ports (doesn't work yet; no documentation available from Google)

# 25/11/2018

- Documentation Update

# 04/10/2018

- Support for shutters (please note: this is unofficial on Google's part)

# 31/07/2018

- Bug fixes

# 17/07/2018

- Documentation Update

# 10/07/2018

- Bug fixes

# 06/07/2018

- Bug fixes
