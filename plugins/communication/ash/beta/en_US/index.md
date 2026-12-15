# Alexa Smart Home Plugin

To automatically send status changes to Alexa, see
[Automatic Sending of Reports](state-reporting.md).

This plugin connects your Jeedom to Alexa

It can operate through a cloud service provided by Jeedom.

> **Important**
>
> The plugin requires a subscription to voice services. You can manage your subscription [here](https://www.jeedom.com/market/index.php?v=d&p=profils#services)

> **Important**
>
> AMAZON requires that your Jeedom be accessible via HTTPS (the plugin does not work over HTTP) with a valid certificate (so no self-signed certificates)
>
> With the Power or Ultimate Service Packs, your Jeedom is accessible via HTTPS.
> If you have a Community Service Pack, you must install an SSL certificate issued by a certificate authority (e.g., Let's Encrypt, etc.) yourself.

> **Important**
>
> The plugin does not support devices with dual functions (such as certain Fibaro Z-Wave modules with two outputs). You must use two virtual devices to split it up.

# Setting up the connection to Alexa

> **IMPORTANT**
>
> It is important to follow these steps in the order listed!!!

## Market Setup

After installing the plugin, simply go to the plugin's settings section and click "Submit configuration to the market."

## Alexa Setup

Once the service is fully active, you'll need to use the Alexa app or the [website](https://alexa.amazon.fr/spa/index.html) Go to the "Skills" section, search for the Jeedom skill, and activate it. You'll then be asked for your login credentials; make sure to enter the ones from the Market (be careful to use your Market credentials, not your Jeedom credentials).

> **IMPORTANT**
>
> If you see an error message indicating that your password or username is incorrect, you should:
> - Check that Amazon Alexa is active on the Marketplace
> - If that's the case, are you sure your login credentials are correct (please note that they are case-sensitive)?
> - If so, change your password in the Market and in the voice assistant service settings (Market > Profiles > My Services tab), then save your changes.

> **IMPORTANT**
>
>Any configuration changes to devices sent to Alexa (adding a device, removing a device, changing the generic command type) require you to go to Plugin -> Communication -> Alexa, save the changes, and then perform a rediscovery in the Alexa app.

## Plugin Configuration

The plugin allows you to send devices or scenes to Alexa. You must specify which devices or scenes to send to Alexa.
On your Jeedom, go to Plugin -> Communication -> Alexa.

The tab that loads by default is for devices to be transmitted: In this section, you must select the devices to be transmitted to Alexa as well as the device type (a category for Alexa). This type is different from the generic Jeedom types that apply to commands. For more details on Alexa categories (see [here](https://developer.amazon.com/fr-FR/docs/alexa/device-apis/alexa-discovery.html#display-categories))

> **IMPORTANT**
>
> The plugin relies on Jeedom's generic commands to control your home automation system. It is therefore very important to configure these correctly. You can see [here](https://doc.jeedom.com/en_US/core/4.2/types) explanations about generic types

> **IMPORTANT**
>
> You need at least two modes; otherwise, Amazon will refuse the setup and nothing will sync.

You can also create scenes in the "Scenes" tab, with entry and exit actions.

> **IMPORTANT**
>
> If you don't send any devices (no "OK" in the device list on the Alexa plugin), Amazon considers this an error and reverts to the last known configuration. So if you clear everything and don't send any devices, Amazon will revert to the last known configuration and restore everything.

# FAQ

>**I read that the plugin requires a subscription. Why is that?**
>
> It’s pretty simple: Jeedom is a non-cloud solution (meaning everything is hosted on your end—there’s no server on our end for your Jeedom), but Alexa can only send requests to a single server per skill. So we had to set up a server that receives all requests from Alexa and forwards them to your Jeedom. Unfortunately, this server (in addition to development and maintenance costs) incurs a hosting fee on our end. That’s why there will be a subscription for the “Voice Assistant” service, which will cover both Amazon and Google (don’t worry about the price—it will be minimal; the goal is simply to offset the cost of the server).

>**To open/close the shutters, do I need to say "on" or "off"?**
>
> That's normal—Alexa doesn't support devices of the opening and closing type (for security reasons), so you have to make her think it's a light. However, thanks to routines, you can say "open" or "close."

>**Alexa tells me "the device isn't responding" even though the action was completed successfully**
>
> Check your generic types—Alexa ABSOLUTELY requires a status response; otherwise, it will tell you that the device isn't responding. Also, be mindful of the time it takes to perform the action—if it takes too long, you'll get the message that the device isn't responding.

>**I get an error when pairing (but it's not a username or password issue)**
>
>If you encounter an error while pairing with Jeedom, it’s likely because you didn’t add or register any devices before attempting the pairing. To fix this, go to Plugins -> Communication -> Alexa, then check at least one device to transmit and click Save (make sure the device status is OK; if it’s NOK, click on the NOK to see why, or check the generic device types in Jeedom). Then try pairing again.

>**I'm getting "NOK" errors when adding devices**
>
>Just click on the NOK, and a window will tell you the generic types of commands the equipment needs to work. You can see [here](https://doc.jeedom.com/en_US/concept/generic_type) documentation on generic types

>**The device/scene I added doesn't appear in the Alexa app**
>
> You'll need:
> - Deleted all my connected devices (green OK) from the Alexa plugin
> - back up properly
> - “Forgot” all my Jeedom devices visible in the Smart Home section of Alexa.amazon.com (or the app)
> - In Plugins -> Plugin Management, then Alexa, click "Submit configuration to the Marketplace"
> - Trigger a detection via Alexa
> - return the equipment
> - Resend a detection request via Alexa
