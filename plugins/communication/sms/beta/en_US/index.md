# SMS Plugin

The SMS plugin allows you to communicate with Jeedom via text messages. It also allows Jeedom to send you a text message in the event of an alert (alarm plugin, scenario, etc.).

> **IMPORTANT**
>
> To interact with Jeedom, you must have configured interactions.

# Plugin Configuration

After downloading the plugin, simply activate it and configure the port. Once you save the settings, the daemon should start.
The plugin is already configured by default, so you don't need to do anything else. However, you can change this configuration; here are the details:

- **SMS Port**: the USB port to which your GSM dongle is connected (for example, it might be /dev/ttyUSB0; to see it, simply run `dmesg` and then plug in the modem).

> **TIP**
>
> If you don't know which USB port is being used, you can simply select "Auto." Please note that auto mode only works with Huawei E220 modems.

> **IMPORTANT**
>
> Please note that some 3G dongles are set to modem mode by default, not GSM. You’ll need to use the software provided by your dongle manufacturer to change the dongle’s mode to GSM (or text, or serial).

- **Communication speed**: Recent dongles operate at 115,200 baud. You can switch to 9,600 baud if your hardware requires it.
- **PIN**: Enter the SIM card's PIN here; leave this field blank if you don't have one.
- **Mode text**: Extended compatibility mode; use only if sending and/or receiving messages is not working.
- **Split messages into character blocks**: Specifies the maximum number of characters per text message.
- **SMS Gateway (change if you see the error: CMS 330 SMSC number not set)**: Change this only if you see the error `CMS 330 SMSC number not set`; in this case, you must enter the SMS gateway number provided by your phone carrier.
- **Signal Strength**: The reception strength of your GSM dongle's signal.
- **Network**: The phone network for your GSM dongle (may be set to "None" if Jeedom cannot detect it).
- **Internal port (dangerous modification)**: allows you to change the daemon's internal communication port.
- **Cycle(s)**: The daemon's polling cycle for sending and receiving text messages. Setting this value too low may cause instability.

# Device Setup

You can configure SMS devices from the Plugins → Communication menu.

Here you'll find all the settings for your equipment:

- **Device Name**: Name of your SMS device.
- **Parent object**: Specifies the parent object to which the device belongs.
- **Activate**: Turns your device active.
- **Visible**: Makes your device visible on the dashboard.

Below are a few specific settings:

- **Disable interactions**: Disables interactions for all numbers associated with this device (if you want to disable interactions for some numbers but not others, you can create multiple devices)
- **Allow messages from unknown numbers**: Enables you to accept messages from unknown numbers. The received message and the sender's number will be available via commands, just like any other message. Interactions are always disabled for these numbers.
- **Add Unknown Numbers**: Automatically adds the number to the list of commands (thus creating a new command) when a message is received from an unknown number

> **WARNING**
>
> This option can be dangerous to use because it will automatically add a command corresponding to the number when a message is received from an unknown number.
> If you enable interactions on the same device, this means that anyone will be able to start interacting with your Jeedom.
> Enable this option only if you are certain you are willing to accept this risk.

## Commands

Each device has the following commands:

- **Signal**: indicates signal strength;
- **Message**: contains the last SMS message received;
- **Sender**: contains the name of the last sender if known; otherwise, it contains the number;
- **Send Message To**: An action command that allows you to send a text message to a custom number without having to create a contact. This allows you to send a text message to a number obtained via an info command from another device on Jeedom, for example. Please note: the number is not verified; you must provide numbers in international format.

In addition, you can create as many other action commands as you like that correspond to your contacts; for each one, you’ll need to enter:

- **Name**: the name of the command;
- **User**: corresponding user in Jeedom (allows you to restrict certain interactions to specific users);
- **Number**: the phone number to which messages should be sent. You can enter multiple numbers by separating them with `;` (example: `+33612345678;+33698765432`). *IMPORTANT*: Numbers must be entered in international format (+33 for France, for example). The sender's number must match exactly one of the configured numbers (including spaces, `00` instead of `+` and the national standard `06…` (are accepted).

> **IMPORTANT**
>
> Only phone numbers registered in a device will be able to use the interactions, as only those numbers will be authorized.

# Using the plugin

This one works pretty much as you'd expect, so you just need to add a new device and then configure it:

- The name of this one,
- Whether it is active or not,

Next, you need to add commands, which will consist of a name and a number. Only the numbers listed in the command list can receive a response from Jeedom (this provides security while avoiding the need to include a password at the beginning of every text message sent to Jeedom). You can also specify which user is associated with that number (for managing permissions regarding interactions).

To communicate with Jeedom, simply send it a message from an authorized number; all interactions will come from the interaction system.

