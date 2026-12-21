# Enphase Envoy

The plugin reads photovoltaic measurements from the Enphase Envoy or IQ Gateway's local network. The available information depends on the microinverters, current clamps, and batteries installed.

## Setup

1. In the plugin settings, enter the gateway's local IP address. Reserve this address on your router to prevent it from changing.
2. Select the connection mode that corresponds to the **gateway firmware**.
3. Save the configuration, then open the plugin and click **Synchronization**. Jeedom creates the **Global** device and the detected individual devices.

### Starting with V7, including V8

The gateway uses a JWT token for local HTTPS communications. Two modes are available.

- **Automatic Renewal** — Enter your Enphase username, account password, and gateway serial number. During the initial setup, leave the **JWT Token** field blank. Jeedom will contact the Enphase servers to obtain or renew the token.
- **Manual token** — On the [Enphase portal](https://entrez.enphaseenergy.com/), log in and generate a token for the relevant gateway. Copy only the token into **JWT Token**. Leave the three Enphase fields blank. When the token expires, replace it and then save the configuration.

If the gateway denies access (error 401), Jeedom first attempts to reestablish the local session using the existing token. If the token is rejected, automatic renewal requires all three Enphase fields and an Internet connection. If the account is rejected or additional authentication is required, use a manual token. Keep the token, cookies, and credentials confidential.

### Before Version 7

Enter the gateway's local username (default `envoy`) and its local password (by default, the last six characters of the serial number). Leave the fields reserved for versions V7 and later blank.

## Global Equipment

Jeedom queries the gateway every minute. Instantaneous power is expressed in watts (W), and energy in watt-hours (Wh).

| Measurement | Commands available depending on the installation |
| --- | --- |
| Solar Production | Instantaneous power, energy for the day, the last seven days, and since commissioning |
| Total household energy consumption | Instantaneous power and energy consumption over the same periods |
| Net consumption | Power and energy, taking into account exchanges with the grid. A negative value indicates a surplus fed into the grid |
| Import and export | Energy withdrawn and energy injected since midnight |
| Micro-inverters | Number of active micro-inverters |
| Batteries | Number, status, power, and charge level (%) |

### Energy usage for today and the past seven days

Certain firmware versions, notably D8.3.5528 and D8.3.6022, may display the cumulative total since commissioning instead of the energy consumption for the current day and the past seven days. This anomaly may occur even as power levels continue to fluctuate.

The plugin maintains consistent values. When it detects an anomaly, it prioritizes the difference between readings from the same physical meter. Otherwise, it uses the historical totals stored by Jeedom. Reference values are taken at midnight in Jeedom’s time zone. The last seven days include the current day and the six preceding days.

For example, if cumulative generation totals 15,622,358 Wh at noon and 15,620,358 Wh at midnight, the day’s generation is 2,000 Wh.

- Retain the historical data for **Production since the beginning**, **Total consumption since the beginning**, and **Net consumption since the beginning** for at least seven days. Smoothing the historical data may reduce the accuracy of the calculations.
- After an initial setup, a prolonged power outage, or a reset, a reading may be missing. In this case, Jeedom retains the last known value for the relevant command. Check the date it was collected. The next daily reading is taken around midnight. It can take up to seven days for all readings to be available.
- When separate network indices are available along with their references, the plugin can directly measure the day’s imports and exports. Otherwise, it estimates them based on net power. Any interruption in data collection lasting more than five minutes is excluded from this estimate.

**After the update**, existing commands retain their identifiers. Scenarios, virtual commands, and dashboards remain linked to the same commands. Any previous incorrect values already saved in Jeedom or another plugin are not modified.

## Individual devices

The power and maximum power of the microinverters are updated every minute. The inventory is queried every 30 minutes for production, communication, and provisioning statuses. For compatible batteries, it also provides the charge level and the maximum cell temperature in °C.

## Diagnostics

- **No action required** — Check the IP address, local access via Jeedom, and the connection mode. Run a synchronization if the devices haven't been created yet.
- **Only production data is reported** — Check that the consumption clamps are present and activated on the gateway. An installation without these components cannot calculate the home's energy consumption.
- **Energy readings appear inconsistent** — Compare the cumulative totals and their historical data around midnight. Check Jeedom’s time zone and the date the commands were collected. When reporting an issue, include the firmware version, model, type of measurement (total or net consumption), and whether batteries are present. Hide serial numbers and login information in the log excerpts.
