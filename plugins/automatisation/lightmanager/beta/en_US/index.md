# Light Manager  (Lighting Control)

## Description

This plugin allows you to turn the lights on or off based on whether someone is present and the outdoor light level. It can manage a delay after no movement is detected. It also supports an override feature to prevent the lights from turning off too soon if you turned them on manually and there is no movement.

## Setup

The plugin has no specific configuration.

## Equipment

### General

This is where you set the device name, whether it's active or not, its visibility, and more...

### Lighting

Here, you need to issue a command to turn the light on, turn it off, or check its status. This plugin only works with lights that provide binary status feedback (on or off).

### Motion

Here, you can set up your motion detectors—you can have as many as you want.

### Brightness

Set your light sensor and the threshold for turning on the light. You can set up multiple sensors. In this case, if any of the sensors falls below the threshold value, the light will turn on when motion is detected.

>**NOTE**
>
>You can also have the plugin retrieve the minimum brightness value over the last X minutes instead; please note that in this case, the brightness command must be logged.

### Delay

Here you can:

- Set the timeout period after which the lights turn off when there is no movement,
- Whether or not to enable the bypass if the light is not in the expected state (someone turned it on),
- The delay before the plugin resumes control of the lighting.

For the last two settings, the scenario is fairly simple: someone turns on the light, walks past the sensor, and then leaves; after XX seconds, the sensor sends a signal indicating that no one is present; then, after 1 minute (in this example), the plugin should turn off the light. With the override enabled, the plugin will do nothing and wait 5 minutes before resuming automatic control and turning off the light.</p>
