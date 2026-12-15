# IPX800v4 Plugin

This plugin allows you to manage an IPX 800 v4

# Plugin Configuration

After downloading the plugin, simply activate it and check the boxes that apply to you for requests to the IPX800v4 (for example, check “X-Dimmer” if you have an X-Dimmer). You can also choose the frequency of requests to reduce the load on your IPX800v4 devices.

> **Important**
>
> After each change to the frequency or requests, you must restart the daemon for the changes to take effect

> **Important**
>
> To reduce the load, we recommend unchecking ALL-type requests and checking only the APIs that apply to you (you’ll find details in the IPX800v4 API documentation).

> **Note**
>
> On this page, you can view the status of the daemon that monitors the IPX800v4

# Device Setup

You can access the IPX800v4 device settings from the menu
plugins and home automation protocols:

Here you'll find all the settings for your equipment:

-   **IPX800 Device Name**: the name of your IPX800v4 device,
-   **Parent object**: specifies the parent object to which the device belongs,
-   **Activate**: turns your device active,
-   **Visible**: makes your equipment visible on the dashboard,
-   **Category**: the device's categories (it may belong to multiple categories),
-   **IP**: The IP address of the IPX800v4,
-   **API Key**: IPX800v4 API key (by default, the API key is apikey)

The default plugin doesn't create anything; it's up to you to do so in
depending on your setup, but you'll be guided through the process.

# Command

## Action

Here are the types of actions:

- On: sets an output (or virtual input) to 1, or assigns a value to an analog input (or counter)
- Off: Sets an output (or virtual input) to 0
- Toggle: reverses the state of an output (or virtual input)
- ...

There are several types of actuators:

- Relays
- Virtual outing
- Virtual entrance
- Virtual analog input
- Meter
- Control wire
- ...

> **Note**
>
> Certain types of actuators may be hidden depending on the type of action

Then, depending on the type of action and the actuator, there are several parameters that can be:

- relay number
- virtual output number
- virtual entry number
- analog input number and value to assign (leave blank if you want to select it using the slider)
- meter reading and transaction (e.g., +200 or -100)
- pilot wire number and command value (0: Comfort, 1: Eco, 2: Frost Protection, 3: Off, 4: Comfort-1, 5: Comfort-2)
- ...

## Info

There are different types (depending on your extensions):

- Relays
- Digital input
- Virtual entrance
- Virtual outing
- Watchdog
- EnOcean
- Analog input
- Virtual analog input
- Meter
- Roller Shutter: Option 1-3 for Shutter 3 of the VR 1 extension
- THL: in the format 1-TEMP for sensor 1 temperature, 3-HUM for sensor 3 humidity, or 2-LUM for sensor 2 light level
- 0-10V Extension
- Control wire
- Dimmer
- PWM
- Thermostat
- EnOcean
- ...

For each type, Jeedom will ask you for the number of the desired piece of information

# Pushing information from IPX to Jeedom

To avoid having to refresh information in Jeedom or sending queries too frequently (which can put a strain on the IPX800v4), you can configure the IPX800v4 to push information to Jeedom (note that this is not possible for all types of inputs/outputs)

Here is the syntax to use in an IPX push for:

- Update all digital inputs: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allD&data=$D``
- Update all relays: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allR&data=$R``
- Update all virtual outputs: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allVO&data=$VO``

Next, you need to create a scene for each type (input, relay, etc.) using:

- Event: ``ON EVENT`` and select the desired type (for example, Physical Outputs)
- Action: ``ON``
- Result: ``PUSH`` and select the corresponding push notification (for example, Jeedom Relay)

# Template

To help you, there's a template that lets you create certain types of commands all at once and more quickly.
