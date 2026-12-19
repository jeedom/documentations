# Changelog Script

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 19/12/2026

- Error correction `content-hash` when reinstalling Script dependencies. If your HTML commands no longer work, re-run the plugin's dependencies after the update, even if their status is OK.

# 11/12/2026

- Using `python3` for Python scripts without a shebang (corrected) `python: not found` on Debian 13)

# 28/05/2026

- Corrections to the JSON command conditions

# 15/04/2026

- Fixed an issue where options for the "HTTP" type were displayed when creating a command while the "script" type was selected at that time.
- Support for the shebang directive in script commands
- Documentation Update

# 26/11/2025

- Support for custom device images (Jeedom 4.5)

# 01/07/2024

- Bug fix
- Isolating the cron-based equipment update system to improve its reliability

# 06/05/2024

- Internal change to avoid unintended side effects. The "refresh" method in the *script* class has been renamed "refreshAllInfo," and the "refresh" method in the *scriptCmd* class has been renamed "refreshInfo." If you were using these methods in your code block scenarios, you will need to update them.

# 11/01/2024

- Fixed a bug related to updating info commands during an action

# 10/01/2024

- Fixed a bug related to GET requests of type HTTP

# 08/01/2024

- Preparing for Jeedom 4.4
- Removal of the built-in script editor to switch to the one in the core
- Support for tags in the URLs of commands of types XML, JSON, and HTML, as was already the case with HTTP commands
- Improved JSON support for HTTP, JSON, and XML actions (be sure to read the documentation to learn how to use them)

# 17/10/2022

- Updated list of commands for Jeedom v4.3

# 24/06/2020

- Interface fixes

# 14/05/2020

- Fixed a bug related to updating info commands following an action
- Moving scripts from core/resources to data (this is an important update that must be performed; failure to do so may result in the loss of all scripts during future core updates)

# 12/05/2020

- Option to add a delay to the refresh of information commands following an action

# 31/03/2020

- Bug fixes

# 01/08/2019

- PHP 7.3 Support

# 05/06/2018

- Improved security for the resource directory

# 25/05/2018

- Interface Improvements
- Add a message if the JSON is invalid or cannot be parsed
- Add a field to configure select-type commands

# 25/04/2018

- Documentation Update
- Saving the script no longer closes the script editor window

# 30/03/2018

- Fixed the missing icon issue

# 13/03/2018

- Bug fixes related to the automatic refresh of commands
