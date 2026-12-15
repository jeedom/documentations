# RFXcom Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

- Code cleaning

# 21/11/2024

- Fixed a bug that could fill up the logs

# 27/07/2024

- Added compatibility with Debian 12 (Jeedom version 4.4.7 required for Debian 12)
- Fixed the way the daemon is stopped in the event of a configuration or connection issue with rfxcom

# 11/06/2024

- The plugin is less strict regarding the rfxcom firmware (allows outdated firmware)
- Rewrote the daemon to fix a memory leak issue on Debian 11 (thanks @Mips2648)

# 03/01/2024

- Preparing for Jeedom 4.4

# 26/09/2022

- Fixed an issue that occurred if the user had hard-coded protocol activation in the RFXCOM ROM

# 07/02/2022

- Fixed the issue with installing dependencies in Jeedom 4.2

# 03/02/2022

- Fixed the issue with installing dependencies in Jeedom 4.2
- Bug fix for 0x71-type modules (thanks @Doubledom)

# 08/02/2021

- Option to allow only certain types of packets when processing information from a device (rare case)
- Fixed a bug in configuration 0x1A: Somfy RTS Motor, which might not have appeared in certain cases.

# 07/01/2020

- Bug fixes and optimizations (thanks @Doubledom)

# 07/12/2020

- Fixed a bug with Somfy devices (ID set to 8 instead of 6)

# 03/12/2020

- Bug fixes related to the update process
- Wind direction correction (divided by 10 too much)

# 01/12/2020

- Bug fixes

# 29/11/2020

- Bug fixes related to battery status reporting
- Bug fixes for controlling MCZ 2-fan stoves
- Bug fixes

# 26/11/2020

- Complete overhaul of the plugin's daemon
- Migration to Python 3
- Full support for all RFXcom modules

WARNING: This is a major update and requires you to reinstall the dependencies. You may also need to re-register certain sensors.

# 27/05/2019

- Bug fixes

# 02/10/2019

- Improvements to the rfxcom port detection feature

# 16/05/2019

- Interface bug fix

# 03/05/2019

- Removal of the MCZ 3-fan bracket

# 30/04/2019

- Bug fix

# 29/04/2019

- Fixed a bug that occurred when the log level was set to "none"
- MCZ 3-Fan Mount
- Documentation Update

# 08/10/2018

- Fix comparison of "expected" and "wanted" protocols in lowercase

# 08/10/2018

- Review of the daemon startup (by Sarakha)
- Compatible with the latest RFXCOM (by Sarakha)
- Separating socket listening and the RFXCOM key into separate threads (by Sarakha)

# 14/04/2018

- Fixed a bug where the daemon might miss certain messages if they arrived before being sent to Jeedom at the same time with the same packet type

# 17/03/2018

- Documentation Update

# 28/02/2018

- Fixed a bug related to battery replacement

# 01-12-2017

- The action commands for remote-control-type modules are
automatically created
