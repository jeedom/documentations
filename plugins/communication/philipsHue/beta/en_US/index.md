# Philips Hue Plugin

# Description

This plugin will allow you to integrate your Philips Hue ecosystem into Jeedom. The plugin lets you control up to two Philips Hue bridges simultaneously.

# Setup

## Plugin Configuration

Like any Jeedom plugin, the **Philips Hue** plugin must be enabled after installation.

Once the plugin is enabled, you’ll need to enter the IP address where your Philips Hue bridge is accessible. Normally, the plugin should prompt you to press the button on the bridge during the initial synchronization.

>**TIP**
>
>You can configure up to 2 Philips Hue bridges, which will be able to communicate with Jeedom simultaneously.

The **Philips Hue** plugin uses its own daemon to maintain constant communication with the Philips Hue bridge(s). You can check its status on the plugin's configuration page.


## Compatibility

All modules compatible with the Hue bridge are compatible with the Jeedom plugin.

## Device Setup

To access the various **Philips Hue** devices, go to the **Plugins → Communication → Philips Hue** menu.

# Transition

A somewhat unique command designed for use in a scenario. It allows you to set the duration, in seconds, of the transition between the current state and the next command.

For example, in the morning you might want to simulate sunrise over the course of 3 minutes. In your scenario, all you have to do is call the transition command with ``180`` as a setting, then use the color command to select the desired color.
