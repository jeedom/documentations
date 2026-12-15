# DynDNS Plugin

This plugin allows you to update a dynamic DNS service (dyndns, noip, duckdns, etc.)

# Plugin Configuration

After downloading the plugin, all you need to do is activate it; no configuration is required at this stage.

![DynDNS](../images/dyndns.PNG)

# Device Setup

You can access the Dyndns device settings from the plugin menu:

![dyndns2](../images/dyndns2.PNG)

Here's what the Dyndns plugin page looks like (shown here with one device already added):

![dyndns3](../images/dyndns3.PNG)

Once you click on one of them, you'll see:

![dyndns4](../images/dyndns4.PNG)

Here you'll find all the settings for your equipment:

-   **DynDNS device name**: the name of your DynDNS device,
-   **Parent object**: specifies the parent object to which the device belongs,
-   **Category**: the device's categories (it may belong to multiple categories),
-   **Activate**: turns your device active,
-   **Visible**: makes your equipment visible on the dashboard,
-   **Service**: The name of the service used (dyndns.org, noip.com)
-   **Hostname**: Full DNS name to be updated (e.g., toto.ddns.net)
-   **Username**: username for the service in question
-   **Password**: password for the service in question
-   **Token**: token used for DuckDNS
-   **IPv6**: Your **Service** supports IPv6. Select whether you want to update your AAAA **Hostname** type entry.

Below is a list of commands:

-   **Name**: the name displayed on the dashboard,
-   **Display**: displays the data on the dashboard,
-   **Test**: allows you to test the command

> **Note**
>
> Jeedom will check the external IP address every 15 minutes; if it has changed, the DNS will be updated

> **Important**
>
> The plugin provides a command to force an update. Be careful not to overuse it, as you may be temporarily banned from the DNS service.

> **Note**
>
> If you use OVH, please note that the username is in the format mydomain.com-username, while the domain is actually in the format my-dynHost.mydomain.com

> **IPv6**
>
> You must have configured a AAAA type DNS record for your **Hostname** in your **Service**.
> Not all **Services** support or provide information for IPv6.
