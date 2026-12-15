# EcoRT2 Plugin

This plugin allows you to manage an IPX 800 v4.

# Plugin Configuration

After downloading the plugin, all you need to do is activate it; no configuration is required at this stage.

> **NOTE**
>
> On this page, you can view the status of the daemon that monitors the ecoRT2.

# Device Setup

You can access the ecoRT2 device configuration from the "Plugin" menu, then "Home Automation Protocol":

Here you'll find all the settings for your equipment:

-   **ecoRT2 device name**: the name of your ecoRT2 device.
-   **Parent object**: Specifies the parent object to which the device belongs.
-   **Activate**: Turns your device active.
-   **Visible**: Makes your device visible on the dashboard.
-   **Category**: The device's categories (it may belong to multiple categories).
-   **IP**: The IP address of the ecoRT2.
-   **API Key**: ecoRT2 API key (by default, the API key is "apikey").
-   **Extension**: Here, you must specify the extensions present on the ecoRT2 so that Jeedom can query them. For example, for enOcean, enter ENO (if you have multiple extensions, separate them with commas (``,``)). All extensions are normally supported; for the extension code to be included, please refer to the extension's documentation.

The default plugin doesn't create anything. You'll need to do that yourself based on your configuration, but you'll be guided through the process.

# Commands

## Action

Here are the types of actions:

-   **On**: Sets an output (or virtual input) to 1, or assigns a value to an analog input (or counter).
-   **Off**: Sets an output (or virtual input) to 0.
-   **Toggle**: used to reverse the state of an output (or virtual input).

There are several types of actuators:

-   **Relays**
-   **Virtual event**
-   **Meter**
-   **Control wire**

> **NOTE**
>
> Certain types of actuators may be hidden depending on the type of action.

Then, depending on the type of action and the actuator, there are several parameters that can be:

-   relay number
-   virtual output number
-   meter reading and transaction (e.g., +200 or -100)
-   pilot wire number and command value (0: comfort, 1: eco, 2: frost protection, 3: off, 4: comfort-1, 5: comfort-2)

## Info

There are different types:

-   Instant Post
-   Relays
-   Virtual outing
-   Digital input
-   Meter
-   EnOcean
-   Meter reading
-   Index tore
-   Consumption Index
-   Index: Power Distribution
-   Television Guide
-   Job Index
-   Index/Post Date
-   Cumulative meter reading
-   Tore Price Accumulation
-   Cumulative price and consumption
-   Tore Distribution Price Summary
-   Aggregated TV and Internet pricing
-   Total price per item
-   Cumulative price per day per item
-   Control wire

For each type, Jeedom will ask you for the number of the desired piece of information.
