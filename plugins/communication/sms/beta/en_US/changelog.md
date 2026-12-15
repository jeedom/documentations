# SMS Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

## 11/12/2026

- The PIN and API key no longer appear in the logs when the daemon starts
- Fixed the splitting of text messages containing accented characters (UTF-8)
- Support for emojis and special characters in outgoing text messages
- Acknowledgments are no longer required (fixes an error on certain modems, e.g., SIM7600)
- An invalid value in **Maximum number of characters per SMS** no longer prevents the message from being sent (140 is used)
- The daemon now reads the modem's signal strength only once per cycle
- Modems without internal memory (`ME`): the error `CMS 321` at startup is no longer displayed as an error
- **Security**: Authorized numbers are now checked for exact matches (previously, a number that contained part of an authorized number could trigger interactions). Numbers in international format (`+33…`), with `00`, with spaces, or in the national format (`06…`, `0470…`) remain recognized
- SMS messages from non-numeric senders (carriers, services) can never trigger an interaction; if **Allow messages from unknown numbers** is enabled, they are now passed to the **Message** and **Sender** commands
- **Security**: The daemon's startup parameters are verified and escaped; the modem port is no longer open to all users (`chmod 777`)
- Spaces and delimiters entered in the PIN code and the SMS gateway (SMSC) are ignored

## 08/09/2024

- Fix for SMS reception

## 31/08/2024

- Debian 12 Compatibility
- Minimum required Jeedom version: 4.4.8

# 10/01/2024

- A new command, **Send Message To**, has been added, allowing you to send a text message to a custom number without having to create a contact command. This allows you to send a text message to a number obtained via an info command from another device on Jeedom, for example. Please note that the number is not verified; you must provide numbers in international format.
- Disable flow control when connecting to the modem to avoid issues with certain modems (e.g., Lixee modems)
- Two new options have been added: **Allow messages from unknown numbers** & **Automatically add unknown numbers**; see documentation.
- Fixes an issue where certain GSM keys return incorrect characters when the daemon starts.

# 18/10/2022

- Updated list of commands for Jeedom v4.3

# 20/07/2022

- Migrating a daemon to Python 3

# 17/11/2020

- General optimizations
- New layout for the list of objects
- Added the "V4 Compatibility" tag

# 25/09/2019

- Upgrade to the Jeedom v4 interface

# 11/08/2019

- Support for PHP 7.3

# 18/10/2018

- Improvements to the sender number verification process
- Fixed a bug that occurred when the log level was set to "none"

# 26/04/2018

- Documentation Update

# 25/04/2018

- Correction to the documentation link
