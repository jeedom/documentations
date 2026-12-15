# RFXcom Plugin

Plugin that allows you to use an RFXcom key with Jeedom. This plugin works both locally and remotely (with the Jeedom Link plugin).

The RFXcom plugin allows you to communicate with all devices compatible with the RFXCOM USB module. These devices include the following brands: Oregon, LaCross, Chacon, X10, DI-O, Blyss, etc.

# Plugin Configuration

After installing the plugin, simply activate it and set the port to "auto." Once you save the settings, the daemon should start. The plugin is already configured by default, so you don't need to do anything else. However, you can modify this configuration. Here are the details of the settings:

-   **Dependencies**: This section shows you the status of the dependencies. If they are not OK, you can either run them manually or wait 5 minutes; Jeedom will run them automatically.
-   **Daemon**: This section shows you the daemon's status. If it's not OK, you can either start it manually or wait 5 minutes; Jeedom will start it automatically.
-   **Configuration**: This section allows you to configure the plugin's general settings.
    -   *Block the following IDs*: Allows you to provide Jeedom with a list of RFXcom IDs so that it does not create the corresponding devices. The IDs must be separated by spaces. Example: "1356AD87 DB54AF".
-   **Daemon**: daemon configuration settings.
    -   *RFXcom port*: the USB port to which your RFXcom interface is connected.
        > **Tip**
>
        > If you don't know which USB port is being used, you can simply select "Auto." But be careful: some modules may conflict with auto-detection (such as Teleinfo types), and automatic selection won't work.

    -   *Communication speed*: communication speed of the
RFXcom port.

        > **Tip**
>
        > Leave this at the default setting unless you are using an older controller model.

    -   \_Internal port (dangerous modification: allows you to change the daemon's internal communication port.)
        > **Important**
>
        > Only change this if you know what you're doing.

-   *Protocols*: Allows you to select the active protocols for the RFXcom interface.

    > **Important**
>
    > Do not activate all of them, as some are incompatible with each other. Here is the compatibility matrix:

To start the daemon in debug mode, simply set the plugin's log configuration to "debug," save the settings, and restart the daemon.

> **Important**
>
> In this mode, the daemon logs a lot of information. Once debugging is complete, don't forget to click "Restart" to exit debug mode!!

# Device Setup

You can access the RFXcom device configuration from the Plugins menu, then select Home Automation Protocol. Here you will find:

-   a button to manually create a device
-   a button to switch to arming mode
-   a button to display the plugin's configuration
-   A button that shows you the status of all your RFXcom devices
-   Finally, below you'll find a list of your devices

When you click on one of your devices, you'll be taken to its configuration page, which includes two tabs: "Device" and "Commands."

-   **Equipment tab**:
-   **RFXcom device name**: the name of your RFXcom device
-   **ID**: Your sensor's ID (do not change unless you know what you're doing)
-   **Activate**: turns your device active
-   **Visible**: Makes it visible on the dashboard
-   **Parent object**: specifies the parent object to which the device belongs
-   **Category**: the device's categories (it may belong to multiple categories)
-   **Do not check the battery**: tells Jeedom not to alert you if the device sends a low-battery message (some modules do not handle this information correctly and generate false alerts)
-   **Maximum allowed interval between 2 messages (min)**: The maximum allowed interval between 2 messages before Jeedom declares the device to have "timed out."
-   **Retrieve ID (battery replacement)**: The RFXcom has the unique feature of changing the sensor’s ID when the battery is replaced. Jeedom provides a wizard to simplify this process. You must:
    -   Replace the battery in your sensor
    -   Wait for the Jeedom to be created, then go to the newly created sensor
    -   Press the "Retrieve ID (battery replacement)" button
    -   In the window, select the old sensor from the drop-down menu,
    -   Confirm
