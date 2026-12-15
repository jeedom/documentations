# Open Enocean Plugin

This plugin enables Enocean compatibility

# Setup

## Plugin Configuration

> **Tip**
>
> To use the plugin, you must download, install, and activate it just like any other Jeedom plugin.

> **Important**
>
> The most important thing here is to select your USB controller (you can choose “Auto,” which will work for the Enocean USB300 dongle). For any other model, it’s best to select it from the list:

-   USB300: EnOcean GmbH EnOcean USB 300 DB
-   USB310: FTDI FT232R_USB_UART
-   Jeedom Smart: ttyS1

The other option available on this page is: **Automatically remove excluded devices**. This option allows you to remove devices from Jeedom when they are excluded.

You can also check the status of the dependencies and restart them. If you encounter any issues with the plugin, always restart the dependencies—even if they show as OK—just to be safe.

## Compatibility

You can find [here](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=openenocean) List of modules compatible with the plugin

# The plugin

Go to the Plugins/Protocol menu to find the plugin.

On this page, you can see the modules that are already included.

At the top of this page, you'll see several buttons (visible depending on whether you're in expert mode or not)

-   Add Button: Allows you to add certain modules that do not require pairing or that require commands to be sent from Jeedom
-   Inclusion Button: This button allows you to put Jeedom into Inclusion mode (several modes are available; only the first one is currently supported)
-   Exclusion Button: This button allows you to put Jeedom into Exclusion mode
-   Configuration Button: This button opens the plugin's configuration window
-   Health Button: This button provides a Health overview of all your modules

# Equipment

When you click on one of your modules, you'll be taken to its configuration page:

-   Name the module
-   Enable it/make it visible or not
-   Selecting a Parent Object
-   Assign a category to it
-   Set a communication monitoring timeout for certain modules
-   Post a comment

On the right-hand side, you'll find:

-   Device profile (usually detected automatically if the module supports it)
-   Select a model if multiple models are available for this profile
-   View the image

# Equipment with configuration

For some modules, there may be a "Configure" button; clicking it will take you to a page where you can configure it.

> **Important**
>
> Here, simply select all the options and click "Apply." (Note: All settings will be sent, so be sure to confirm everything.)

# Compatibility List

You'll find [here](https://compatibility.jeedom.com/index.php?v=d&p=home&search=&plugin=openenocean) A list of compatible modules, along with their inclusion procedures if any are specific.
