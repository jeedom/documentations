# Alarm Plugin

The Alarm plugin enables Jeedom to function as a true alarm system for home automation—one that’s very easy to use and configure.

## Plugin Configuration

After downloading the plugin, all you need to do is activate it; no additional configuration is required at this stage.

## Immediate concept

This is a very important concept in the Alarm plugin, and it’s crucial to understand it thoroughly. To put it simply, it’s as if you had two alarms: the first is the immediate alarm, which does not take trigger delays into account (note that it does take activation delays into account), and the second alarm, which does take trigger delays into account.

**Why this immediate focus?**

This real-time feature allows you to trigger very specific actions. For example: You come home and haven’t disarmed the alarm. Before the siren sounds, it might be a good idea to play a message reminding you to disarm the alarm, and if that isn’t done within 1 minute (a 1-minute delay before activation), the siren will sound.

This concept applies to various types of actions; its principle will be explained in detail for each one.

## Equipment

You can configure the Alarm devices from the Plugin => Security menu.

Once you've added an alarm, you'll have:

-   **Alarm device name**: the name of your alarm,
-   **Parent object**: specifies the parent object to which the device belongs,
-   **Category**: the category of the equipment (general security for an alarm),
-   **Activate**: turns your device active,
-   **Visible**: makes your equipment visible on the dashboard,
-   **Always On**: indicates that the alarm will be active at all times (for example, for a fire detection alarm),
-   **Visible arming**: allows you to choose whether or not to display the alarm arming command on the widget,
-   **Immediate status visible**: makes the alarm’s immediate status visible (see below for an explanation),
-   **Log Alarm Status and Condition**: Allows you to choose whether or not to log the alarm status and condition.
-   **Separate Zones**: Allows you to make zones independent of one another in terms of alerts. Normally, if one zone is in an alert state, the plugin will ignore the other zones. By separating the zones, it will repeat the actions for any other zones that go into an alert state.
-   **Automatic reset**: When the alarm is triggered, the entire system resets automatically to prevent subsequent triggers (normally, it does not reset until a scenario or human action is taken to do so)
-   **Do not perform immediate actions if the sensor has no delay**: instructs the alarm not to perform immediate actions if the sensor has no trigger delay; the alarm will therefore only perform the actions

> **Tip**
>
> For each action, you can specify the mode in which it should run, or in all modes

## Zones

Main section of the alarm system. This is where you configure the various zones and the actions (immediate and delayed per zone; note that it is also possible to configure them globally) to be taken in the event of a trigger. A zone can be volumetric (for daytime, for example), perimeter-based (for nighttime), or specific areas of the house (garage, bedroom, outbuildings, etc.).

A button in the upper right corner lets you add as many as you want.

> **Tip**
>
> You can edit the zone name by clicking on the zone name (next to the "Zone Name" label).

A zone consists of several elements: - trigger, - immediate action, - action.

## Trigger

A trigger is a binary command that, when set to 1, will trigger the alarm. You can invert the trigger so that a sensor reading of 0 triggers the alarm by setting "Invert" to YES. Once you’ve selected your trigger, you can specify an activation delay in minutes (the delay cannot be set to less than one minute). This delay allows, for example, if you activate the alarm before leaving your home, for the alarm not to go off for one minute (giving you time to exit). In another scenario, some motion detectors remain in triggered mode (value 1) for a certain period of time even if nothing is detected—for example, 4 minutes. It’s therefore a good idea to delay the activation of these sensors by 4 or 5 minutes so that the alarm doesn’t go off immediately after activation. Next is the trigger delay. Unlike the activation delay—which occurs only once when the alarm is activated—this delay is applied after each time a sensor is triggered. The sequence of events is as follows when a sensor is triggered (door opening, presence detection): if the activation delays have elapsed, the alarm will trigger the immediate actions but will wait until the trigger delay has ended before triggering the actions. Finally, there is the “invert” button, which allows you to invert the sensor’s trigger state (0 instead of 1).

