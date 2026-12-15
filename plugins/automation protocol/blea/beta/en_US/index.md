
# BLEA (Bluetooth advertisement) plugin

This plugin allows you to receive events from certain Bluetooth devices (such as NIU devices from Nodon and others).

# Plugin Configuration

> **Tip**
>
> To use the plugin, you must download, install, and activate it just like any other Jeedom plugin.

After that, you'll be taken to this page:

![management](../images/gestion.jpg)

There isn't much to do on this page. We strongly recommend that you run the dependency installation (even if they appear to be OK). Then, when you're done, refresh the page.

> **Important**
>
> The most important thing here is to select your Bluetooth controller

The other option available on this page is: **Automatically remove excluded devices**. This option allows you to remove devices from Jeedom when they are excluded.

You can also check the status of dependencies and re-run them. If you encounter any issues with the plugin, always re-run the dependencies—even if they show as OK—just to be safe.

# The plugin

Go to the Plugins &gt; Home Automation Protocol menu to find the plugin.

![blea screenshot1](../images/blea_screenshot1.jpg)

On this page, you can see the modules that are already included.

At the top of this page, you'll find several buttons.

- Inclusion Button: This button puts Jeedom into Inclusion mode.
- Exclusion Button: This button allows you to put Jeedom into Exclusion mode.
- Configuration Button: This button opens the plugin's configuration window.
- Health Button: This button provides a Health overview of all your modules.

![BLEA screenshot2](../images/blea_screenshot2.jpg)

# Equipment

When you click on one of your modules, you’ll be taken to its configuration page. As is the case throughout Jeedom, on the left-hand side you’ll find:

- Give the module a name.
- Enable it/make it visible or not.
- Select the parent object.
- Assign it a category.
- Set a communication monitoring timeout for certain modules.
- Post a comment.

On the right-hand side, you'll find:

- The device profile (usually detected automatically if the module supports it).
- Select a model if multiple models are available for this profile.
- See the image.

# Which modules

At this time, only certain specific modules are supported.

## The Case of NIU

NIU devices are very easy to add—just set Jeedom to “Add” mode and press the button (it’s that simple).

Once the NIU has been created, you will see the following:

![BLEA screenshot3](../images/blea_screenshot3.jpg)

This will give you 4 commands:

![BLEA commands NIU](../images/blea_commands_niu.jpg)

- ButtonId: Provides a numerical representation of the button press type (ideal for scenarios)
  - 01: single press
  - 02: double-tap
  - 03: long press
  - 04: Relaxation
- Buttons: Provides a textual description of the type of press
- Rssi: returns the signal strength value
- Battery: returns the battery value

## Examples of Other Modules

Other modules of the type NUT beacons, Fitbit wristbands, etc. can be included.

They will enable presence detection with a 1-minute detection window.

Of course, many other modules will be added.

# Configuring Remote Antennas

Since Bluetooth has a relatively limited port, it’s possible that part of your home may be out of range of your antenna, depending on where your Jeedom box is located.
But there is a solution: you can expand the network by installing additional antennas.

The simplest approach is to use a Raspberry Pi (either one you already have or one set aside for this purpose, depending on the equipment you have). We’ll assume here that the Raspberry Pi is already running Raspbian and that SSH and Bluetooth are enabled.

## Set up the antenna

Go to the plugin page (Plugins > Home Automation Protocol) and click "Antennas."

1) Click "Add"
2) Choose a name
3) Enter the IP address and port (22 by default)
4) Enter the username (default is "pi") and password
5) Mount the Bluetooth device on the Pi ("hci0" on a default installation)
6) Save

## Installing the daemon

If there were no errors and your antenna has been successfully created in the plugin, you now need to install the necessary dependencies and start the daemon on the antenna, which will handle the connection between Bluetooth devices within range of the antenna and the plugin (and thus Jeedom).

1) Click the "Send Files" button; this may take a little while, so please be patient. A green banner confirming success will appear; if there was a problem, a red banner will appear. In that case, check the "Blea" log and verify the configuration (IP, username, password, etc.).
2) Next, click the "Run Dependencies" button. Again, this may take some time, so please be patient. A green banner will confirm success; a red one will indicate failure (again, check the Blea log).
3) Optionally, you can manually retrieve the dependency installation log by clicking "Dependency Log" and reviewing the log; a specific log file will be available in the plugin's settings.
4) If everything went well, you can click "Start the daemon." After no more than a minute, the last communication date should update, which means the daemon is communicating correctly with the BLEA plugin.
5) Final step (optional but recommended): Enable automatic daemon management by clicking the corresponding button. This will ensure that the plugin attempts to automatically restart the remote daemon in the event of a lost connection (useful if your remote Raspberry Pi has been temporarily unplugged from the power source or has been restarted following updates).


# List of Compatible Devices

Some devices, such as the lywsd03, need to be added to Mi Home at least once before they become active

You can find [here](https://compatibility.jeedom.com/index.php?v=d&p=home&search=&plugin=blea) List of compatible devices
