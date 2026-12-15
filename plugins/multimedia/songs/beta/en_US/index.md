# Sound Plugin

This plugin allows you to intercept certain TTS requests (those routed through the Jeedom TTS service and only that one) and replace them with the sound of your choice.

# Setup

This plugin does not require any special configuration.

# Adding sound

Simply go to Plugins → Multimedia → Sounds, click **Add**, and then:

- **Sound Name**: Name the sound so you can find it easily.
- **ID*: sound identifier; it is recommended that you use only letters or numbers here. This is the identifier you will need to use in the TTS request.
- **Sounds**: Send the sound to play (the file extension must be ``mp3``, 50 MB maximum).

# Usage

Once you've added your audio, you can include it in the TTS message ``#id#`` *(where id is the identifier of the sound created earlier)*.
