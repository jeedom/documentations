# Enphase Envoy Changelog

- Corrects energy readings for the current day and the past seven days when the gateway returns inconsistent cumulative totals, particularly with D8.3 firmware.
- Correction of the seven-day net consumption and the calculation of imports and exports between two meter readings.
- Restore the local session before renewing the Enphase token and remove authentication data from the debug logs.
- Update to the configuration and documentation for gateways V7 and later.
- Support for custom device images (Jeedom 4.5)
- Management of the session cookie for gateways that require it.

# 25/08/2024

- Documentation Update
- Improvements to token renewal

# 08/01/2024

- Preparing for Jeedom 4.4

# 12/07/2023

- Improved error handling with firmware v7
- Added an automatic token retrieval system for v7 firmware

# 07/07/2023

- Added compatibility with V7 firmware

>**IMPORTANT**
  > You'll need to restart synchronization from the plugin page; otherwise, you'll get errors and nothing will work

# 05/05/2020

- Changing the timeout to 10 seconds

# 26/04/2020

- Initial version
