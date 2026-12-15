# Edisio

Plugin that allows you to use the Edisio protocol with Jeedom

# Setup

The edisio plugin allows you to communicate with all devices compatible with the edisio USB module.

## Plugin Configuration

After downloading the plugin, simply activate it and set the port to "auto." Once you save the settings, the daemon should start. The plugin is already configured by default, so you don't need to do anything else. However, you can modify this configuration. Here are the details (some settings may only be visible in expert mode):

![edisio1](../images/edisio1.JPG)

-   **Dependencies**: This section shows you the status of the dependencies. If they are not OK, you can either run them manually or wait 5 minutes; Jeedom will run them automatically.
-   **Daemon**: This section shows you the daemon’s status (both locally and remotely). If it’s not OK, you can either start it manually or wait 5 minutes; Jeedom will start it automatically.
-   **Configuration**: This section allows you to configure the plugin's general settings.
    -   *Block the following IDs*: Allows you to provide Jeedom with a list of Edisio IDs so that it does not create the corresponding devices. The IDs must be separated by spaces. Example: "1356AD87 DB54AF".
-   **Local daemon**: local (or remote, depending on the label) configuration settings for the daemon.
    -   *Edisio port*: the USB port to which your Edisio interface is connected.
        > **Tip**
>
        > If you don't know which USB port is being used, you can simply select "Auto."
    -   *Internal port (dangerous modification; must be the same value on all remote Edisio Jeedom devices)*: allows you to change the daemon's internal port.

> **Important**
>
> Only change this if you know what you're doing.

To start the daemon in debug mode, simply set the plugin's log configuration to "debug," save the settings, and restart the daemon.

> **Important**
>
> In this mode, the daemon logs a lot of information. Once debugging is complete, don't forget to click "Restart" to exit debug mode!!

## Device Setup

You can access the edisio device settings from the plugin menu:

![edisio10](../images/edisio10.JPG)

Here's what the Edisio plugin page looks like (shown here with 4 devices already added):

![edisio2](../images/edisio2.JPG)

> **Tip**
>
> As is the case in many places on Jeedom, moving the mouse all the way to the left brings up a quick-access menu (you can set it to always be visible from your profile)

Here you'll find:

-   a button to manually create a device
-   a button to switch to "in" mode
-   a button to display the plugin's configuration
-   A button that shows you the status of all your Edisio devices
-   Finally, below you'll find a list of your devices

Once you click on one of them, you'll see:

![edisio3](../images/edisio3.JPG)

Here you'll find all the settings for your equipment:

-   Edisio device name: name of your Edisio device
-   ID: Your sensor's ID (do not change unless you know what you're doing)
-   Activate: Turns your device active
-   Visible: Makes it visible on the dashboard
-   Parent object: Specifies the parent object to which the device belongs
-   Category: Equipment categories (it may belong to multiple categories)
-   Do not check the battery: tells Jeedom not to alert you if the device sends a low-battery message (some modules do not handle this information correctly and generate false alerts)
-   Maximum allowed interval between 2 messages (min): The maximum allowed interval between 2 messages before Jeedom declares the device to have "timed out." Note that this setting requires the "Force message repetition every (min)" option to be configured, and it must be greater than that value.
-   Comment: Allows you to add comments about the device (e.g., battery replaced on XX/XX/XXXX)
-   Device: Allows you to specify the model of your device (this field should only be configured when creating a device manually; when creating a device automatically, Jeedom fills in this field on its own)
-   Creation: shows you the creation date of the device
-   Communication: Shows the date of the last communication with the device (may be blank in the case of a power outlet, for example)
-   Battery: device battery level
-   Status: status of the device (e.g., timeout)

Below is a list of commands:

-   the name displayed on the dashboard
-   type and subtype
-   the information key if it’s a piece of information, or the hexadecimal code to be sent if it’s an action. The configurations allow you to fill in these fields automatically (you must create the device, select the configuration, and then save).
-   "Status Return Value" and "Time Before Status Return": These settings allow you to tell Jeedom that, after a change in the information, its value should return to Y, X minutes after the change. Example: In the case of a motion sensor that only transmits when motion is detected, it is useful to set the value to 0 and the duration to 4, so that 4 minutes after motion is detected (and if no new motion has been detected since then), Jeedom resets the value to 0 (no more motion detected).
-   log: allows you to log data
-   Display: Displays the data on the dashboard
-   event: In the case of Edisio, this box must always be checked because you cannot query an Edisio module
-   unit: data unit (may be empty)
-   min/max: data bounds (may be empty)
-   Advanced settings (small cogwheel icons): allows you to view the command’s advanced settings (logging method, widget, etc.)
-   Test: allows you to test the command
-   delete (minus sign): deletes the command

## Maintenance on Edisio equipment

At the top of your device configuration page, there are 3 buttons that let you access certain options:

-   Duplicate: allows you to duplicate the device
-   Configure (small notched wheels): Same principle as for commands; this allows for advanced configuration of the equipment

## Adding an Edisio device

Adding an Edisio device is very simple: just switch to inclusion mode and wait for the device to send a message. When it does, Jeedom will notify you that it has added a new device and will automatically create it.

# List of compatible modules

Here is a list of compatible modules [here](https://doc.jeedom.com/en_US/edisio/equipement.compatible)
