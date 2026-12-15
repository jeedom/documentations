# Mail Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

- Email Reception (IMAP): A device can monitor an email inbox and trigger scenarios whenever a new email arrives
    - New "Inbox" tab: server, security (SSL/TLS, STARTTLS), monitored folder, marking emails as read
    - Filters by sender and subject
    - New command information: receipt date, sender, sender's name, recipient, text, HTML, attachments, and subject. The "Subject" command is updated last to serve as a trigger, including for two consecutive emails with the same subject
    - Optional storage of attachments, with automatic deletion after a configurable number of days
    - Instant delivery (IMAP IDLE) with automatic reconnection; emails received while Jeedom is down are processed upon restart
    - New reception daemon, launched only if at least one device has reception enabled (no additional dependencies)
- OAuth2 authentication for Google (Gmail, Google Workspace) and Microsoft (Microsoft 365, Outlook.com, Hotmail), for both sending (SMTP) and receiving (IMAP)
    - New "Authentication" field on devices, with servers pre-filled
    - Account login via the device, automatic access renewal
    - OAuth2 application credentials to enter in the plugin configuration
- Added a plugin configuration page and a "Configuration" button to the plugin page
- IMAP passwords and OAuth2 access are encrypted in the database
- Documentation Update
- Support for custom device images (Jeedom 4.5)
- Switch to dependencies mode

# 24/08/2024

- Documentation Update

# 15/01/2024

- Preparing for Jeedom 4.4
- Best PHP 8 support
- Update to the email management library

# 18/03/2022

- Update to the equipment configuration screen layout

# 06/04/2021

- Option to use Jeedom Cloud services to send emails (in beta, limited to 5 emails per day)

# 19/11/2020

- New layout for the list of objects
- Added the "V4 Compatibility" tag
- Plugin icon update

# 02/08/2019

- Support for PHP 7.3

# 30/03/2018

- Fixed the missing icon issue