-   **Device**: Allows you to specify the model of your device (only configure this when creating a device manually; when creating a device automatically, Jeedom fills in this field on its own)
-   **Creation**: shows you the date the device was created
-   **Communication**: Shows the date of the last communication with the device (may be blank in the case of a power outlet, for example)
-   **Battery**: device battery level
-   **Status**: status of the device (e.g., timeout)
-   **Controls Tab**:
  -   the name displayed on the dashboard
  -   type and subtype
  -   the information key if it’s a piece of information, or the hexadecimal code to be sent if it’s an action. The configurations allow you to fill in these fields automatically (you must create the device, select the configuration, and then save).
  -   Groups make it easy to manage devices that support the concept of groups. This replaces the \#GROUP\# tag in the hexadecimal string when the command is executed
  -   "Status Return Value" and "Time Before Status Return": These settings allow you to tell Jeedom that, after a change in the information, its value should return to Y X minutes after the change. Example: In the case of a motion sensor that only transmits when motion is detected, it is useful to set the value to 0 and the duration to 4, so that 4 minutes after motion is detected (and if no new motion has been detected since then), Jeedom resets the value to 0 (no more motion detected).
  -   log: allows you to log data
  -   Display: Displays the data on the dashboard
  -   Event: For RFXcom, this box must always be checked because you cannot query an RFXcom module
  -   unit: data unit (may be empty)
  -   min/max: data bounds (may be empty)
  -   Advanced settings (small cogwheel icons): allows you to view the command’s advanced settings (logging method, widget, etc.)
  -   Test: allows you to test the command
  -   delete (minus sign): deletes the command

# Operations on RFXcom equipment

At the top of your device configuration page, there are 3 buttons that let you access certain options:

-   Duplicate: allows you to duplicate the device
-   Advanced Configuration: Same principle as for commands; this allows for advanced configuration of the equipment
-   Delete: Deletes your device
-   Save: Saves your settings and any changes you've made

# Adding RFXcom equipment

Adding an RFXcom device is very simple: just switch to inclusion mode and wait for the device to send a message. When it does, Jeedom will notify you that it has added a new device and will automatically create it.

## Compatibility

You can find [here](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=rfxcom) List of modules compatible with the plugin

# Add a power outlet

This mode applies to outlets, light switches, etc. Go to the "Plugins" menu, then "Home Automation Protocol," and finally "RFXcom."

Click "Add" to add a module, name your module, and click "OK."

Select "Outlet - Default" under "Equipment," then click "Save."

-   Go to the "Commands" tab
-   Put your module/outlet into learning mode. (Click the learning button on your module/outlet. Some outlets do not have a button; simply unplug the outlet, then plug it back in. The outlet will be in learning mode for the first 3 seconds after being plugged in.)
-   Click "Test" for a command.
-   If the connection was successful, you can click "Save"; otherwise, you can repeat this step.

Your module/outlet is now connected to JEEDOM. Be sure to activate it and make it visible so that it appears on the Dashboard.

# Add a Somfy blind

Since the release of the new RFXcom RFXtrx433E module, it is now possible to control Somfy RTS devices (RFY/RFU) from Jeedom. (Jeedom supports this module via the RFXcom plugin.)

To add a new device, go to the Plugins menu &gt; Home Automation Protocol &gt; RFXcom

Click the +Add button and give your device a name. For example: “Sunroom Shutter.”

Go to the newly created Peripheral and, in the Equipment drop-down menu, select “0x1A: Somfy RTS Velux” for a Velux or “0x1A: Somfy RTS Motor” for all other types of RTS actuators. While you’re there, you can assign it a parent object and a category if you wish, then click Save.

The commands needed to control the roller shutter are generated automatically. All you have to do is pair the roller shutter with this Jeedom device. To do this, press the pairing button on the remote control for the roller shutter you want to control for 2 to 3 seconds, until the roller shutter moves slightly back and forth.

Once the shutter has indicated that it is waiting for a command to pair, click the Test button corresponding to the Program command in Jeedom.

To confirm that the new command has been learned, the shutter will then make another brief back-and-forth movement.

To test it right away, you can click the "Test" buttons corresponding to the "Up," "Down," and "Stop" commands. The "My" button corresponds to the "Stop" command.

Check the corresponding boxes to enable and make the device visible so that you can view and use it in the dashboard.

You can now command your Somfy RTS roller shutter with Jeedom.

# FAQ

>**Simulate/recognize a Chinese RFXCOM remote control (undecoded).**
>
>   **Programming Chinese code-based remote controls in Jeedom**
>
>In the RFXCom plugin → RFXCom Protocol Management:
>
>-   Do NOT check "Undecoded"
>-   Check Lightning4
>
>To retrieve the remote control codes: Set the log level to debug mode and restart the daemon. Then, go to Analysis -> Log, then RFXCOM, and retrieve the IDs by pressing the
>Remote control buttons that look like Message: 0913004C410A24015970, Subtype = ARC, Id = 400A24 …​ Example "Messages"
>with a 4-button remote control: 0913006D410A21015E70 0913006E410A22015970 0913006F410A24015970 09130070410A28015970
>
>To simulate pressing the command (transmit), select a device of type "Lightning4 (13) Default." Then, add a command of type Action / Default and enter the value "Message" in the Logical ID field (type 0913006D410A21015E70). Use the Test button to verify that it works properly.
>
>For reception, you must use the command automatically generated by Jeedom (one per button) with the value Id = 400A24 in the ID field in the upper-left corner, while selecting a device type of "Lightning4 (13) Default." This is the “Pulse” signal that is received each time the remote control is pressed, which allows you to trigger events in Jeedom.