>**EXAMPLE OF INTERACTION**:
>
> - Question: *"What is the temperature in the bedroom?"*
> - Answer: *"16.3°C"*

# List of compatible keys

- HUAWEI E220
- Alcatel One Touch X220L
- HSDPA 7.2 Mbps 3G Wireless
- HUAWEI E3372
- USB SIM800C (9600 baud rate)

# FAQ

> **I can't receive anything with a Huawei E160 dongle.**
>
>You need to install minicom (`sudo apt-get install -y minicom`), launch it and connect to the modem, then do the following:
>
>``` {.bash}
>AT^CURC=0
>AT^U2DIAG=0
>```
>
>And in the plugin, do the following:
>
>- Select the first USB port, not the second
>- Speed: 9600
>- Text mode disabled

> **I can't see the USB port for my flash drive**
>
>Make sure you don't have brltty installed (`sudo apt-get remove brltty` (to delete it).

> **After a few hours or days, I stop receiving and sending text messages; restarting the daemon fixes the issue**
>
>Check your USB cable (a faulty USB cable often causes this kind of problem; it shouldn't be too long either), and also check your power supply; a USB hub is highly recommended.

> **I'm getting a CME XX error**
>
>You can find [here](https://support.micromedia-int.com/hc/fr/articles/360010426299-Modem-GSM-CME-ERRORS-Erreurs-GSM-li%C3%A9es-%C3%A0-l-%C3%A9quipement-) A description of the various CME errors.

> **Setting Up the Alcatel One Touch X220L**
>
>When you insert the key, you see this:
>
>````
>root@jeedom:# lsusb
>Bus 002 Device 003: ID 1bbb:f000 T & A Mobile Phones
>````
>
>Please note: if you don't have ``1bbb:f000`` Under no circumstances should you continue with the rest of this documentation; you must add the following lines to the end of the file ``/etc/usb\_modeswitch.conf`` :
>
>````
>########################################################
># Alcatel X220L
>DefaultVendor= 0x1bbb
>DefaultProduct= 0xf000
>MessageContent="55534243123456788000000080000606f50402527000000000000000000000"
>########################################################
>````
>
>Then run the following command to test:
>
>````
>/usr/sbin/usb_modeswitch -c
>/etc/usb_modeswitch.conf
>````
>
>This is the result:
>
>````
>root@jeedom:~# lsusb
>Bus 002 Device 003: ID 1bbb:0017 T & A Mobile Phones
>````
>
>and the links under /dev have been successfully added:
>
>````
>root@jeedom:~# ls /dev/ttyUSB*
>/dev/ttyUSB0 /dev/ttyUSB1 /dev/ttyUSB2 /dev/ttyUSB3 /dev/ttyUSB4
>````
>
>Now we need to automate the execution of the previous command via udev:
>
>````
>root@jeedom:# vi /etc/udev/rules.d99-usb_modeswitch.rules
>SUBSYSTEM=="usb", ATTRS{idVendor}=="1bbb", ATTRS{idProduct}=="f000", RUN+="/usr/sbin/usb_modeswitch -c /etc/usb_modeswitch.conf"
>````
>
>In Jeedom, within the SMS plugin, you need (in my case) to use the following "SMS port": ``/dev/ttyUSB3``. Basically, you have to try each port to find the right one…

> **The SMS daemon has started successfully, but you are not receiving any text messages**
>
>One likely cause is an incorrect network configuration. In "Settings" → "System" → "Configuration" → "Networks," check the value in the "URL or IP Address" field. This field should not be set to "localhost" or "127.0.0.1," but rather to your Jeedom's IP address or its DNS name.

> **In debug mode, I get a "timeout" error**
>
>This error occurs when the key does not respond within 10 seconds of a request. Known causes may include:
>
>- GSM dongle incompatibility,
>- Problem with the dongle's firmware version.

> **When I start up in debug mode, I get: "socket already in use"**
>
>This means that the daemon is running but Jeedom is unable to stop it. You can either restart the entire system or use SSH to ``killall -9 refxcmd.py``.

> **The daemon refuses to start**
>
>Try running it in debug mode to see the error.

> **I have several USB ports for my GSM dongle, even though I only have one**
>
>That's normal; for some unknown reason, GSM dongles create 2 (or even more) USB ports at the system level. Just choose one—it doesn't matter which one.

> **Jeedom is no longer sending or receiving text messages**
>
>This usually happens if the GSM key can no longer connect to the network. Try moving it to see if the connection is restored after a few minutes.

>**I'm having reception issues—it works for a few hours, then stops working**
>
>Insert the SIM card into a cell phone and delete all text messages from the card (both sent and received).
