# Spotify Connect Plugin

This plugin allows you to retrieve the status of Spotify Connect players and control them through Jeedom.

# Setup

## Plugin Configuration

Like any Jeedom plugin, the **Spotify Connect** plugin must be enabled after installation. Once enabled, you must link Jeedom to your Spotify account. To do this, go to Plugins > Plugin Management > Spotify, then click the button to link to a user account.

### Readers' Picks

Spotify Connect players are automatically detected when they are in use. Simply start playing media on the Spotify Connect device and wait 30 seconds for the player to automatically appear in Jeedom.

You can also click the **Synchronize Player List** button to force this discovery.

### Polling frequency

To conserve as many resources as possible, the plugin uses two different refresh rates depending on the status of the Spotify Connect devices:

- **No device is currently playing**: The plugin will query the Spotify servers at the standard **refresh rate** of 20 seconds by default.
- **At least one device is currently playing**: the plugin will then query the Spotify servers more frequently (**Refresh rate during playback** set to 5 seconds by default).

>**IMPORTANT**
>
>We recommend that you do not change these settings, as doing so may cause your Spotify account to be blocked for several tens of minutes due to an excessively high query rate.

### Linking User Accounts

The plugin allows you to connect to two separate Spotify Connect accounts.

To do this, simply check the box to activate the user and then save. Next, click the **Link to Jeedom** button for each user to establish the connection between Spotify and Jeedom.

### Special Case: Chromecast

It is normally not possible to start playback on a Spotify Connect device from the plugin *(this is a limitation of Spotify)* except for devices of the **Chromecast** type.

Since Spotify does not allow third-party apps to start playback on a Chromecast device, you must follow these steps to retrieve the two required cookies *(using the Google Chrome browser)*:

- Appointments [at this address](https://open.spotify.com/) and log in if necessary,
- Press the F12 key on your keyboard, then go to the **Application** tab in the window that opened,
- Make sure you're in **Storage → Cookies → https://open.spotify.com** in the left-hand menu,
- Search using the **Search/Filter** field by typing ``sp_``,
- Finally retrieve the cookie values ``sp_key`` and ``sp_dc`` and enter them in the fields provided for that purpose in the plugin's settings.

>**IMPORTANT**
>
>This feature is neither authorized by Spotify nor documented by Google, so it cannot be officially supported by Jeedom SAS. It works for fewer than 50% of users (depending on an external parameter that we unfortunately cannot identify).

>**IMPORTANT**
>
>These cookies are specific to each user. You will therefore need to repeat the process for each user, logging into the relevant Spotify account each time.

## Device Setup

**Spotify Connect** devices do not have any specific settings, except for **Chromecast**-type devices, which, as a reminder, are the only ones capable of controlling media playback.

For these devices, you’ll need to enter their IP address after making sure you’ve correctly entered the required cookies in the plugin’s settings (see the section **Special Case: Chromecast**).

The devices have two commands for playing playlists: "play playlist" and "play URI":

- "Play Playlist" allows you to have the device play a playlist from your personal library. The command consists of two parts: the title of the desired playlist (enter the exact name without quotation marks) and an option (only "random" is supported to play tracks in random order).
- "Play Playlist URI" allows you to have the device play a playlist, artist, or song available on Spotify using its URI (a unique code associated with that item). To find it, right-click on the desired item (track, artist, playlist, etc.) in the Spotify web interface, select “Share,” hold down Ctrl (Windows) or Alt (Mac), and then select “Copy Spotify URI.” Paste the resulting string into the URI field of the command.

>**IMPORTANT**
>
>The Chromecast device must be on the same local network as Jeedom.
