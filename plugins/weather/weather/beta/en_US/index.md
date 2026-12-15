# Weather Plugin

The **Weather** plugin lets you retrieve weather data for one or more cities.

This data is refreshed every 30 minutes.

>**IMPORTANT**
>
>After configuring and activating the device, you must either manually refresh the data so that the plugin updates, or wait 30 minutes for the automatic update

# Setup

## Plugin Configuration

This plugin does not require any special configuration and simply needs to be activated after installation.

## Device Setup

Weather features are accessible from the **Plugins → Weather → Weather** menu.

>**INFORMATION**
>
>The **+ Add** button lets you add a new weather device.

When you click on a device, you'll be taken directly to its configuration page:

- **Device Name**: Name of the Weather device.
- **Parent Object**: Specifies the parent object to which the device belongs.
- **Category**: Allows you to select the category of the device.
- **Options**:
    - **Activate**: Turns the device active.
    - **Visible**: Makes the device visible.
    - **Full mobile display**: Checking this box displays all weather information on mobile devices.
    - **Mode image**: Check the box to display images instead of icons on the widget.

Next, you'll need to enter the GPS coordinates of the location for which you want to retrieve weather information:

- **Latitude**: The latitude of the location for which you want to retrieve the weather *(in the format XX.XXXXXXX)*.
- **Longitude**: Longitude of the location for which you want to retrieve the weather *(in the format XX.XXXXXXX)*.

When you click the **Commands** tab, you’ll see a list of all available commands, as well as the option to log numerical values.


## Weather forecast

You'll find [here](https://www.weatherapi.com/docs/weather_conditions.json) the meaning of different weather codes
