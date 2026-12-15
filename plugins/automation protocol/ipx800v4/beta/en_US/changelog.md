# IPX 800 v4 Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 20/02/2025

- Fixed an issue with sending the stop command for roller shutters
- Fixed a bug that occurred during IPX backup if the port was not 80

# 26/08/2024

- Support for EnOcean roller shutters
- Option to configure the communication port with the IP address (default 80)
- Support for custom device images (Jeedom 4.5)

# 08/01/2024

- WARNING!!!!!! Change in shutter behavior: direction reversed; the plugin no longer displays the % closed but rather the % open
- Check the IPX response code during a command; if an error occurs, Jeedom will retry the command 150 ms later
- Preparing for Jeedom 4.4

# 07/02/2022

- Update for Jeedom 4.2

# 25/10/2021

- Add a template
- Support for pulseUP and pulseDOWN to control the slats on the BSO blinds

# 06/07/2020

- Fixed a bug related to reading the value from the 0-10V extension

# 09/05/2020

- Added support for the 0-10V extension
- Optimization

# 30/12/2019

- Thermostat bug fix
- Fixing an error in the event URL to be provided to the IPX800

# 18/09/2019

- Optimizations

# 14/08/2019

- Bug fix for templates
- Compatible with PHP 7.3

# 13/06/2019

- Added a system for automatic daily backups of the IPX800V4
- PWM support for single-color only
- Removal of the daemon restart upon every change to devices (you must now manually restart the daemon when you modify a device)

# 24/04/2018

-	Support for THL 9–14 sensors

# 19/03/2018

-   Correcting the numbers for enOcean analog sensors

# 05/03/2018

- 	Add the X-dimmer (don't forget to check the "G" box for X-dimmer requests in the plugin settings)

#  18/02/2018

-	Added an option for requests to the IPX800 (ability to select the request type to reduce the load)

-   Improvements to enOcean support

-   Bug fixes related to retrieving information from
extensions

-   Adding the VR extension

-   Optimizing synchronization with the IPX800

-   Support for THL modules

-   Added a template engine for generating commands
