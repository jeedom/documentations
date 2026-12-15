# Notification Manager Plugin

This plugin allows you to manage notifications (retry in case of an error, text generation, etc.).

# Plugin Configuration

After downloading the plugin, simply activate it—no further configuration is required.

# Device Setup

## Equipment

You can access the **Notification Manager** device settings from the Plugins → Communication menu. Here you will find the settings for your device:

- **Notifier Name**: name of the device.
- **Parent object**: Specifies the parent object to which the device belongs.
- **Activate**: Turns your device active.
- **Visible**: Makes your device visible on the dashboard.

## Command

This is where you can add notification commands. For each notification command, you can define the message-type commands to be used in order of priority.

![Notification Manager Overview](../images/notifmanager1.png)

Your options are:

- **Execution Test**: Allows you to add a test before the notification is executed. If the test is false, the plugin will do nothing; if it is true, it will execute the notifications in order of priority until it finds one that works. If the field is empty, the test is ignored.

> **NOTE**
>
> There's also a test for each command in the notification.

> **IMPORTANT**
>
> The plugin does not support renaming notification commands. If you want to change the name of a notification command, you'll need to go through all the scenarios and devices that use it to update them.


**Simple example**

*You can set a Slack command type first, followed by an SMS command type. If sending via Slack fails, it will send the message via SMS.*

**A more complex example**

*You can list a Slack type command and an SMS command first (in the same field, separated by ``&&``), then Mail. The plugin will first send the message via Slack and SMS; if neither of those works, it will send the notification via email.*

# Text generation

The plugin also offers a text generation feature so that messages aren't always identical. The system works the same way as for interactions:

- ``[Coucou|Salut] ca va ?`` will return either "*Hi, how are you?*" or "*Hello, how are you?*"

# Conditional text

It is also possible to insert conditional text in the form of ``{(test) ? vrai : faux}``.

> **IMPORTANT**
>
> You must put the test (the condition) in parentheses.

Here is an example of the morning weather forecast using conditional text and text generation:

``[Bonjour|Salut|Coucou] [j'espères que tu as bien dormi ?|bien dormi ?|ça va ?]. [Aujourd'hui il fera|Aujourd'hui le temps sera|La météo annonce] #[Maison][Météo][Condition]# [et la température sera de|avec] {(#[Maison][Météo][Température Max]# < 6) ? [oula il va faire froid|oula il caille]: } #[Maison][Météo][Température Max]# degrés.``

# FAQ

>**Does the plugin support Ask?**
>
>Yes, the plugin supports Ask.
