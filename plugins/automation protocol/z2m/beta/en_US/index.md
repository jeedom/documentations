# jeezigbee plugin

>**IMPORTANT**
>
>Documentation is currently being written; feel free to check back from time to time to learn more about this plugin


**The Jeezigbee plugin for Jeedom** builds on the excellent work done on **the open-source Zigbee2MQTT library** to provide **broad compatibility with various Zigbee devices**. It allows communication with the following Zigbee controllers:

-	**deCONZ (Conbee/Conbee 2/Raspbee/Raspbee 2 key)**: Tested and approved by the Jeedom team. *(You do not need to install the deCONZ app)*
-	**EZSP (Silicon Labs)**: Tested, validated
-	**XBee**: Not tested by the Jeedom team.
-	**Zigate**: Not tested by the team.
-	**ZNP (Texas Instruments)**: Tested and approved

>**IMPORTANT**
>
> First and foremost, you must update your adapter’s firmware (especially for EZSP, and the Popp adapter in particular); otherwise, the daemon will not work. Please refer to the manufacturer’s documentation. Feel free to visit the official Zigbee2MQTT page to find the firmware versions available for your adapter. [here](https://www.zigbee2mqtt.io/guide/adapters/)

In addition, the plugin includes numerous tools that allow you to:

- **OTA module updates**,
- viewing nodes and the **network graph**,
- managing **groups**,
- support for **binding**,
- Support for **Touchlink**

>**VERY IMPORTANT**
>
> Due to frequent firmware and hardware changes on the manufacturer’s end and potential bugs in their firmware (without necessarily being able to update it from Jeedom, since most manufacturers do not provide the updates), a module labeled as compatible may only be partially compatible (a button that doesn’t work, or no difference between the up and down buttons, no CO2 readings or sensor data from the module, etc.). Unfortunately, we cannot warn you in advance in the list because:
>- We may not necessarily have the module in question; many modules are added based on user feedback
>- From one week to the next, the module may have changed (new hardware, new firmware, or even a new module that hasn't changed its name)
>Under no circumstances can Jeedom be held liable for any missing features (or even a module that does not work) even though it is listed as compatible; like you, we are subject to the changes imposed by the manufacturer(s).

# Setup

## Plugin Configuration

**The jeezigbee plugin** uses dependencies that must be installed first (depending on your system, this may take several hours).

The plugin uses the MQTT protocol to communicate with Jeedom; therefore, you must have the MQTT Manager plugin installed and properly configured (in practice, if this isn't the case, Jeedom should handle everything on its own).

Once the dependencies have been installed, you can configure a Zigbee controller by specifying **the controller type and the controller port**, then (re)start the daemon.

In the plugin settings, you can:

- Select the version of Zigbee2MQTT by simply entering the version number in the field provided (the button next to this field lets you view the available versions). Then just save and re-run the dependencies
- The plugin also tells you if you have (at least) the version recommended by Jeedom; while it's not mandatory, it's recommended that you use this version or a newer one.
- You can change the listening port for the Zigbee2MQTT interface (it is not recommended to change this unless you know exactly what you're doing)
- It is possible to update the firmware on Elelabs EZSP controllers

### EZSP or Ember (Silicon Labs controllers)

Silicon Labs smart controllers (including those in the Atlas, Luna, and Smart boxes) can be used with two types of controllers:

- **Ember**: the current Zigbee2MQTT driver. It requires **EmberZNet 7.4 or later** firmware on the controller.
- **EZSP**: the old driver, **deprecated by Zigbee2MQTT** and no longer receiving updates. It is still required for controllers with firmware versions earlier than 7.4.

>**IMPORTANT**
>
> Not all boxes and keys have Ember-compatible firmware yet. Only switch to Ember if your controller's firmware is version 7.4 or higher: with older firmware, the daemon will not be able to start. In that case, stay with EZSP.

To switch from EZSP to Ember:

1. If necessary, update the controller's firmware (using the **Update Firmware** button in the plugin settings, or the manufacturer's tool) to EmberZNet version 7.4 or later.
2. In the plugin settings, select the **Ember** controller type, then save.
3. Restart the daemon and check the logs to verify that Zigbee2MQTT starts up correctly.

If you encounter a problem during startup, switch back to the EZSP type and restart the daemon.

>**IMPORTANT**
>
> There are two modes for the plugin: local, where everything runs on your Jeedom—this is the recommended mode. For advanced users, it’s possible to use remote mode; in this case, Jeedom does not manage Zigbee2MQTT, so you’ll need to install it yourself (typically on a Docker container running on Jeedom or on another machine). Please note that in remote mode, both the MQTT Manager and Zigbee2MQTT must be connected to the same MQTT broker (Mosquitto).

>**IMPORTANT**
>
> When using the software for the first time, if you are in local mode, you MUST run the dependencies (even if everything looks okay). Note that to update Zigbee2MQTT, simply run the dependencies; you can view the new versions of Zigbee2MQTT [here](https://github.com/Koenkk/zigbee2mqtt/tags)

To access Zigbee2MQTT from the Jeezigbee plugin (for example, to force the removal of a module) go to the Jeezigbee plugin settings, then to the "Configuration" section, and click on "z2m Interface." This will open the Zigbee2MQTT web interface. Once in the module, you’ll be asked for the ID, which can be found on the Jeezigbee configuration page.

Please note that this is only possible if you are using a local installation of Zigbee2MQTT.

## Compatibility

You can find [here](https://www.zigbee2mqtt.io/supported-devices/) List of modules compatible with the plugin

>**IMPORTANT**
>
>For now, the plugin uses autoconfiguration, meaning it doesn’t contain any specific settings for a given module; instead, it retrieves information from Zigbee2MQTT to automatically generate commands. This means that any Zigbee2MQTT-compatible module should work immediately with the plugin. However, this results in a huge number of commands being generated, not all of which are necessarily useful. We are currently adding a specific configuration system for certain modules to improve the commands and their presentation.

## Device Setup

### Adding a Zigbee module

Inclusion is the most complex part of Zigbee. Although simple, the process often needs to be repeated several times to succeed. With the Jeedom plugin, it’s easy—just click the **Inclusion Mode** button, after which you have 3 minutes to include the device.

The pairing procedure is specific to each module. Please refer to the manufacturer's documentation for instructions.

>**TIP**
>
>Be sure to reset the module before adding it to the system. Also, make sure to keep the module active during the pairing process (be careful not to keep it active for too long and accidentally trigger a reset).

As usual, you can name your device, assign it a category or an object parent, and enable it or make it visible.

Other, more specific settings are also available:

- **Identification**: the device's unique identifier. This remains the same even when re-adding the device or if you switch to a different type of Zigbee controller.
- **Z2m Controller**: allows you to select the Zigbee controller communicating with the device (currently, the plugin does not support multiple controllers)
- **Auto-refresh (cron)**: allows you to add a cron job that triggers a refresh of the device's values (note: there is no guarantee that the module will actually update them; it must support this feature)
- **Do not allow messages if the device has not been seen for more than (s)**: Every Zigbee device has a "last seen" date. In rare cases, Zigbee2MQTT may send messages from the device even if it is no longer present (unplugged or out of battery). In this case, to prevent “false” command updates, you can specify: “If the device’s last communication was more than X seconds ago, then ignore value updates.” Please note that this option is intended for advanced users only.

The **Information** section displays the device model. It also includes an image of the device (which cannot be modified because it comes from Zigbee2MQTT) and access to the module's configuration

In the **Commands** tab, as usual, you'll find the commands for interacting with the module.

### Module Configuration

Here is an important window that you'll find here:

- Information: contains all useful information about your module (model, manufacturer, status, power supply, OTA, description, endpoints, etc.)
- Configuration: contains your module's configuration settings, if any (often there are none, so this field is empty)
- Binding: Here you’ll find the existing binding (link) (generally, you’ll always have a line to connect your module to your coordinator). You can also add a binding between two modules; be sure to wake up battery-powered modules during the binding process. Important: Binding depends on the manufacturer (not the plugin); some manufacturers do not support direct binding and require a group; there are also incompatibilities between manufacturers (unfortunately, we cannot list them all).
- Reporting: If the module supports this feature, you can configure here how often the module sends information to the coordinator (i.e., Jeedom).
- Raw data: used only for support purposes; you will be asked for this information if there is a problem with a module

### Module not recognized

If the plugin does not recognize the module (no commands), you should check [here](https://www.zigbee2mqtt.io/supported-devices/): If it's supported, contact Jeedom support (or post in the community) so they can look into why. If your module isn't on the list of modules supported by Zigbee2MQTT, you'll have to wait for it to be added.

>**INFORMATION**
>
>The Jeedom team reserves the right to reject any integration request. It is always best to choose equipment whose compatibility has already been confirmed.

## OTA Module Updates

OTA *(Over-The-Air)* updates are firmware updates for the modules. The process may take some time (several hours, depending on the number of modules) but improves the overall reliability of the Zigbee network. To update a module, the manufacturer must provide its firmware:

- For **Ikea** and **Ledavance**, the firmware is made available directly online, where the plugin will retrieve it.
- For others (see [here](https://github.com/Koenkk/zigbee-OTA/tree/master/images)), the manufacturer may unofficially provide an update in certain cases.
- For everyone else, it is not possible to update the module from within the plugin.

From the module's settings, you can request a firmware check and initiate an OTA update.

# Greenpower

Greenpower technology is normally supported by the plugin; it is currently being qualified by Jeedom SAS

# Zigbee Networks

The tools provided in the plugin greatly assist in setting up a high-quality Zigbee network. Go to the plugin’s main page, which lists all devices, and click the **Zigbee Networks** button to access various information and actions related to the Zigbee network, as well as a diagram representing it.

## Setup

This is where you'll find all the advanced settings for Zigbee2MQTT. Please note that this is a list generated by Zigbee2MQTT (which is why everything is in English).

## Network diagram

The network diagram provides an overview of the Zigbee network and the quality of communication with the various modules. Be sure to run an update for it from time to time (this takes about ten minutes and may slow down your Zigbee network); once the update is complete, close the **Zigbee Networks** window and reopen it.

>**IMPORTANT**
>
>The network diagram is provided for illustrative purposes only and may not be accurate (particularly for battery-powered modules, which often do not report their routing information, or sometimes do not report it at all)

## Optimizing the network

To optimize the reliability of your Zigbee network, **it is highly recommended that you have at least 3 router modules that are continuously powered and avoid unplugging them**. In fact, during our tests, we noticed a significant improvement in the reliability and resilience of the Zigbee network when router modules were added. It is also advisable to include them first; otherwise, you will have to wait 24 to 48 hours for the “end devices” *(non-router modules)* to discover them.

Another important point is that when you remove a router module, some of the “end devices” *(non-router modules)* may be lost for a period of time *(ranging from tens of hours or even longer)* or even permanently, and you may have to re-add them.
Unfortunately, this is due to the way the manufacturer designed the integration of its hardware into a Zigbee network and therefore cannot be corrected by the plugin, which does not handle the routing aspect.

Finally, and even though this may seem obvious to some, we’d like to remind you that Wi-Fi or remote Zigbee gateways are, by definition, less reliable than USB gateways. The Jeedom team therefore recommends using a USB Zigbee gateway.

# Group

In Jeedom, you can create groups of Zigbee devices. Since these groups can contain anything and everything, Jeedom cannot manage commands within them—so it’s up to you to add them. It’s very simple: just click the button to add a command, give it a name, and enter the logical ID, type, and subtype of one of the devices in the group that contains the desired command. Note that Jeedom supports both action-type and info-type commands within groups.

# External converter

Zigbee2MQTT allows you to add external converters (to support modules that aren't officially supported). To add an external converter, simply go to the plugin's settings (Plugin -> Plugin Management -> Jeezigbee), click the "Edit" button next to the "converter" line, and drag and drop or edit your converter into the folder indicated by Jeedom.

>**IMPORTANT**
>
>Support does not cover the creation or use of external converters.

# Special Commands

## IR Command

Modules that send IR codes are a bit unique because there is no predefined list of IR codes, so you’ll need to find the IR command yourself and then add a command in Jeedom with the following logical ID: `ir_code_to_send::VOTRE CODE IR`

## Custom Command

This section is primarily intended for advanced users who would like to add specific commands. Everything is handled through the command's logical ID:
- action : `json::{"temperature":25}` to send `{"température":25}` in this thread `set` For the equipment, to send a command to a subtopic, simply enter, for example: `/arm_mode` in subtopic and `json::{"mode":"arming_stay"}` in Logical ID to send `{"mode":"arming_stay"}` on `set/arm_mode`
- info: `temperature` to retrieve the field `temperature` from the device's JSON or `temperature::min` to retrieve the subfield `min` from the panel `temperature` equipment

>**NOTE**
>
> For commands of the action type, you can use the following tags `#slider#`, `#message#`, `#title#` or `#select#` depending on the command type to pass a parameter

# Sonoff E USB Flash Drive

## Automated website

On this site, using Chrome (Edge should also work), you can automatically flash your USB drive with the latest firmware by plugging it into your PC:

[Silabs Firmware Flasher](https://darkxst.github.io/silabs-firmware-builder/)

## Command-line mode with firmware selection

This method allows you to flash the key under Linux with the firmware of your choice:



```
apt install -y python3-pip python3.11-venv
python3 -m venv flash
flash/bin/pip3 install universal-silabs-flasher
cd flash/
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff probe
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff flash --firmware ../ncp-uart-sw_EZNet7.4.3_V1.0.0.gbl
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff probe
```

List of [firmware](https://github.com/itead/Sonoff_Zigbee_Dongle_Firmware/tree/master/Dongle-E).

Be sure to use the correct GBL filename when flashing.

# FAQ

[Link](https://www.zigbee2mqtt.io/guide/installation/20_zigbee2mqtt-fails-to-start.html) Go to the Zigbee2MQTT FAQ

>**I have a bunch of blue notification messages in the bottom right corner, and I don't understand any of them**
>
>We are currently sorting through the messages sent by Zigbee2MQTT to determine which ones are useful and which are not; however, by default, we prefer to display everything.

>**I'm getting strange errors with battery-powered modules or having trouble adding them**
>
>We have noticed that a significant portion of the issues with battery-powered modules are due to the batteries or, possibly, problems with resetting the modules before adding them to the system. Even if the batteries appear to be new, it is advisable to test them with new batteries to rule out this possibility.

>**My module is draining its batteries very quickly**
>
>Make sure your Zigbee dongle is running the latest firmware. In 90% of cases, excessive battery drain is caused by a problem with the firmware.

>**I can't add new modules**
>
>There are several options for this:
>- You already have a lot of modules and have exceeded the limit on the number of active modules (usually 31). Try adding router nodes (note that there is no clear standard for router nodes, so there may be incompatibilities between manufacturers...).
>- If you're using Conbee: try unplugging the dongle for 2 minutes, plugging it back in, and restarting the daemon; this is a known issue with Conbee dongles (even when running Deconz), and a "cold reboot" is required for the integration to work again
>- If you have an SSD connected via USB 3.0, try connecting it to a USB 2.0 port

>**I don't have as many commands as there are buttons on my remote control**
>
>For example, I have two buttons on my remote control, but in the Jeedom command list, I only see one command!!! This is normal; the command in Jeedom takes on a different value depending on which physical button is pressed. The easiest way to see this is to go to “Advanced Configuration” (top right) then “Logs” (also top right) and press the buttons on the remote control to see the different command values.

>**I don't have a picture of my module**
>
>It's no big deal—it doesn't mean it's unusable or unrecognized; the image is just for illustration. If you really want it, you'll need to contact support so they can check why you don't have it (usually it's due to a non-standard character in the module's model name).

>**Change the PAN_ID and Network Key**
>
>Once you've made the change in the Jeedom interface or in Zigbee2MQTT, you need to stop the daemon and delete the coordinator_backup.json file (it's located in `/var/www/html/plugins/z2m/data`), restart the daemon.

>**I'm getting an error `Error: Reset error: Error: {"sequence":-1} after 10000ms` and an ELELABS key or an Atlas box**
>
>You need to update the firmware on your Zigbee dongle. To do this, in the jeezigbee plugin settings, click “Update Firmware,” fill out the various fields in the window, and then confirm. Be very careful not to do this on a Luna box—it will break the Zigbee dongle. If the update doesn’t work, try performing a “Bootloader Fix.”

>**My device isn't recognized**
>
>If your device isn't recognized, it means it isn't yet supported by the Zigbee2MQTT library. You can create a converter for your device. Please refer to the document [Support for new devices](https://www.zigbee2mqtt.io/advanced/support-new-devices/01_support_new_devices.html) and also for Tuya hardware. [Supports new TuYa devices](https://www.zigbee2mqtt.io/advanced/support-new-devices/02_support_new_tuya_devices.html).
>
>In any case, we need to open an exit onto [GitHub here](https://github.com/Koenkk/zigbee2mqtt/issues)
>
>Once the converter has been created, you'll need to add it to the plugin to test it.
>1) From the Jeedom file editor,
>- Create a folder with the name of your equipment's brand in plugin/z2m/core/converters>
>- Go to this folder
>- Create a file named Brand_Equipment_Part_Number.js. For this example, we'll use Tuya_TZE204_81yrt3lo.js
>- Paste the converter components into this file.
>- Save and close the file.
>
>2) Restart the plugin daemon

>**SONOFF Model P: Firmware Update and Fix for the "unknown record type 3" Issue**
>
>An explanation of how to flash the key was posted on the forum. If you get the "unknown record type 3" error, you'll need to convert your .hex file to .bin as explained in the tutorial. Thanks to JeedGeek for the explanation. [here](https://community.jeedom.com/t/flasher-sa-cle-usb-zigbee-sonoff-p-avec-lutilitaire-ti-sous-windows/109453)

>**I'm getting an error when updating the firmware on Luna**
>
>You must disable the plugin daemon (Plugin -> Plugin Management -> Jeezigbee, then Automatic Management -> Disable), and restart the Luna (Settings -> System -> Restart). Once the box has restarted, you must restart the firmware update. Please note that this may take up to 10 minutes. Don’t forget to re-enable automatic daemon management once the update is complete.

>**I'm getting the error: "Refusing to start because configuration is not valid; the following errors were found: devices/0xXXXXXXXXXXXXXXXX/homeassistant must be an object, not null"**
>
>This is a bug in zigbee2mqtt. Go to the Jeedom configuration, select the OS/DB tab, then click File Editor. From there, navigate to plugins/z2m/data and open the configuration.yaml file. In that file, find the line that says "homeassistant" and delete it, then restart the daemon.

>**I'm getting the error "Configuration is not consistent with adapter backup"**
>
>Go to Jeedom's settings, then OS/DB, then File Editor. Next, go to plugins/z2m/data and delete the coordinator_backup.json file.

>**I'm getting the error "Refusing to start because configuration is not valid, found the following errors: 0850 device_options must be an object"**
>
> Go to the Jeedom configuration, select the OS/DB tab, click on the file editor, and then navigate to the folder `plugins/z2m/data`, open the configuration.yml (or configuration.yaml) file, delete the line containing `device_options`, and then restart the daemon
