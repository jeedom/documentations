# Camera Plugin

# Description

Plugin for creating and managing Wi-Fi cameras (viewing and recording).

# Plugin Configuration

After installing the plugin, simply activate it. There are a few settings you'll need to enter in the plugin's configuration:

-   **Recording Path**: Specifies the path where Jeedom should store the images it captures from your cameras (it is not recommended to change this setting). If your path is not located within the Jeedom installation directory, you will not be able to view the captured images in Jeedom.
-   **Maximum size of the recording folder (MB)**: specifies the maximum allowed size for the folder where recordings are stored (it is not recommended to change this setting). If this limit is reached, Jeedom will delete the oldest recordings.
-   **The camera plugin must respond to interactions**: keywords or phrases to which the plugin will respond via Jeedom interactions.
-   **Panel**: Allows you to display the panel (Home Menu → Camera) and view all of your cameras (see below). Don't forget to enable the panel in the plugin settings so you can access it later.

## Compatibility

You can find [here](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=camera) List of modules compatible with the plugin

# Device Setup

## Equipment

Here is the key information about your camera:

-   **Camera Device Name**: the name of your camera device.
-   **Parent object**: Specifies the parent object to which the device belongs.
-   **Activate**: Turns your device active.
-   **Visible**: Makes it visible on the dashboard.
-   **IP**: The local IP address of your camera.
-   **Port**: The port to which the camera should be connected.
-   **Protocol**: Your camera's communication protocol (http or https).
-   **Username**: username to log in to the camera (if necessary). Please note that the plugin does not support special characters (so you must limit yourself to numbers and lowercase/uppercase letters).
-   **Password**: password to log in to the camera (if necessary). Please note that the plugin uses `url_encode` for the username and password, which is required for some cameras but may cause issues with others. If you encounter a problem, try using a password without special characters (limit yourself to numbers and lowercase/uppercase letters).
-   **Snapshot URL**: The camera's "snapshot" URL. This varies depending on the camera. Be careful not to enter a live stream URL, as this will cause Jeedom to crash. You can add the tags \#username\# and \#password\#, which will be automatically replaced with the username and password when you use this command.
-   **Stream URL**: URL of the video stream from the [camera type] camera ``rtsp://#username#:#password#@#ip#:554/videoMain`` (example for Foscam cameras).
-   **RTSP Stream**: If you are in video stream mode (stream URL entered), you can view the camera as a video stream instead of frame by frame. Please note that this option uses a lot of system resources and causes the first frame to load very slowly.
-   **Convert the RTSP stream to H.264**: If your camera is configured to use the H.265 video codec, it will convert the stream on the fly to H.264. Please note that this option uses a lot of system resources and increases the delay.
-   **Preview**: lets you check whether Jeedom is successfully retrieving the video stream (be sure to save before testing to see if your changes work)
-   **Video stream option**: If you are in video stream mode (stream URL entered), you can pass additional parameters here to ffmpeg and avconv (for experts only)
-   **Model**: Allows you to select the camera model. Note: If you change this, your configuration settings will be overwritten.

ONVIF settings:
-   **ONVIF Port**: the port used for ONVIF
-   **Profile token**: a token used to trigger commands via ONVIF
-   **X, Y, and Z Speeds**: PTZ movement speed (between 0 and 1)
-   **Delay before stop command (in ms)**: delay before issuing a PTZ stop command
    - You must enter the "Stop" command for each PTZ motion command in the field provided for that purpose

