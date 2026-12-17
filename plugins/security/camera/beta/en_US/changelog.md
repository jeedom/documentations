# Camera Changelog

>**IMPORTANT**
>
>If there is no information about the update, it means that the update only involves documentation, translations, or text.

# 17/12/2026

- Added 37 UniFi Protect camera models (G3 through G6, AI series) along with their images and profiles, and corrected the names of the G3 Dome and G4 Doorbell profiles.

*The following changes apply only to ONVIF types:*

- Fixes and improvements to the ponvif library.
- Improvements to connection management (`getOnvifClient`).
- Save the service URL reported by discovery rather than making an assumption `/onvif/device_service`.

# 12/12/2026

*The following changes apply only to ONVIF types:*

- Fixes and improvements to the ponvif library.
- Adding a button (`Analyse`) that allows you to retrieve the camera's configuration.
- Adding a button (`Importer`) that allows you to retrieve presets and the home position (gotohome), and automatically create the associated commands.

# 03/08/2026

- Minor fixes and improvements
- Minimum required Jeedom core version: 4.4

# 23/07/2026

- Added an option to convert H.265 streams to H.264
- Fixed a bug related to accessing video recordings
- Improved handling of line breaks in the widget
- Adding the Reolink TrackMix camera
- Adding the Ubiquiti G5 Turret Ultra Camera
- Correction to the daily cleanup task *(stopping obsolete HLS streams and rotating the local access key)*
- Minimum required Jeedom core version: 4.3.1

# 24/01/2024

- Widget Improvements

# 17/01/2024

- Bug fix for the widget

# 16/01/2024

- Fixed a bug related to widget size in designs

# 05/01/2024

- Fixed a bug related to camera display on mobile devices

# 03/01/2024

- Preparing for Jeedom 4.4

# 26/09/2023

- Support for ONVIF PTZ commands

# 10/02/2022

- Fixed an issue where the API key was not visible

# 31/01/2022

- API call update

# 11/12/2021

- Support for new cameras
- Added a button to view a camera preview on the configuration page

# 31/08/2021

- Modification to allow retrieval from a function in another plugin (will be used for a future Unifi Protect plugin)
- Adding the Ubiquiti G4 bullet camera (note: you must enable anonymous connections on the camera)

# 04/02/2021

- Fixed an issue where image retrieval would not stop even when no cameras were displayed

# 29/11/2020

- Fixed an issue with image display in designs

# 24/11/2020

- New layout for the list of objects
- Added the "V4 Compatibility" tag

# 30/08/2020

- Adding the Foscam FI9926P camera

# 07/07/2020

- Fixed an issue with the default port for the Foscam camera feed URL. Thanks, @nebz
- Added the Reolink RLC-410-5MP camera—thanks, @Dorsad
- Added RocketCam (Freebox)—thanks @JAG

# 26/06/2020

- Adding a Dahua Camera
- Add a Foscam camera
- Disabling motion detection
- Added Panasonic NP502 toilet—thanks @Flobul
- Added iOS camera—thanks @Flobul

# 16/06/2020

- Fixed an issue with opening the history in feed mode

# 14/06/2020

- Improvements to the video stream file cleanup system (please note that this feature is still in beta; our settings may be a bit too aggressive)
- Fixed a bug related to retrieving motion data from Foscam HD cameras
- Fixed an issue where a non-admin user was unable to view the video stream
- Fixed a display bug in "feed-only" mode designs
- Bug fixes

# 11/0/2020

- Add Configuration
- Ability to view the camera via live video stream (rather than frame by frame) - Beta
- Redesign of the camera pre-configuration system

# 11/05/2020

- ONVIF discovery feature is back (thanks @Aidom)
- Ability to use commands (type script) to control cameras

# 17/10/2019

- Optimization of the cleaning function for camera capture folders

# 10/10/2019

- Bug fix for video recording on Debian 10

# 25/09/2019

- Bug fix for RTSP on Debian 10

# 23/09/2019

- Bug fixes
- Added a field to configure video stream options (RTSP)

# 20/09/2019

- Bug fixes

# 14/09/2019

- Fixed a bug where the camera plugin's cronHourly task was failing to complete
- Fixed a bug with the preview of the capture history

# 28/08/2019

- Improved RTSP support
- Bug fixes

# 06/06/2019

- Fixed an issue where there were "&" characters in the RTSP stream URL
- Improved security for video streams
- Fixed an issue where spaces in the video stream URL caused problems

# 21/01/2019

- Documentation Update
- Bug fix on the dashboard

# 17/01/2019

- Documentation Update
- Fixed an issue with the Wanscam q3(s) configuration

# 15/01/2019

- Adding the Wanscam q3(s) camera
- Automatic mode selection based on the capture URL and video stream (RTSP)
- Bug fixes
- Added replacement of #username# and #password# in commands
- Fixed an issue with dependencies

# 01/06/2018

- Panel redesign: You can now select the number of cameras per line in the plugin settings; their dimensions are calculated automatically.
- Mobile widget improvements
- Support for RTSP/MJPEG video streams... Please note: since conversion is required, this should only be used if you have no other option; snapshots are recommended (faster and place less load on Jeedom).

# 03/04/2018

- Documentation Update

# 10/03/2018

- Documentation Update
- Code optimization

# 05/03/2018

- Bug fixes

# 12/02/2018

- Bug fixes
- Added an option to disable all image compression on the Jeedom side
