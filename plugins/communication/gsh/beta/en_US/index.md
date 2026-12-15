# Google Smart Home Plugin

This plugin allows you to:

- Use Google's native implementation for managing connected objects

It can operate in two ways:

- Standalone: You create the apps in Google's developer mode and then connect your Jeedom to the Google service
- Cloud: via a cloud service provided by Jeedom

> **Important**
>
> Cloud mode requires a subscription to voice services (3 months free with the purchase of the plugin). You can manage your subscription [here](https://market.jeedom.com/index.php?v=d&p=profils#services)

> **Important**
>
> GOOGLE requires that your Jeedom be accessible via HTTPS (the plugin does not work over HTTP) with a valid certificate (so no self-signed certificates)
>
> With the Power or Ultimate Service Packs, your Jeedom is accessible via HTTPS.
> If you have a Community Service Pack, you must install an SSL certificate issued by a certificate authority (e.g., Let's Encrypt) yourself.

> **Important**
>
> The plugin does not support devices with dual functions (2 outputs, such as certain Fibaro Z-Wave modules). You must use two virtual devices to split it up.

# Cloud mode

> **IMPORTANT**
>
> It is important to follow these steps in the order listed!!!

> **IMPORTANT**
>
> If you see an error message stating that your password or username is incorrect, you should:
> - Check that Google Home is active on the app store
> - If that's the case, are you sure your login credentials are correct (please note that they are case-sensitive)?
> - If so, change your password in the Market and in the voice assistant service settings (Market profile page, "My Services" tab), then save your changes.

After installing the plugin, simply go to the plugin settings, select Cloud mode, and then click "Send" (this will send the login information to the plugin's API on the app store).

Next, in Jeedom under Communication/Google Smart Home, click Save to submit your initial configuration. You must have at least one device marked as OK (otherwise, when connecting to Google Home <-> Jeedom (you'll get an error)

Next, in the Google Home app, go to the first tab and click Add (the +):

![gsh](../images/gsh29.png)

Then configure a device:

![gsh](../images/gsh30.png)

On "Works with Google":

![gsh](../images/gsh31.png)

Next, in the list, use the search button (magnifying glass in the upper right corner) to search for "Jeedom Smarthome" and click on it:

![gsh](../images/gsh32.png)

Enter your Market credentials (yes, your Market credentials, not your Jeedom credentials).

![gsh](../images/gsh6.png)

Under Plugins -> Communication -> Google Smart Home, you can configure your various devices (see the "Plugin Configuration" section)

>**NOTE**
>
>To switch from standalone mode to cloud mode, you must:
>- In the plugin, switch to the cloud and then save
>- wait 24 hours
>- In the Google Home app, you need to unlink testsmarthome (your standalone app)
>- In Communication/Google Smart Home, click "Save" to submit your initial configuration
>- Link Jeedom Smarthome to Google Home


> **IMPORTANT**
>
>Any configuration changes to devices connected to Google Home (adding a device, removing a device, changing the generic command type) require you to go to Plugin -> Communication -> Google Smart Home and then save the changes.

# Standalone mode

> **IMPORTANT**
>
> Since Google changes the interface (very) often, we don't have the staff to redo all the screenshots every time. As a result, there may be significant differences between the screenshots and the actual interface.

> **IMPORTANT**
>
> If you used cloud mode, do NOT skip this section!!! Go directly to the "Plugin Configuration" chapter.

> **IMPORTANT**
>
> Standalone mode is a "scam" because it forces you to create an app on Google in developer mode, which only allows synchronization for 3 days after activating test mode. So whenever you add or modify devices, you have to reactivate test mode every 3 days to be able to sync. Note that this applies only to configuration changes; if you do not add or modify any devices, there is nothing you need to do—the app will work without any time limit.

> **IMPORTANT**
>
> Since this is a Google-developed app, Google may disable, remove, or change the rules at any time. In such cases, Jeedom cannot be held liable for any malfunctions.

> **IMPORTANT**
>
> For the app(s) to work, your Jeedom must be configured for HTTPS with a valid certificate (if you have a service pack, the DNS access feature is there for this purpose).

As a reminder, the plugin allows you to:

- Use Google's native implementation for managing connected objects
- Using Jeedom interactions with "Talk to..."

So there are two Google-side apps: one for the Google Smart Home portion and one for the interaction portion (you can, of course, use just one of the two)

## Google Smart Home app

Come on [here](https://console.actions.google.com) then click "Add/import project"

![gsh](../images/gsh7.png)

Give the project a name, change the default language and region, and confirm:

![gsh](../images/gsh8.png)

Select "Home control":

![gsh](../images/gsh9.png)

Click on "Smarthome":

![gsh](../images/gsh10.png)

Click "Name your Smart Home action":

![gsh](../images/gsh11.png)

Enter "test smarthome" and confirm (Save button in the upper right corner):

![gsh](../images/gsh12.png)

Next, on the left, click "Actions":

![gsh](../images/gsh13.png)

Then "Add your first action":

![gsh](../images/gsh14.png)

You'll need to enter the Jeedom fulfillment URL here. It's very easy to find: in Jeedom, go to the plugin management page, make sure to select "Standalone" mode (and save your changes while you're at it), and the URL is the one labeled "Fulfillment URL."

![gsh](../images/gsh15.png)

Next, go to "Account linking" (left-hand menu):

![gsh](../images/gsh13.png)

Select "No, I only want to allow account creation on my website" and click "Next":

![gsh](../images/gsh16.png)


Select "OAuth," then "Authorization code," and click "Next":

![gsh](../images/gsh17.png)

Next, fill in the 4 fields according to the plugin's configuration page, then click "Next":

![gsh](../images/gsh18.png)

> **NOTE**
>
> The fields are:
> - Client ID first
> - and then the secret client
> - then "Authorization URL" (be sure to use the one from the "Smarthome" section)
> - then "Token URL" (be sure to select the one from the "Smarthome" section)

There's nothing to do here—just click "Next":

![gsh](../images/gsh19.png)

Type "Toto" and then click "Save":

![gsh](../images/gsh20.png)

Now you need to configure the Homegraph API key. To do so, go to [here](https://console.developers.google.com/apis/dashboard), then click "Library" on the right:

![gsh](../images/gsh21.png)

> **NOTE**
>
> If you don't have a project, you'll need to create one

And search for "Homegraph":

![gsh](../images/gsh22.png)

Click on homegraphapi, then enable the API and click on Manage:

![gsh](../images/gsh23.png)

Click on the username on the left:

![gsh](../images/gsh24.png)

Then, under "API and Service Credentials":

![gsh](../images/gsh25.png)

Click "Create credentials," then "API key":

![gsh](../images/gsh26.png)

Copy the generated API key and paste it into the "Google Homegraph API" field on the Google Smart Home plugin management page.

Last step: enter the project ID into Jeedom to manage the connection. Let's go! [here](https://console.actions.google.com) then click on your project. Copy the URL in the format "https://console.actions.google.com/u/0/project/monprojet-31023/overview", The project ID is located between "project/" and "/overview"; in this example, it is "myproject-31023." Copy this ID to the "Smarthome Project ID" field on the Google Smarthome plugin management page.

Now you can click "Action" on the left:

![gsh](../images/gsh27.png)

Then, during testing:

![gsh](../images/gsh28.png)

Next, on an **Android** smartphone (it does not work on an iPhone), you need to log in to your Jeedom account using its **external URL**. Next, open the Home app, tap “Configure or Add,” then “Configure a Device,” and finally tap “Works with Google.” From there, add the service you created earlier (it starts with [test]).

## JWT configuration

JWT automatically reports any changes in a device’s status to Google, which means you’ll get status updates faster when you ask Google Home or use the Google Home app. While it’s not required to set this up, if you check the “Report status” box, you must enable this feature for it to work.

To set it up, you need to

* go [here](https://console.developers.google.com/iam-admin/serviceaccounts), if Google asks you to, select the project (the one you just created above).
* Click "Create a Service Account"
  * Give it a name (you can choose whatever you want, but avoid )
  * Copy the email generated just below and paste it into the plugin's configuration on Jeedom (fields: Client Email (JWT))
  * Click "Create"
  * Click "Continue" without making any changes
  * Click "Create a key"
    * Leave JSON as is and click OK
  * Click OK
  * Open the downloaded file and copy the 'private_key' section (starting with "-----BEGIN PRIVATE KEY-----", inclusive, and ending with "-----END PRIVATE KEY-----\n", inclusive, excluding the quotes) into the plugin's configuration on Jeedom (fields: Private Key (JWT))

# Plugin Configuration

On your Jeedom, go to Plugins -> Communication -> Google Smart Home, and in the "Devices" section, select the devices you want to send data to Google, as well as the device type.

![gsh](../images/gsh2.png)

> **IMPORTANT**
>
> The plugin relies on Jeedom's generic commands to control your home automation system. It is therefore very important to configure these correctly. You can see [here](https://doc.jeedom.com/en_US/core/4.4/types) documentation on generic types

> **NOTE**
>
> For the "camera" type, you must configure the stream URL (we have only tested RTSP) for it to work.
> Please note that camera support is currently in beta and consumes a lot of resources

## Equipment

On the devices, you can configure:

* Options:
  * Forward: Send the device to Google Home so it can control it (note: the generic device type profiles must be configured correctly)
  * Report status: Send any status change information directly to Google (this prevents Google Home from querying Jeedom when requesting information). See the "JWT Configuration" section
  * Challenge [None, Code]: If in code mode, Google will ask you for a code (the one shown just below) for each action performed on the device
* Status: Indicates whether the transmission is OK; if it is NOK, the issue stems from the generic types. If you click on NOK, you can view information about the required generic types.
* Type: indicates the type of equipment
* Nickname: the device's nickname; if left blank, the device's name is used instead
* Action:
  * Allows for advanced configuration of Google Home devices (depending on the type used)
  * Advanced device configuration, which allows you to access advanced command settings and thus modify generic types
  * Allows you to go directly to the device's configuration page

### Type

The types of devices are important because they allow Google to respond based on the phrases you say.

> **IMPORTANT**
>
> Jeedom supports "beta" types that haven't been documented by Google yet, so they may or may not work depending on Google's updates

> **IMPORTANT**
>
> The thermostat type is fully supported only through equipment provided by the thermostat plugin; otherwise, mode management may not work
>
> To manage the mode on a thermostat, you need to:
> - An "other" type of information that takes the values "heat," "cool," "off," or "eco" and is assigned the generic type: Thermostat Mode
> - Actions that implement mode changes and assign them the "generic" type: Thermostat Mode
> - You must also link the action to the corresponding mode in the device settings within the gsh plugin (under "TemperatureSetting Configuration").

## Scenario

You can also create scenes in the "Scenarios" tab, with entry and exit actions.

![gsh](../images/gsh3.png)

> **NOTE**
>
> To start a scenario, simply say "Active #scenario name#" or "Deactivate #scenario name#"

> **NOTE**
>
> When backing up, Jeedom will automatically prompt you to sync with Google. Note: In standalone mode, if you encounter an error (type "Requested entity was not found"), try running the app test again ([here](https://console.actions.google.com)), then click the connection button again on the plugin's configuration page. Also check the configuration (especially the OAuth section) of your Google app (sometimes Google clears the fields).

All you have to do now is assign the devices to rooms in the Google Home app

# FAQ

>**I can't seem to set up the connection in cloud mode.**
>
> You must verify that:
> - You are indeed on HTTPS (if you have a service pack, use the Jeedom DNS servers—they are secure by default)
> - Make sure you've enabled Google Assistant in the Play Store (go to the "Profiles" page, select the "My Services" tab, then go to "Settings" under "Voice Assistants").
> - You have successfully subscribed to the voice services plan, and your subscription is still valid (required as of June 1, 2019). You can check this on your profile page in the Market, under the "My Services" tab.
> - Go to Plugins -> Communication -> Google Smart Home, select "Transmit" for the devices, set the type correctly, and then save.
> - How to Use Your Market Login Credentials Correctly
> - If you're using a Let's Encrypt certificate, don't forget to include the root certificate and the intermediate certificate in the certificate chain.
> - No "OK" module (you must have one; otherwise, Google won't create the link)
> - If you’re on your own domain, you might run into issues with resolving the domain name to an IP address—I have no idea why. On the Jeedom side, the DNS servers are the ones provided by default by OVH (we don’t have control over them anyway). I’ve even had cases where users had their DNS hosted by OVH, yet we still couldn’t resolve it on our machines…
> - Problem with the phone: on certain brands, the browser is either out of date or not set to Chrome by default, and that causes issues when trying to connect.
> - If you're still having trouble, try sending only one module of a type, such as a light module.


>**What commands are available?**
>
>Voice commands (as well as responses) are handled exclusively by Google; here's the [documentation](https://support.google.com/googlehome/answer/7073578?hl=fr)

>**The wizard is asking me to assign rooms, but I don't know which equipment corresponds to which room.**
>
>Yes, the assistant doesn't display the device's actual name, just its nickname. So you'll need to exit the assistant and return to the home control homepage. There, when you click on the device, you'll see its name, and you can then assign it to a room.

>**Why do you need to assign rooms to each device?**
>
>Since Google doesn't allow this via the API, you absolutely must do it manually.

>**I'm getting the error message "OpenSSL unable to sign data"**
>
>You must have checked the "Push status" box (in the advanced settings, the green button with the gear icon) without configuring the JWT.

>**I get the error message "Cant find resource 404" when saving**
>
>So don't worry, everything is saved just fine; it's just that automatic synchronization hasn't happened yet. To do this, say "Synchronize my devices" to your assistant. To try to fix this issue:
> Go to the next page [here](https://console.cloud.google.com/cloud-resource-manager). On this page, you'll see a list of all projects, including those not visible on the Google Actions page. Delete all unused projects.
> Then go through the tutorial again starting with the step on configuring the Homegraph API key (activation, key generation, then unlink Jeedom from your Google account and link it again)


>**If you encounter a link error or are unable to update a setting, check your cloud mode connection**
>
>In Jeedom, you need to add devices in the plugin, save the changes, and then re-pair Jeedom Smarthome in the Google Home app. Note that there are also issues with the Google Home app—you may need to clear its cache for the connection to work.

>**I'm getting the error "It appears that Jeedom Smart Home is currently unavailable" or "Sorry, I can't connect to Jeedom Smart Home."**
>
>Try unpairing and then pairing the Google Smart Home app again. Make sure to use the official app and not a [TEST] app if you’ve used standalone mode before. If the problem persists, check (especially within a scene) that the execution time remains under 2 seconds (the maximum allowed by Google).

>**When adding devices, I'm getting "NOK" errors**
>
>Just click on the NOK, and a window will tell you the generic types of commands the equipment needs to work. You can see [here](https://doc.jeedom.com/en_US/concept/generic_type) documentation on generic types

>**The speed control on a fan isn't working**
>
>After analysis, Google does not send a command when a speed-related action is taken. We must therefore wait for Google to correct this.

>**I'm getting a 404 error when trying to link to Google Home**
>
>This is a bug in the Google Home app. To fix it, you can try clearing the Google Home app's cache, or when logging in, you can try asking it to open the login page in your browser instead of using the Google Home app.
