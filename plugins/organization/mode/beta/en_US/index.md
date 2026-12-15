# Mode plugin

The **Mode** plugin lets you create modes to easily manage different features *(home, alarm, presence, etc.)* and automatically perform actions when switching from one mode to another.

# Setup

This plugin does not require any special configuration and simply needs to be activated after installation.

## Equipment configuration

To access the various **mode** features, go to the **Plugins → Organization → Mode** menu.

>**INFORMATION**
>
>The "+ Add" button lets you add a new **mode** device.

Click on a device in **mode** to access its management page. The first tab provides access to the device's configuration options:

- **Device Name**: Device Name Mode.
- **Parent Object**: Specifies the parent object to which the device belongs.
- **Category**: Allows you to select the category of the device.
- **Options**:
    - **Activate**: Turns the device active.
    - **Visible**: Makes the device visible.

- **Lock Command**: Checkbox to display the lock command on the widget.

The second tab allows us to define the device’s various modes and the associated actions, if necessary:

- **Add Mode**: Click the button to create a new mode for the device.

Below is a list of the available modes:

![Modes](../images/mode_screenshot1.png)

Click on a mode's row to expand its configuration and access the management of input/output actions. The execution of these actions may be conditioned by the mode from which you are coming *(previous mode)* for input actions, or by the mode to which you are going *(next mode)* for output actions (see [the examples](#Exemples)).

>**INFORMATION**
>
>Click on the mode name to change it. Please note that if you change a mode’s name, you’ll need to review all the scenarios and devices that referenced it by its old name.

# Commands

You can view the list of commands by clicking the **Advanced Configuration** button for a device's **Mode**. Each mode created for a device will generate the corresponding action command in addition to the existing commands:

- **Locking**:
    - **Lock/Unlock**: Locks the thermostat to prevent any mode changes.
    - **Unlock**: Unlocks the thermostat.
>The **Lock Control** command must be checked for this command to appear on the widget.

- **Mode**: Current mode.
- **Previous Mode**: Previous Mode *(command not visible by default)*.
- **Return to Previous Mode**: Returns to the previously active mode.
- **Go to the next mode**: Allows you to go to the next mode in the list.

# Mode button colors

Each mode creates an action command with the same name. In a custom widget, these commands have 3 parameters:

- **#active_color#**: color of the current mode (default `var(--bt-success-color)`) ;
- **#inactive_color#**: color of other modes (default `var(--al-danger-color)`) ;
- **#current_color#**: is #active_color# if the button corresponds to the current mode, and #inactive_color# otherwise.

The default colors can be changed in the command's advanced settings, under the **Display** tab, in the **Optional Widget Settings** section (`active_color` and `inactive_color`). The widget is redrawn every time the mode changes.

# Examples

## Shutter modes

Example of a device with no input or output actions in any modes. A device of this type can be useful as a trigger for a scenario or to condition actions within a scenario:

![Shutter Mode](../images/mode_volet.png)

## Presence modes

Example of a device with actions defined when switching modes. For this device, we will create three modes using the **Modes** tab:

- **Present**
- **Absent**
- **Vacations**

![Mode présence](../images/mode_presence_mode.png)

When switching to **Home** mode, we want the alarm to turn off and the heating to switch to *Comfort (2 input actions)*:

![Mode présence action entrée](../images/mode_presence_entree.png)

When switching from **Home** mode to **Away** or **Vacation** mode, we want the alarm to become active *(1 exit action)*:

![Mode présence action sortie](../images/mode_presence_sortie.png)

For the **Away** and **Vacation** modes, we’ll simply create one input action for each to control the heating: *Eco* for **Away** mode and *Frost Protection* for **Vacation** mode:

![Vacation Mode](../images/mode_presence_absent_vacances.png)

### How presence modes work

- When switching from **Home** mode to **Away** mode, the alarm is active (action triggered by exiting **Home** mode) and the heating switches to *Eco* (action triggered by entering **Away** mode).
- When switching from **Home** mode to **Vacation** mode, the alarm is active (action triggered by exiting **Home** mode) and the heating switches to *Frost Protection* (action triggered by entering **Vacation** mode).
- When switching from **Away** mode to **Home** mode, the alarm is deactivated (**Home** mode entry action) and the heating switches to *Comfort* (**Home** mode entry action).
- When switching from **Away** mode to **Vacation** mode, the heating switches to *Frost Protection* (action triggered by entering **Vacation** mode).
- When switching from **Vacation** mode to **Home** mode, the alarm is deactivated (**Home** mode entry action) and the heating switches to *Comfort* (**Home** mode entry action).
- When you switch from **Vacation** mode to **Away** mode, the heating switches to *Eco* (action triggered by entering **Away** mode).

## Alternative presence modes

Let's slightly modify the previous example to illustrate filtering by actions:

![Filter](../images/mode_presence_filtre.png)

To achieve this, the alarm will no longer be triggered when exiting **Home** mode, but rather when entering **Away** and **Vacation** modes. After making this change, the result is as follows:

![Present](../images/mode_presence_bis_present.png)
![Away](../images/mode_presence_bis_absent.png)
![Vacations](../images/mode_presence_bis_vacances.png)

>**INFORMATION**
>
>In **Away** and **Vacation** modes, the alarm is active only if you switch from **Home** mode. If you switch from **Away** to **Vacation** *(or vice versa)*, the alarm is already active, so there is no need to repeat the action.

### How the alternative presence modes work

- When switching from **Home** mode to **Away** mode, the alarm is active (**Away** mode entry action) and the heating switches to *Eco* (**Away** mode entry action).
- When switching from **Home** mode to **Vacation** mode, the alarm is active (**Vacation** mode action) and the heating switches to *Frost Protection* (**Vacation** mode action).
- When switching from **Away** mode to **Home** mode, the alarm is deactivated (**Home** mode entry action) and the heating switches to *Comfort* (**Home** mode entry action).
- When switching from **Away** mode to **Vacation** mode, the heating switches to *Frost Protection* (action triggered by entering **Vacation** mode). The alarm is not activated.
- When switching from **Vacation** mode to **Home** mode, the alarm is deactivated (**Home** mode entry action) and the heating switches to *Comfort* (**Home** mode entry action).
- When switching from **Vacation** mode to **Away** mode, the heating switches to *Eco* (action triggered by entering **Away** mode). The alarm is not activated.
