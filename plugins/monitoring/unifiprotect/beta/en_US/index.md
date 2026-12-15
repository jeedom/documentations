# Unifi Protect Plugin

## Description

Plugin for connecting Jeedom to Unifi Protect

>**IMPORTANT**
>
>There is no official API for Unifi Protect, so the plugin may stop working overnight following an Unifi Protect update. Under no circumstances will Jeedom be held liable and/or have any obligation to fix this issue.

## Compatibility

You can find [here](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=unifiprotect) List of modules compatible with the plugin

## Plugin Configuration

After installing the plugin, simply activate it. There are a few settings you'll need to enter in the plugin's configuration:

- **Unifi Protect Controller**: You need to enter the path to your Unifi controller (usually just the IP address)
- **Unifi Protect User**: Enter a local username here (the user can be "Limited Admin" with "View only" permissions on Unifi Protect)
- **Unifi Protect password**: Enter the user's password here
- **Refresh rate**: Frequency of requests for information sent to the controller (the lower the rate, the more resources it will consume; please be careful if you are using UDM-Pro)
- **Do not retrieve events**: Do not retrieve events from the cameras (this uses fewer resources, but you will not receive notifications for motion, person, or vehicle detection, etc.)
- **Search for Unifi Protect devices**: Start synchronization with Unifi Protect

>**IMPORTANT**
>
>If you have the Camera plugin installed, the Unifi Protect plugin will automatically create the cameras in the Camera plugin

## Feedback

### Controller

- Status
- Uptime
- Last seen
- SSH Active (SSH connection to the controller is possible)
- Error code
- CPU Usage
- CPU Temperature (if available)
- Memory usage
- Using tmpfs
- Disk Usage

### Camera

- Connected
- Status
- Last seen
- Recording (Is the camera currently recording?)
- Latest Event
- Latest event date
- Latest event score (if the event is a smart event)
- Recording mode: *Always*, *Never*, *Scheduled*, *Detections*, *Adaptive*, and the option to change the settings.