>**Chinese AK-RK01-12 relay module controlled via Jeedom**
>
>To control a relay directly from Jeedom: set the jumper to position 1-2 (red LED side with 3 terminals) to enable Latch mode with separate ON and OFF commands. In Jeedom, create an ON command with the value 09130038410B20015C70 (the important part is the middle string: 410B20 for ON and 410B21 for OFF). You can vary the codes using the first four letters (410B), but keep the endings as 20 and 21 for the ON and OFF commands, respectively. You can also set the jumper to positions 2-3 and use only the first command to toggle the ON/OFF state each time the command is sent.

>**I can't see the USB port on the rfxcom**
>
>Make sure you haven't already installed brltty (`sudo apt-get remove brltty` (to delete it)


>**After a few hours or days, I stop receiving updates from my sensors; restarting the daemon fixes the issue**
>
>Check your USB cable (a faulty USB cable often causes this kind of problem; it shouldn't be too long either), and also check your power supply; a USB hub is highly recommended

>**I'm getting a message saying that the port doesn't exist**
>
>Make sure the port is configured correctly and that the configuration is saved (you must save it; otherwise, the change will not take effect).

>**My sensors aren't being detected**
>
>Make sure you’ve checked the box for automatic device creation. Verify that the daemon is running. You can also restart the daemon in debug mode to see if it’s receiving messages from the sensors. Also verify that the correct protocols are enabled (be careful not to enable too many, or it won’t work either).

>**When starting in debug mode, I get the message: "Cannot bind socket address" or "Cannot assign requested address"**
>
>This is likely due to an incorrect IP address configured in the General/Administration/Configuration menu, under "Network Configuration," then "Internal Access," and "URL or IP Address."

>**The daemon refuses to start**
>
>Try starting the daemon in debug mode to see the error.

>**Why is linking a power outlet more complex on Jeedom than on other home automation solutions?**
>
>With other home automation solutions, you often just need to press the buttons on the remote control to operate the outlet it controls. Why isn't this the case with Jeedom?
>
>Jeedom separates the remote control from the outlet; with the previous method, your buttons must control the outlet, and if you break the pairing between the outlet and the remote control, the home automation system can no longer control the outlet.
>
>With Jeedom, it’s different: the setup is more complex, but the remote control no longer needs to have X buttons dedicated solely to commanding the outlet. These buttons can be used to control a group of outlets that combine multiple technologies (such as Z-Wave, Enocean, and RFXcom).

>**My DIO plug won't pair with Jeedom**
>
>This usually happens when the socket's internal memory is full. To clear the memory of DIO/Chacon outlets (they cannot store more than 3 different codes) in Jeedom, you must create a "reset" command with the value 0B110006\#ID\#09030070. At that point, the red LED will flash twice, and the outlet will be ready to pair with Jeedom again.

>**The battery in my sensors isn't charging properly**
>
>Verify that you have a battery command with the logicalId "battery" on your device

>**I'm getting the error [Errno 5] Input/output error**
>
>Unfortunately, this error is hardware-related (a communication issue with the RFXcom). It’s often caused by a power supply or USB cable issue, so you can try replacing the USB cable and/or using a powered USB hub

>**I can't get certain sensors to be recognized even though I've enabled the correct protocol**
>
> Check to make sure the firmware is up to date. If it still doesn't work, try using rfxmng.

>**I'm getting a "Timeout waiting status" error**
>
> This usually happens in two situations:
>- Your RFXCOM module is not up to date; see [here](http://www.rfxcom.com/epages/78165469.sf/nl_NL/?ObjectPath=/Shops/78165469/Categories/Downloads)
>- You selected the RFXCOM plugin even though you have an RFPLAYER, so you need to select the RFPLAYER plugin instead

>**I'm having trouble getting sensor readings, and the only solution is to restart everything**
>
> Using Windows and RFXManager, you must configure RFXCom to enable or disable the various protocols.
