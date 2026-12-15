# Plugin Networks

This plugin allows you to ping or perform a wake-on-LAN on a network device.

# Plugin Configuration

After downloading the plugin, simply activate it and install the dependencies; no configuration is required at this stage.

# Device Setup

You can access the Networks device settings from the plugin menu:

![networks2](../images/networks2.PNG)

Here you'll find all the settings for your equipment:

- **Device Name**: Name of your Networks device,
- **Parent object**: specifies the parent object to which the device belongs,
- **Category**: the device's categories (it may belong to multiple categories),
- **Activate**: turns your device active,
- **Visible**: makes your devices visible on the Dashboard,
- **IP Address**: the IP address to ping,
- **MAC Address (WOL)**: MAC address for Wake-on-LAN,
- **IP Broadcast (WOL)**: The network's broadcast IP address for     sending the Wake-on-LAN signal,
- **Ping Method**: Select a ping method: *IP* (standard), *ARP* (recommended for smartphones and devices that go to sleep), *PORT* (to test if a port is open)
- **Timeout**: The timeout for a request, in seconds. Note that this does not mean the request will necessarily wait until the timeout expires; if a negative response is received before the timeout expires, it is still considered a valid response.
- **Maximum number of retries in case of failure**: The maximum number of retries in case of failure, between 1 and 10. If the operation is successful, the plugin stops immediately.
- **TTL**: Only if the *IP* method is used. Time-to-live; possible values are:
  - 0: same host
  - 1: Same subnets
  - 32: same site
  - 64: same region
  - 128: same continent
  - 256: no limit
If you encounter an "Time to live exceeded" type error, you need to increase this value. If left blank, the parameter defaults to 255. Note that in certain configurations (such as Docker), 255 is not allowed, so you must decrease this value.
- **Port**: The port to ping if you are in "ping a specific port" mode (example: 8080 for 192.168.0.12:8080),
- **Automatic refresh (cron)**: cron job defining the ping frequency,

> **Note**
>
> Jeedom will check the IP ping every minute (by default).

> **Important**
>
> If you do not enter the MAC address and broadcast address, you will not be able to use the wake-on-LAN command.

> **Note**
>
> The MAC address must be in the following format: 5E:FF:56:A2:AF:15
