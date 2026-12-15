# MQTT Manager Plugin

## Description

The **MQTT Manager** plugin allows you to connect Jeedom to an existing MQTT broker or to install one locally or in Docker using the **Docker Management** plugin.

This plugin offers several features:

- Serves as a foundation for other plugins for everything related to MQTT.

- Operate in "standalone" mode by creating action/info commands to send and receive messages over MQTT.

- Control Jeedom from another MQTT device *(such as Nodered)*. The plugin can both execute commands and relay all Jeedom events via MQTT.

# Setup

After installing and activating the plugin, the installation of dependencies should begin unless automatic management has been disabled beforehand. In that case, you’ll need to click the **Restart** button to start this installation phase.

## Plugin Configuration

To begin configuring the plugin, you must select the connection mode to the broker from the three available options:

- **Local broker**: The Mosquitto broker is installed directly on the machine hosting Jeedom *(default mode)*.

- **Local Docker Broker**: The Mosquitto broker is automatically installed and configured in a Docker container using the official **Docker Management** plugin.

>**INFORMATION**
>
>In this mode, setup may take several minutes.

- **Remote broker**: If you are using an existing broker, simply enter its address *(example: `mqtt://192.168.1.10:1883`)*.

Once the Mosquitto broker is installed *(if necessary)*, you can proceed with the rest of the configuration:

- **Authentication**: You can specify usernames and passwords for logging in:

  - In local mode, you can enter a `nom d'utilisateur:mot de passe` On each line, each pair of credentials will have valid access to the broker. If no credentials exist, Jeedom automatically creates them.

  - In standalone mode, simply enter the pair on the first line `identifiant:mot de passe` for Jeedom (example: if the username is `jeedom` and the password `mqtt`, you must enter `jeedom:mqtt`).

>**IMPORTANT**
>
  > Authentication is required in local mode. After adding the device, you must restart Jeedom for the changes to take effect.

- **Jeedom Root Topic**: The root topic for sending a command to Jeedom or to which it forwards events. Please note that you can only have a maximum of 1 or 2 levels.

- **Send all events**: Check this box to send all events from Jeedom commands via MQTT.

- **Post Template**: Formatting for Jeedom event posts *(possible tags: `#value#`, `#humanName#`, `#unit#`, `#name#`, `#type#`, `#subtype#`)*.

- **Subscribed plugins**: List of plugins subscribed to the MQTT Manager plugin in the form `plugin(topic)`.

## Device Setup

You can create MQTT devices directly within the plugin.

