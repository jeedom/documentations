# Shutter Control Plugin

The **Shutter Control** plugin allows you to easily manage the automatic positioning of your shutters based on the sun’s elevation and azimuth and/or other conditions of your choice. All calculations are performed directly by the plugin without requiring an internet connection.

When used correctly, this plugin can replace all the scenarios related to opening, closing, or adjusting the position of your shutters. You can find an example of how to use it by reading [this blog post written by Loïc](https://blog.jeedom.com/5543-gestion-de-mes-volets/).

>**IMPORTANT**
>
>The **Shutter Control** plugin only works with devices that have **an action/slider command** allowing you to **set the shutter to a specific percentage of open or closed**. If your shutter only operates in the open/closed positions, the plugin will not work.

# Setup

The **Shutter Management** plugin simply needs to be enabled after installation and requires no further configuration.

## Shutter Configuration

To access the various **Shutter Management** features, go to the **Plugins → Automation → Shutter Management** menu.

>**INFORMATION**
>   
>The **+ Add** button lets you add a new shutter to automate.

All automation settings for each shutter are configured from the first tab of the device:

- **Shutter Name**: Name of the device.
- **Parent Object**: Specifies the parent object to which the device belongs.
- **Category**: Allows you to select the category of the device.
- **Options**:
    - **Activate**: Turns the device active.
    - **Visible**: Makes the device visible.

Below, we'll be able to configure the automation engine itself:

- **Condition for verification**: Condition that must be met for automatic control to activate; if this condition is not true, the plugin will not change the shutter position *(default value: always active)*.
- **Check Frequency**: Frequency at which exceptions and positioning conditions are checked.
- **Take Control**: Choose whether or not to allow the automated control system to change the shutter's position if it has been operated manually.
>*Example: The system closes the shutter, and then you open it manually a few minutes later. In this case, automatic control will only resume if **Take Control** is set to "**Yes**," if the time limit for resuming manual control has expired, or if the **Resume Control** command is triggered.*

- **Resume on mode change**: Check the box to resume automatic control when the mode changes.
- **Priority Immediate Action**: Check the box to ensure that exceptions with immediate action are executed regardless of other conditions, even if the rule is suspended.

>**IMPORTANT**
>
>The "modes" mentioned here refer to the modes defined in the **Commands** tab for each device in the **Shutter Management** plugin and do not in any way refer to any modes in the **Mode** plugin.

Next, you'll need to enter the building's coordinates to calculate the sun's position:

- **Use General Settings**: Check the box to use the credentials entered in Jeedom's general settings.

or

- **Latitude**: The latitude of the building or the shutter.
- **Longitude**: The longitude of the building or the shutter.
- **Altitude**: The altitude of the building or the shutter.

Finally, all that's left to do is enter the information regarding the shutter control:

- **Closure/Opening Percentages**: Specify the minimum closure percentage *(usually 0)* and the maximum opening percentage *(usually 99 or 100)*.
- **Movement Duration**: Maximum time, in seconds, required to complete a full opening or closing movement.
- **Status Command**: Enter the info/numeric command indicating the shutter's current position.
- **Positioning Command**: Enter the action/slider command used to position the shutter.
- **Refresh Command**: Enter the action command that refreshes the shutter position *(optional)*.
- **Default Action**: The action that will be performed by default if no exception or position is valid.

![Setup](../images/sunshutter_eqLogicConfig.png)

# Exceptions

This tab allows you to define specific rules that will override the conditions related to the sun's position in the next tab. The rules are checked one after another; the automation engine stops at the first valid rule and moves the shutter to the specified position.

- **Condition**: The condition that must be met for the rule to be valid *(optional)*.
- **Mode**: If specified, the condition will be valid only if the shutter is currently in the specified mode. You can specify multiple modes by separating them with commas *(optional)*.
- **Immediate exception**: Check the box to have the rule execute immediately as soon as the condition is met. Please note that this only works when the status of commands changes. For example, if you set `#hour# == 1022` The immediate exception won't work. The same goes for variables.
- **Pause**: Check the box to pause automatic management as long as the rule is valid.
- **Position**: The desired position as a percentage if the rule is valid *(blank = no action)*.
- **Label**: Label associated with the validation of the exception rule *(optional)*.

![Exceptions](../images/sunshutter_exceptions.png)

# Positioning

In this tab, you can automatically adjust the position of the shutter based on the sun's position.

- **Condition**: A condition, in addition to the position, that must be met for the shutter's position to be validated *(optional)*.
- **Azimuth**: Enter the sun's azimuth range in degrees within which the condition will be valid.
- **Elevation**: Enter the sun's elevation angles in degrees within which the condition will be valid.
- **Position**: The desired position as a percentage if the positioning conditions (and any additional conditions, if applicable) are met.
- **Label**: Label associated with the validation of the positioning condition *(optional)*.

![Terms and Conditions](../images/sunshutter_conditions.png)

>**TIP**
>
>The website [suncalc.org](https://www.suncalc.org){:target="\_blank"} Once you've entered your address, this feature lets you view the sun's position and the azimuth and elevation angles based on the time of day *(just drag the little sun at the top)*.

# Programming

This tab appears only if the **Agenda** plugin is installed on your Jeedom. It lists the **Agenda** plugin's schedules that control the automatic operation of this shutter—for example, to schedule a manual pause and resumption during a child's nap time.

# Commands

This last tab provides access to the list of commands and allows you to define or delete modes for automatic shutter control:

- **Sun Azimuth**: Current azimuth angle of the sun.
- **Sun Elevation**: Current angle of the sun's elevation.
- **Refresh**: Forces an update of the **Sun Azimuth** and **Sun Elevation** commands.
>Of course, it is possible to use the values from the **Sun Azimuth** and **Sun Elevation** commands elsewhere in Jeedom.

- **Management Status**: Current status of automatic management in binary *(0 = suspended / 1 = active)*.
- **Force Action**: Forces the calculation of the shutter's position based on the sun's position and any exceptions, and applies the positioning regardless of the status of automatic control *(whether suspended or not)*.
- **Last position**: The last position requested from the shutter by the plugin.
- **Label**: A label corresponding to a valid exception or positioning condition.
- **Pause**: Pauses automatic shutter control.
- **Pause (Label)**: Current status of the automatic shutter control pause *(None / Manual / Auto)*.
- **Reset**: Forces the automatic control system to restart.
>This is the command you'll need to run to switch back to automatic control if you've manually adjusted the position of your shutter and set **Take Control** to "**No**".

- **Mode**: Current mode of the shutter.

The blue **Add Mode** button allows you to add a new action command whose name will correspond to the new active mode as soon as it is executed.

>**TIP**
>
>For example, you can set a **Day** mode and a **Night** mode and configure your roller shades to open and close according to these two modes.

# Health

The **Shutter Management** plugin features a **Health** window on the general equipment page, which allows you to view the settings for each automatic control at a glance.

# Panel

The plugin also features a management panel available in both desktop and mobile versions. To enable it, simply go to **Plugins → Plugin Management**, click on the **Shutter Management** plugin, and check the boxes to display the panels at the very bottom right.
