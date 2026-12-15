# Enphase Envoy Plugin

Plugin for retrieving photovoltaic data from Envoy gateways

# Setup

## Prior to firmware v7

To configure the plugin, you must enter the following information:

- IP address of the gateway
- Transmitter password (if it hasn't been changed, it's the last 6 characters of the serial number.)

Next, when you click the "Synchronize" button, all devices will be automatically added.

# V7 firmware

If you're running firmware v7, you can either retrieve the token yourself by going to [the](https://entrez.enphaseenergy.com/), log in, then click "Create access token" and copy the JWT code into the Jeedom plugin settings (Please note that we do not currently know whether this code is valid indefinitely or only for a few months). **OR** enter your Enphase username in "[v7] Username," your password in "[v7] Password," and finally your gateway's serial number in "[v7] Envy serial number." With this information, Jeedom will automatically retrieve the token as needed.

# Feedback

The plugin allows you to report the following information (if you have an Envoy-s Metered):

- General (updated every minute)
    - Number of micro-inverters
    - Number of batteries
    - Battery status (charging/discharging/idle)
    - Battery charge percentage
    - Battery output (in W)
    - Instantaneous power output (in W)
    - Daily Production (in Wh)
    - Production over the last 7 days (in Wh)
    - Production since commissioning (in Wh)
    - Total instantaneous power (in W)
    - Daily Energy Consumption (in Wh)
    - Energy consumption over the last 7 days (in Wh)
    - Energy consumption since commissioning (in Wh)
    - Instantaneous net power (in W)
    - Net daily energy consumption (in Wh)
    - Net consumption over the last 7 days (in Wh)
    - Net energy consumption since commissioning (in Wh)
- For each micro-inverter (updated every 5 minutes)
    - Provisioned (Yes/No)
    - Communication (Yes/No)
    - Production (Yes/No)
    - Power (in W)
    - Max Power (in W)
- For each battery (updated every 5 minutes)
    - Provisioned (Yes/No)
    - Communication (Yes/No)
    - Production (Yes/No)
    - Power (in W)
    - Max Power (in W)
    - % load
    - Maximum temperature (in °C)