There is also a **Hold** setting that allows you to specify a delay before the alarm is triggered. For example, if you have a smoke detector that sometimes triggers false alarms, you can set a delay of 2 seconds. When the alarm is triggered, Jeedom will wait 2 seconds and check to see if the smoke detector is still active; if it isn’t, it will not trigger the alarm.

Here’s a quick example to help you understand: for the first trigger (*\[Living Room\]\[Eye\]\[Presence\]*), I’ve set a 5-minute activation delay and a 1-minute trigger delay. This means that when I activate the alarm, for the first 5 minutes, the alarm won’t be triggered by this sensor. After this 5-minute delay, if the sensor detects movement, the alarm will wait 1 minute (giving me time to deactivate the alarm) before triggering the actions. If I had set immediate actions, they would have been triggered right away without waiting for the activation delay to end; the non-immediate actions would have taken place afterward (1 minute after the immediate actions).

### Immediate Action

As described above, these are actions that trigger immediately upon activation, without taking the trigger delay into account (though they do take the activation delay into account). Simply select the desired action command and then fill in the execution parameters accordingly.

> **Note**
>
> When multiple zones are triggered in succession, only the immediate actions of the first zone triggered are executed.

## Modes

The modes are fairly simple to configure; you just need to specify the active zones for each mode.

> **Tip**
>
> You can rename a mode by clicking on its name (next to the "Mode Name" label). Please note that when renaming a mode, you must update any scenarios or devices that use the old name to reflect the new one.

> **Note**
>
> When renaming a mode, you must click on the mode in question again in the alarm widget for the change to take full effect (otherwise, Jeedom will remain in the old mode)

> **Important**
>
> You must create at least one mode and assign zones to it; otherwise, your alarm will not work.

## Activation OK

This section allows you to define the actions to be taken when the alarm is triggered. Here again, you’ll find the “immediate” category, which represents the actions to be taken right after the alarm is armed, followed by the “activation” actions, which are executed after the trigger delays have elapsed.

In this example, I turn on a red light to indicate that the arming process has been successfully completed, and I turn it off once arming is complete (since normally there is no one left within the alarm’s perimeter; otherwise, it would trigger the alarm).

> **Important**
>
> OK activation actions do not take activation delays into account. If there is a delay in the activation of an open sensor, the activation actions will still be executed even if your port is open.

## KO Activation

These actions are executed if a sensor is triggered following the activation of the alarm or after the sensor activation delay if the sensor is in alert mode

Here, you can also add actions to be performed when a sensor resumes monitoring

## Triggering

Allows you to configure general actions to be performed when an alarm is triggered. You do not need to add any if you have already configured specific actions by zone.

## Deactivation OK

These actions are executed when the alarm is disarmed and has not been triggered. For example, you come home; opening the door triggers the alarm, but you have set a delay on the sensor and you disarm the alarm before the delay ends—the “OK” disarm actions will be executed. However, if you had disarmed the alarm after the delay had ended, this would not have been the case.

## Reset

This section allows you to define the actions to be taken when the alarm is triggered and then deactivated. Here, too, there are immediate and delayed actions. Here’s an example: You come home; the activation delays have passed, but opening the door triggers the alarm. If you disarm it (before the trigger delays have elapsed), then the immediate reset actions will be executed, but not the normal reset actions. If you disarm it after the trigger delays have elapsed, then both the immediate and normal reset actions will be executed.

## FAQ

>**What are the possible tags?**
>
> Possible tags are:
>
> - #mode#: name of the current mode
> - #alarm_trigger#: name of the command that triggered the alert
> - #zone#: Name of the zone associated with the command that triggered the alert

>**How do I reset a permanent alarm?**
>
>Just click on one of the alarm modes (even the one that's currently active).

>**Can we set the timeouts in seconds?**
>
>This is possible for the "Trigger Delay" (you must enter decimal numbers, e.g., 0.5 for 30 seconds) but not for the "Activation Delay" (do not enter decimal numbers for this setting).

>**I don't understand—my alarm isn't working**
>
>Check to make sure the alarm has an active mode