You must specify the root topic for the device *(`test` (for example)*, please note that the root topic cannot have more than 2 levels (e.g. `niveau1/niveau2`) then depending on the type of commands:

- **Info commands**: Just enter the full topic name.
>For example, if you set `toto/1`, all posts in this thread `test/toto/1` will be automatically written to the command in question. The system can handle JSON-type fields; in this case, you must enter `toto/1/key1` or `toto/1/key1/key2` to go down one level.

- **Action commands**: Just specify the topic and the message.
>For example, if you set `toto/2` with the message `plop` Each click on the command will send the message `plop` in this thread `test/toto/2`.

>**INFORMATION**
>
>In commands of the action type, you can use tags `#slider#`, `#color#`, `#message#` or `#select#` which will be automatically replaced by their value when the command is executed *(depending on its subtype)*. On the other hand, if the message is of type `json` you need to add the prefix to it `json::`.

>**IMPORTANT**
>
>The thread `jeedom` is reserved (this can be changed in the settings), so you should not send anything other than commands to control Jeedom


# Jeedom via MQTT

Jeedom can be controlled via MQTT. Below are the various possible topics, assuming that the root topic is `jeedom` *(adjust if you have changed the default configuration)*:

- `jeedom/cmd/set/#cmd_id#` : executes the command with the specified ID `#cmd_id#`. You can pass the parameters in the message as fields `json` depending on the command type, for example:
  - **default**: no parameters.
  - **slider**: `{slider : 50}`.
  - **message**: `{title : "coucou", message : "salut ca va ?"}`.
  - **color**: `{color : "#96c927"}`.
  - **list**: `{select : 1}`.
  - **Command Info**: You can send a value directly or specify an update date *(optional)* `{value : "coucou", datetime : "2021-12-12 10:30:00" }`.

- `jeedom/cmd/get/#cmd_id#` : Retrieve the value of the command with the ID `#cmd_id#`. Jeedom will return `jeedom/cmd/value/#cmd_id#` with the command value as the message.

- `jeedom/cmd/event/#cmd_id#` : event on the command with ID `#cmd_id#` with a message that reads `json` containing various pieces of information, including the command value.

# Uninstall the Mosquitto broker

There are two ways to uninstall the Mosquitto broker installed locally on the machine:

- **Broker in Docker**: First, use the **Delete** command for the device `mqtt2_mosquitto` from the **Docker Management** plugin *(Plugins > Programming > Docker Management)*. You can then delete this device entirely.

- **Local broker**: You must then click the red **Uninstall Mosquitto** button on the plugin's general settings page.


# Auto Discovery

The plugin can automatically detect several types of modules. To do this, simply enable automatic detection on the plugin's main page and restart the daemon.

>**IMPORTANT**
>
>For Tasmota-type modules, it is absolutely essential that the full topic configuration be `%topic%/%prefix%/`


# Transmitting information between two Jeedom systems via MQTT

## With assistant

On the source Jeedom (the one sending the information), go to the plugin settings, click "MQTT Information" under "Local MQTT Transmission," and then copy the text displayed in the window that appears.
On the target Jeedom (the one receiving the data), click "Receive" under "Local MQTT Transmission" and paste the information you copied earlier.


## Manually

Thanks to the plugin, it’s possible to send commands between two Jeedom systems (this system is intended to replace Jeelink). Here’s how to set it up:

- **On the Jeedom source, you need to**:
  - In the MQTT Manager plugin settings, configure the "Jeedom Root Topic" field. The default value is "jeedom"; it is recommended to use a unique value for each Jeedom instance (e.g., "jeedom_living_room").
  - Next, you can either check the "Transmit all events" box (still in the MQTT Manager plugin settings); however, this isn't the most recommended option because it will send all devices to the target Jeedom. The best approach is to go to the devices you want to transmit, open the device’s advanced settings (button in the top right corner of the device’s configuration page), and then under “Additional Information,” check “Transmit device via MQTT.”
- **On the target Jeedom, you must**:
  - Without configuring the MQTT Manager plugin, set the "Linked Jeedom Topic" field to the value of the "Jeedom Root Topic" from the source Jeedom. You can enter multiple source Jeedom systems by separating them with commas. Be very careful here: under no circumstances should the "Jeedom Root Topic" be the same across different Jeedom systems. This field is the unique identifier for each Jeedom system, so it is absolutely essential that the values be different.
  - In Plugins -> Programming -> MQTT Manager, be sure to enable auto-discovery (disabled by default)

Next, just go back to Jeedom—still in the plugin settings—and click "Send Discovery."

>**IMPORTANT**
>
>This configuration assumes that the Jeedom devices are connected to the same Mosquitto broker. If this isn't possible, you'll need to configure one of the two Mosquitto instances to send the values from the desired topics to the other Mosquitto instance (see the next chapter) or use assisted mode, which will handle everything for you

>**IMPORTANT**
>
>If you change the value of the "Publication Template" field (empty by default), auto-discovery will not create the correct commands; in this case, you will need to adjust the configuration yourself


# Connected two different Mosquitto devices

>**IMPORTANT**
>
> If you used the wizard for local transmission, you don't need to follow this section; Jeedom has already taken care of everything for you.

It is possible to link topics across multiple Mosquitto instances; here is the configuration to add in Mosquitto. This configuration only needs to be done on one of the Mosquitto brokers:

````
connection #NOM_CONNEXION#
address #REMOTE_ADDRESS#:#REMOTE_PORT#
topic # both 0 #LOCAL_TOPIC#/ #REMOTE_TOPIC#/
cleansession true
notifications false
remote_clientid #REMOTE_CLIENT_ID#
remote_username #REMOTE_USERNAME#
remote_password #REMOTE_PASSWORD#
local_username #LOCAL_USERNAME#
local_password #LOCAL_PASSWORD#
start_type automatic
````

For example, suppose you want to send devices from jeedom_2 to jeedom_1, where:
- jeedom_1:
  - IP: 192.168.1.45
  - Root topic: jeedom_1
  - Related topic: jeedom_2
  - authentication: jeedom:password_1
- jeedom_2
  - Root topic: jeedom_1
  - authentication: jeedom:password_2

Here is the configuration you need to add in jeedom_2 (mosquito parameter):

````
connection jeedom_1
address 192.168.1.45:1883
topic # both 0 jeedom_2/ jeedom_2/
cleansession true
notifications false
remote_clientid jeedom_2
remote_username jeedom
remote_password password_1
local_username jeedom
local_password password_2
start_type automatic
````

>**NOTE**
>
> - `#NOM_CONNEXION#` : It can be whatever you want—it doesn't matter. For example, you can use source_jeedom_name-target_jeedom_name
> - `#REMOTE_CLIENT_ID#` : It doesn't matter either; you just need to set a single channel
> - `#LOCAL_TOPIC#` : name of the local topic; often this will be "Jeedom Root Topic" from the local Jeedom
> - `#REMOTE_TOPIC#` : local topic name; often this will be "Jeedom Root Topic" from the remote Jeedom

>**IMPORTANT**
>
> In Jeedom, the credentials (`username` and `password`) are available on the plugin's configuration page under "Authentication" in the form of `username`:`password`

# Connecting Jeedom devices via the Internet

>**IMPORTANT**
>
> You should only do this if your Jeedom devices are not on the same local network. If you do this with two Jeedom devices on the same local network, you will experience performance and reliability issues, as well as data loss in the event of an internet outage (or Jeedom cloud maintenance). In short, this configuration should be used only as a last resort.

To connect Jeedom devices over the Internet, there are several options: you can deploy a Mosquitto server with a cloud hosting provider or make one of your Mosquitto servers accessible over the Internet (be mindful of security; Jeedom cannot be held responsible in the event of any issues). Alternatively, you can use the Jeedom cloud service (the only option covered in this documentation).

>**IMPORTANT**
>
> The Jeedom cloud service is not yet available to users; we must first ensure that all load and reliability tests are successful.

Using the Jeedom Cloud service is very simple. On the source Jeedom (the one sending the information), just go to the plugin settings and click "Send" under "Jeedom Cloud," then note down the "Jeedom Cloud ID." Next, go to the target Jeedom (the one that receives the information) and, in the plugin settings, click “Receive” and enter the source’s “Cloud ID” (which you retrieved in the previous step).

That's it—you're done! All you have to do now is select the devices to be transmitted in the Jeedom source, then click "Send Discovery" in the Jeedom source plugin settings.

>**IMPORTANT**
>
> The Jeedom cloud service only works with Jeedom devices linked to the same Market account; it is not possible to transfer information between Jeedom devices on different Market accounts

# FAQ

>**After updating the system packages (apt) or performing an unattended upgrade, nothing works anymore**
>
>Updating the mosquitto package resets the service file to its default settings, so mosquitto no longer points to the correct configuration file. To fix this, simply reinstall mosquitto from the plugin's configuration page.
