# Edisio Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 14/12/2026

- Daemon startup: short pause (50 ms) between sending module identifiers

# 11/12/2026

- Devices are no longer backed up every night if their battery type has not changed
- Plugin update: devices without a known model are ignored (no more PHP warnings)
- Displaying a device: only the folder for its model is searched to list the images
- Sending to the daemon: errors (daemon stopped) are now logged in the plugin's logs
- Demon: Code cleanup (without changing functionality)
- A rejected module (banned or incomplete) no longer interrupts the processing of other modules received at the same time
- Fixed the display of devices without a selected image and images in the Health window

# 21/03/2025

- Fixed a bug in the daemon (`AttributeError: 'dict' object has no attribute 'has_key'`)

# 02/02/2025

- Fixed a memory leak in Debian 11
- Debian 12 Compatibility
- Minor bug fixes
- Minimum Jeedom version 4.4
- Minimum Debian version: 11

# 06/08/2020

- Bug fixes

# 10/01/2020

- Fixed an issue with the display of images and models

# 11/09/2019

- Adaptation for Jeedom v4

# 13/08/2019

- PHP 7.3 Support

# 15/01/2018

- Fixed a 500 error when reporting battery levels

# 18/10/2018

- Fixed a bug that occurred when the log level was set to "none"
- Removal of duplicate "Delete" and "Save" buttons
