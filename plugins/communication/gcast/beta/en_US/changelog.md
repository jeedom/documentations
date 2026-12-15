# Gcast Changelog

>**IMPORTANT**
>
>As a reminder, if there is no information about the update, it means that the update only involves documentation, translations, or text changes.

# 15/01/2024

- Preparing for Jeedom 4.4
- Adding a stop command

# 06/06/2023

- Major plugin overhaul
- Switching from Python to PHP (faster)

>**IMPORTANT**
>
>Please note: Some commands have been removed and others have been added. Following the update, you MUST check your scenarios and other settings that use commands from the plugin.

# 01/02/2022

- Fixed a bug in the TTS

# 30/01/2022

- Support 4.2

# 09/06/2021

- Fixed an issue with command repetition

# 18/10/2020

- Fixed a bug related to dependencies

Thank you, @Caelion, for all of the following improvements:

- Creating a "status" function: one that indicates whether communication with Jeedom (TTS) is in progress
- Adding a "refresh" command
- Adding a mute command
- Creating an app function: one that provides details when an app casts to the device (Name + Details)
- Creating a volume function: for the current volume

# 31/03/2020

- Cleaning and Optimization
- Removal of motor selection
- Compatibility with the sound plugin

>**IMPORTANT**
>
>This update no longer allows you to choose the TTS engine


# 23/04/2019

- Removal of the Google voice engine

# 18/03/2019

- Added a system that automatically terminates plugin processes that have been running for more than 10 minutes
