# IFTTT plugin

This plugin allows you to send an event to IFTTT.

# Plugin configuration

After downloading the plugin, all you need to do is activate it; it requires no further configuration.

![ifttt7](../images/ifttt7.PNG)

# Equipment configuration

You can configure IFTTT devices from the plugins menu:

![ifttt8](../images/ifttt8.PNG)

Here's what the IFTTT plugin page looks like (*with one device already added*):

![ifttt9](../images/ifttt9.PNG)

Once you click on one of them, you'll see:

![ifttt10](../images/ifttt10.PNG)

Here you'll find all the settings for your equipment:

-   **Device Name**: the name of your IFTTT device.
-   **Activate**: Turns your device active.
-   **Visible**: Makes it visible on the dashboard.
-   **Key**: IFTTT key, which you'll find in the Webhooks service settings (which replaces Channel Maker).

Below you will find the command settings:

-   **Name**: Name of the command.
-   **Type**: Command type.
-   **Event**: Name of the event configured in IFTTT.
-   **Value**: value to be sent to IFTTT. There are three possible distinctions depending on the subtype; you can use the following tags: ``#color#, #slider#, #message#, #title#``.
-   **Advanced Settings** *(small gear icons)*: displays the command’s advanced settings (logging method, widget, etc.).
-   **Test**: Allows you to test the command.
-   **Delete** *(minus sign)*: Deletes the command.

# Creating an IFTTT account

Create an account on IFTTT if you haven't already, by going to [IFTTT](https://ifttt.com) :

![ifttt1](../images/ifttt1.png)

Enter your email address and username, then click "Create":

![ifttt2](../images/ifttt2.PNG)

A short guide will explain the options available. Once you've finished reading it, click **Search** in the upper-right corner:

![ifttt3](../images/ifttt3.PNG)

Then, in the search field, type "webhooks" and click on "webhooks":

![ifttt4](../images/ifttt4.PNG)

Then, on **Connect**:

![ifttt5](../images/ifttt5.png)

On this page, you'll need to retrieve your key:

![ifttt6](../images/ifttt6.png)

Copy this key into the **Key** field for your device in Jeedom:

![ifttt11](../images/ifttt11.PNG)

# Creating Your First "Applet"

It couldn't be easier: in IFTTT, click **My applets**, then **New applet**:

![ifttt12](../images/ifttt12.png)

Then click **Create a Recipe**:

![ifttt13](../images/ifttt13.PNG)

Click **+this**:

![ifttt14](../images/ifttt14.png)

Then search for "Webhooks" and click on it:

![ifttt15](../images/ifttt15.png)

Click **Make a web request**:

![ifttt16](../images/ifttt16.png)

Give your "Event" a name. Please note that this name must match the name of the event in the Jeedom command, so be sure to remember it.
Confirm by clicking **Create trigger**:

![ifttt17](../images/ifttt17.png)

Then click **+that**:

![ifttt18](../images/ifttt18.png)

Then it’s up to you. For this example, I’m going to send a notification to my phone (you’ll need to have the IFTTT app installed on it first), so I’ll click on **Notifications**:

![ifttt19](../images/ifttt19.png)

Confirm by clicking **Send a notification** (may vary depending on the channel):

![ifttt20](../images/ifttt20.png)

Next, you need to write the notification message. Here are some possible tags (ingredients):

-   **EventName**: name of the event; in this case, "weather."
-   **Value1**: Value 1 sent to the channel; this is configured via the command in Jeedom.
-   **Value2**: Value 2 sent to the channel; this is configured via the command in Jeedom.
-   **Value3**: Value 3 sent to the channel; this is configured via the command in Jeedom.
-   **OccurredAt**: date of the occurrence.

Here's what it looks like (I want to receive notifications about the current weather at my home); confirm by clicking **Create Action**:

![ifttt21](../images/ifttt21.png)

Give your applet (recipe) a name and confirm by clicking **Create Recipe**:

![ifttt22](../images/ifttt22.PNG)

There you go—you've created your IFTTT "applet":

![ifttt23](../images/ifttt23.PNG)

All that's left is to create the command on the Jeedom side—it's pretty simple:

![ifttt24](../images/ifttt24.PNG)

Nothing special—you just need to enter the name of the IFTTT event in Jeedom and then set the values to be sent to IFTTT. In our example, the weather conditions in the ingredient ``value1``.

> **TIP**
>
> On the Jeedom side, if you send a command of the "message" type, for example, you can set the tag ``#message#`` in one or more "Value" fields. This way, in your scenario, the message's value will be sent to IFTTT. The same thing is possible with ``#title#``, ``#color#`` or ``#slider#``.

# Sending information from IFTTT to Jeedom

It’s also possible to do the opposite—that is, send information from IFTTT to Jeedom.
Here's how to, for example, send a notification when the phone enters a specific zone. The first thing to do is create a new applet:

![ifttt25](../images/ifttt25.png)

Then click on **+this**:

![ifttt26](../images/ifttt26.png)

Select **Location**:

![ifttt27](../images/ifttt27.png)

Choose your trigger (here I'll use "when entering a zone"):

![ifttt28](../images/ifttt28.png)

Select your zone, then click **Create Trigger**:

![ifttt29](../images/ifttt29.png)

Click **+that**:

![ifttt30](../images/ifttt30.png)

Search for "Webhooks" and click on it:

![ifttt31](../images/ifttt31.png)

Click **Make a web request**:

![ifttt32](../images/ifttt32.png)

On the Jeedom side, in your IFTTT setup, create an "info/other" command (or a binary command if you just want to know whether you're in the zone), like this:

![ifttt33](../images/ifttt33.PNG)

Very important: retrieve the command ID (here ``5369``).

Next, go back to IFTTT and, in your webhooks, enter the URL to be called. This is the trickiest step: finding your external access URL:

-   If you're using the Jeedom DNS, then it's: ``https://XXXXX.dns.jeedom.com/core/api/jeeApi.php?apikey=\#APIKEY\#&type=ifttt&id=\#IDCMD\#&value=\#VALEUR\#``.
Please note: if your address ends in /jeedom, be sure to add it before /core.
-   If you have your own DNS, then the URL is in the form ``http://\#VOTRE\_DNS\#/core/api/jeeApi.php?apikey=\#APIKEY\#&type=ifttt&id=\#IDCMD\#&value=\#VALEUR\#``.
Attention if you have an address in / jeedom you must remember to add it before the / core

Be sure to replace:

-   ``#APIKEY#`` : using your JEEDOM API key (located in Settings → System → Configuration → API).
-   ``#IDCMD#`` : using the ID of your previously created command.
-   ``#VALEUR#`` : by the value you want to assign to your command. Note that spaces must be replaced with %20 (and it’s best to avoid special characters—for example: ``Hors%20zone``).

Here's what it looks like:

![ifttt34](../images/ifttt34.png)

Be sure to set the method to "Get," then click **Create Action**.

Give your applet a title, then click **Create action**. And that's it—as soon as you enter the zone, Jeedom will be notified.

> **IMPORTANT**
>
> You also need to make a recipe for leaving the area, otherwise Jeedom does not
> will not be notified when leaving the zone.

> **NOTE**
>
> To retrieve the webhook URL on IFTTT, go to [here](https://ifttt.com/maker_webhooks) then click on "Documentation"