> **NOTE**
>
> You can find [here](https://www.ispyconnect.com/cameras) Configuration options for quite a few cameras, so you can integrate your camera into Jeedom yourself if it's not on the list

## Image

This section allows you to configure the image quality. Jeedom reduces the image size or compresses it before sending it to your browser. This improves image fluidity (since the images are smaller). You can also configure the number of frames per second to display in this section. All settings are available for: mobile/desktop and thumbnail/normal.

-   **Refresh rate(s)**: the interval in seconds between the display of two images (you can enter numbers less than 1 here).
-   **Compression (%)**: The lower the percentage, the less the image is compressed; at 100%, there is no compression.
-   **Size (% - 0: automatic)**: The higher the percentage, the closer the image is to its original size. At 100%, the image is not resized.

> **NOTE**
>
> If you set the compression to 0% and the size to 100%, Jeedom will not alter the image in normal mode. This does not apply in thumbnail mode, where the maximum image size is 360px.

## Capture

-   **Maximum recording duration**: the maximum length of recordings.
-   **Always create a video**: Forces Jeedom to always convert recordings into videos before saving them.
-   **Video frames per second**: the number of frames per second in videos.
-   **Delete all camera snapshots**: Deletes all snapshots and recordings from the camera.

## Power Supply

-   **ON Command**: A command that turns on the camera's power supply.
-   **OFF Command**: A command that cuts off power to the camera.

## Commands

-   Command **ID** (use with info-type commands, for example, to send camera movement data to Jeedom via the API; see below)
-   **Name** of the command, with the option to display an icon instead (to remove it, double-click the icon in question)
-   **Type** and subtype of the command
-   **Command** to send to the camera to perform an action (switch to night mode, PTZ, etc.). You can use the tags \#username\# and \#password\#, which will be automatically replaced with the username and password when using this command
-   **Stop command**: For PTZ cameras, there is often a command that stops movement; this is where you need to specify it
-   **Show**: allows you to choose whether or not to display the command on the dashboard
-   **Advanced Settings (small gear icons)**: displays the command's advanced settings (logging method, widget, etc.)
-   Test: allows you to test the command
-   **Delete (minus sign)**: deletes the command

# The widget

This screen displays the camera feed, the controls defined in the settings, the command to take a screenshot, the command to start taking multiple screenshots, and the command to browse through those screenshots.

> **TIP**
>
> On the dashboard and control panel, you can resize the widget to suit your needs.

Click on the image to view it in a new window and in a larger size.

Clicking on the last command to browse the screenshots will display them.

Here you'll find all the screenshots organized by day and then by date. For each one, you can:

-   Click on the image to view a larger version
-   download it
-   delete it

On mobile, the widget works a little differently: if you tap the camera icon, you'll see a larger version of the image along with the available commands.

# Control Panels

The camera plugin also provides a dashboard that lets you view all your cameras at a glance; you can access it via Home → Camera.

> **NOTE**
>
> To enable it, you must activate it on the plugin's configuration page.

It is, of course, also available on mobile via Plugin → Camera.

# Recording and Sending Screenshots

This somewhat specialized command allows you to send a screenshot after it has been taken (compatible with the Slack, email, and transfer plugins).

Setup is fairly simple: you call the screenshot-taking action (called "Recording") within a scenario. You specify the options in the title section.

By default, simply enter the desired number of screenshots in the "number of screenshots or options" field, but you can go further with additional options (see "advanced screenshot options" below for details). In the message section, simply enter the plugin command (currently Slack, email, or transfer) that sends the screenshots. You can enter multiple commands separated by &&.

## Advanced Capture Options

-   ``nbSnap`` : number of captures; if not specified, captures continue until a request to stop recording or stop the camera is received
-   ``delay`` : interval between two captures; if not specified, the interval is 1 second
-   ``wait`` : delay before starting data capture; if not specified, no data is sent
-   ``sendPacket`` : number of captures that trigger the sending of a capture packet; if not specified, captures will only be sent at the end
-   ``movie=1`` : Once recording is complete, the images are converted into a video
-   ``sendFirstSnap=1`` : Sending the first screenshot from the recording

> **Examples**
>
> nbSnap=3 delay=5 ==> sends 3 snapshots taken 5 seconds apart (triggered by the scenario) movie=1 sendFirstSnap=1 records a video until the "Stop Recording" command is issued (to be included in the scenario). The video will be stored on your Jeedom.

# Sending motion detection data to Jeedom

If you have a camera with motion detection and want to send that data to Jeedom, here's the URL to enter on your camera:

``https://#IP_JEEDOM#/core/api/jeeApi.php?apikey=#APIKEY_CAMERA#&plugin=camera&type=event&id=#CMD_ID#&value=#VALUE#``

Of course, before you create a "type" command on your camera, you must

# FAQ

>**Where are the recordings?**
>
>By default, the recordings are located in plugins/camera/data/records/*ID\_CAM*. Please note that this may vary if you have configured Jeedom to save them elsewhere.

>**Are the dependencies failing to install?**
>
>Via SSH or under Administration -> OS/DB -> System, do the following: ``dpkg --configure -a``.

>**What are the requirements for my camera to be Jeedom-compatible (if it's not on the compatibility list)?**
>
> The only requirement is that the camera has a URL that returns an image (yes, an image, not a video stream).
