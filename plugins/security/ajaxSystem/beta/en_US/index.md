# Ajax System

## Setup

>**IMPORTANT**
>

To receive real-time updates, it is ABSOLUTELY NECESSARY that your Jeedom be accessible from outside your network (using the external access URL) via HTTPS with a valid certificate

Configuring the plugin is very simple and involves two steps:

- Setting up the connection between your Jeedom and your alarm system,
- Added an email notification feature for event reporting.

>**IMPORTANT**
>
>An important point: Ajax does not send a general alert when an alarm is triggered, but instead reports the status of the sensor that triggered the alarm (event command).

## Compatibility

You can find [here](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=ajaxSystem) The list of modules compatible with the plugin.

### Link Configuration

To set up the connection between your Jeedom and your Ajax alarm system, go to "Plugins" -> "Plugin Management" -> "Ajax System," then click "Connect." Enter your Ajax login credentials and click "Validate."

>**IMPORTANT**
>
>If you have a business account, you must not use it here; you must use a standard user account.

>**NOTE**
>
> Jeedom does not store your Ajax credentials at all: the password is never transmitted in plain text (only its SHA-256 hash is sent, as required by Ajax), and the credentials are used only for the first request to Ajax to obtain the access token and refresh token. The refresh token is used to retrieve a new access token, which is valid for only a few hours.

>**NOTE**
>
> Once the connection is established, all requests go through our Jeedom cloud, but at no point does the cloud store your access token; therefore, it is not possible to control your alarm using only the Jeedom cloud. Any action on the alarm requires the combination of your Jeedom access token and a key known only to our cloud.

### Two-factor authentication (2FA)

If two-factor authentication is enabled on your Ajax account, you’ll also need to enter the 6-digit code displayed by your authentication app (Google Authenticator, Authy, etc.) in the **2FA Code** field on the login screen. Enter it last: it changes every 30 seconds.

The code is used only once, when you log in. It is not stored: Jeedom then operates using the refresh token provided by Ajax. You’ll only need to enter a new code if you need to reconnect the plugin.

### Connection duration

Ajax limits the duration of each connection, starting from the moment you click "Log In":

- **without two-factor authentication: 7 days**,
- **with two-factor authentication (2FA code entered upon login): 1 year**.

Jeedom does not store your Ajax password and therefore cannot reconnect on its own. When the session expires, a message appears in the Jeedom message center: simply click "Log In" again in the plugin settings. We therefore recommend enabling two-factor authentication on the Ajax account used by Jeedom.

>**TIP**
>
>You can also create a dedicated Jeedom user in the Ajax app (a simple user account with permissions limited to what is strictly necessary) and use it to connect the plugin. This way, you keep your main account separate from Jeedom.

>**IMPORTANT**
>
>After several failed login attempts, Ajax temporarily locks the account. In this case, please wait a few minutes before trying again.

### Configuring Event Reporting

From the Ajax app, you need to:

- Go to the hub, then
- In Settings (the small gear icon in the upper right corner), go to User and
- Add the user there: `ajax@jeedom.com`.

>**NOTE**
>
>The invitation is still pending and will remain so; that's normal.

## Equipment

Once you've configured it under "Plugin" -> "Plugin Management" -> "Ajax System," simply click "Sync." Jeedom will automatically create all Ajax devices linked to your Ajax account.

Synchronization runs in the background: the page reloads when it’s finished. The Jeedom cloud limits the number of requests per minute; on a large installation, synchronization may reach this limit. It then waits 60 seconds before continuing and may therefore take a few minutes. If you leave the page, it continues, and any errors will appear in the message center and the log `ajaxSystem`.

### Motion detector

One small detail about the motion detector: it does not continuously report motion detection. In fact, it only reports it when the alarm is active and via the Event command.

### Open-door sensor

No worries—you'll have real-time status updates on whether windows and doors are open or closed.
