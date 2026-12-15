# Alarm Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 08/12/2025

- Replaced the #trigger# tag with #alarm_trigger# to make it compatible with Jeedom 4.5

>**IMPORTANT**
>
> Please note: You must update your scenarios and the actions in your alarms. This change is due to a conflict between the scenario tags and the alarm tags, which had the same name and therefore overwrote each other.

# 03/01/2024

- Preparing for Jeedom 4.4
- Fixed an issue with the "separate zones" option when switching modes
- Interface Improvements

# 22/01/2020

- Improvements to logs in the event of multiple alarms

# 21/10/2019

- Fixed a bug that occurred when creating a device

# 14/10/2019

- Fixed a bug that occurred when renaming a mode

# 28/04/2019

- Bug fixes

# 23/04/2019

- Bug fixes

# 17/01/2019

- Option to use variables or calculations for Hold (s), Activation, and Deactivation times
- Documentation Update

# 18/07/2018

- Documentation Update
- Bug fix for renaming modes
- If the alarm is already active, arming it will not reactivate it
- Added an option for multi-zone triggering (if another zone goes into alarm mode, the alarm is triggered)
- Add an action when resuming monitoring of a sensor
- Add the #zone# tag
- Add a button to duplicate an alarm

# 06/03/2018

- Added support for orphaned commands
- If sensors are disabled, then the "OK" activation actions are no longer triggered
- Bug fixes
- Detectors with activation delays that remain active after that delay no longer trigger the alarm, but instead trigger a "KO" activation, with monitoring of that detector suspended until normal conditions are restored

# 12/02/2018

- Fixed a bug related to moving actions in triggers

- Option to add a delay before an alarm is triggered

# 01/12/2017

-   Fixed a bug related to disabling sensors

-   Management of Seconds in the Activation Delay (JEED-63)

-   A look back at why immediate actions are not triggered if
The activation delay is empty or zero

-   If, upon activation, a sensor is in the alert state and has no delay
activation, so the alarm arms anyway, ignoring that sensor
(unless it returns to standby mode)

-   Add a global trigger action (no longer filtered by zone, it
It is recommended to use this rather than the actions from
(zone-based triggering)

-   Code optimization

-   WARNING: The alarm will no longer perform immediate actions if there is no
No trigger delay!!!!!! ⇒ Canceled

-   Ability to filter the execution of actions based on the
alarm mode

-   Add Pause/Resume Command

-   Improvements to the configuration interface
