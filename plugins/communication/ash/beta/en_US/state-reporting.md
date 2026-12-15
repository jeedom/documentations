# Automatically send status updates to Alexa

The **Send status changes to Alexa** option in the settings for the
plugin, allows you to update Alexa when a Jeedom information command is issued
changes without waiting for a question from Alexa. It is disabled by default.

## Activation

1. Set up the cloud service version compatible with Alexa Events and
Amazon permissions. The developer procedure is described in
`jeedom/cloud-service`, file `docs/alexa-events.md`.
2. Install this version of ASH and check the generic types and commands
information on the transmitted devices.
3. Check the box next to **Send status changes to Alexa**, then save.
4. Trigger a device discovery in Alexa to update their
capabilities. Existing credentials are retained.

The only Alexa properties that can be read from information commands are
marked as proactive. Scenes and actions without status feedback do not
do not produce false states. Restart discovery after activation to
that Alexa is aware of these proactive features.

## How It Works

A lightweight listener captures the value and date of the event in a local queue
on disk. The HTTP request is sent in a background process. The transitions
Quick actions, such as opening and then closing, are kept in their original order; a
A repeated identical value does not trigger a new transmission. Conversions and
UTC timestamps are shared along with the responses to Alexa's queries.

Action commands are never executed to read a status. A change
Captured while processing an Alexa order is marked `VOICE_INTERACTION`.
For other events, for which Jeedom does not provide a reliable common source,
The cause used is `PHYSICAL_INTERACTION`. The source of an asynchronous response
A delayed command cannot therefore always be linked to the initial voice command.

Availability `Alexa.EndpointHealth` is attached to the reports and can be viewed in the
Responses to Alexa's questions. Jeedom status `timeout` is used to detect a
Unaccessible equipment. This property does not report proactive events
Standalone systems: Jeedom does not provide an immediate and reliable event for every
change in availability.

If sending to the cloud fails, the event is retained, and the minute-by-minute cron job retries the send.
The cloud sends the change directly to Amazon and confirms the transmission after it has been
response. If there is a temporary error on Amazon's end, the plugin will retry the request.
There is only one queue on the Jeedom side, limited to 5,000 events; any additional events
24-hour sessions are abandoned. It contains statuses, no Amazon tokens. The cloud
stores tokens in its existing OAuth table and manages their renewal.

Routing takes into account the installation, the Market account, multi-box accounts, and
device groups, based on existing callbacks and the ASH API key
current. Pending events use the new key after it has been rotated.

## Diagnostics

- **No status updated**: Check the option, the Jeedom status response, and reception
permissions `AcceptGrant` on the server side, then run an Alexa discovery again.
- **Delayed upload** in the ASH log: the server did not confirm receipt
In progress. The queue is being maintained, and the transmission will be retried.
- Network delays, cloud outages, or Amazon outages may delay updates.
The standard operation of commands and queries remains available.

Disabling this option removes the listeners and clears the local states by
Wait. To also disable the features already announced to Alexa, repeat
A discovery after the backup.

Local validation: `php tests/report-state.php`, without a Jeedom installation or
Amazon access. You can still try it out with a skill and an Amazon developer account
required before publication.
