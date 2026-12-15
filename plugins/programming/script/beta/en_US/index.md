# Plugin Script

A plugin that allows you to run scripts (shell, PHP, Ruby, etc.), make HTTP requests, and retrieve information from XML or JSON.

# Plugin Configuration

Setup is very simple: after downloading the plugin, just activate it, and that's it.

![setup](../images/configuration.png)

The only option is the location where Jeedom places the scripts by default; it is recommended that you do not change this.

# Device Setup

You can access the Script device configuration from the Plugins/Programming menu

Here's what the Script plugin page looks like (shown here with one device already added):

![list of equipment](../images/liste_equipement.png)

Here you'll find a list of your scripts. When you click on a device, you'll see:

![equipment](../images/equipement.png)

Here you'll find all the settings for your equipment:

- **Scripted device name**: the name of your scripted device
- **Category**: the device's categories (it may belong to multiple categories)
- **Activate**: turns your device active
- **Visible**: Makes it visible on the Dashboard
- **Parent object**: specifies the parent object to which the device belongs
- **Auto-refresh**: Allows you to specify a Cron job for automatic refresh of all "info" type commands.
- **Delay before updating information following an action**: Enter a number of seconds

![commands](../images/commandes.png)
Here is a list of commands:

- **Name**: This field contains the name you want to give to your command/information.
- **Icon**: This field lets you associate an icon with your name (in this case, Jeedom replaces the name with the icon in the Dashboard).
- **Script type**:
  - The **script** type: is primarily used to run internal Jeedom scripts. The example that will illustrate the script type is the configuration of the Raspberry Pi temperature monitoring script.
  - The **http** type: allows you to send a request to an external device without necessarily waiting for a response to that command. The example used to illustrate the http type will be configuring a request to a Vera to turn on a light.
  - The **XML** type: allows you to retrieve information encoded in XML from a remote device. The example used to illustrate the XML type will be the configuration of the script to query an Eco-Device.
  - The **JSON** type: allows you to retrieve information encoded in JSON from a remote device. The example that will illustrate the JSON type is the configuration of the script to query Sickbeard (or XBMC).
- **type** and **subtype**
- The **request** field
  - This field must contain the query itself, or the path to the script if the "script type" field is set to "script." The "Browse" button allows you to select the file located in the internal Jeedom folder.

        > This folder is accessible via SSH at ``/var/www/html/plugins/script/data/``. FYI, the SSH command to ``www-data`` The owner of a file is: ``sudo chown www-data:www-data NOMDUSCRIPT.EXTENSION``. Note that to run a script, it must belong to ``www-data``.

  - The **Edit** button: allows you to edit one of the files in the directory using an internal code editor, giving you access to the file's code.
  - The **New** button: allows you to create a command file.

        > Be sure to include the file name and its full extension, or your script may not work. Without the extension, Jeedom won’t be able to recognize the language associated with your file. You can work around this by specifying the interpreter in the shebang line or by placing the interpreter first in the command line; this is explained in more detail below.

  - The **Delete** button: allows you to delete a command file.

- The **Options** field: A field with options that vary depending on the type of script selected.
- **unit**: unit of data (may be empty).
- **min/max**: data limits (may be empty).
- **Log**: Allows you to log data.
- **Display**: Displays the data on the Dashboard.

> **Important**
>
> You should avoid using special characters as much as possible in the script path or in the script's parameters. The allowed characters are: numbers and letters (upper- or lowercase).

> **Important**
>
> In the request field (for HTTP, JSON, XML), you can enter JSON; you just need to prefix it with `json::`, example `json::{"clef":"valeur"}`

# The HTTP Choice

![example](../images/exemple.png)

Allows you to call a URL or retrieve the response from a URL.

- A "Do not verify SSL" checkbox: if checked, this prevents Jeedom from sending the "Username" and "Password" fields in the request. Jeedom will not attempt to authenticate with the remote site or machine.
- A "Allow empty response" checkbox: if checked, this allows Jeedom to not wait for a response, or to ignore any response to the sent frame. Generally, you check this box if Jeedom returns a "Curl error: Empty reply from server" message.
- A "Never report errors" checkbox: prevents alerts from being triggered in the event of an error.
- A "timeout" field: if left blank, the request timeout defaults to 2 seconds; otherwise, it is set to the specified value.
- a "Maximum Attempts" field: 4 attempts by default.
- a "User" field: for entering a username.
- a "Password" field: for entering a password.

# The HTML Choice

![HTML script](../images/script_html.png)

Allows you to pass a web page (HTML file) to retrieve a value from it. The syntax is the same as for jQuery.

The options field includes a "HTML file URL" field: this field contains the link to the server hosting the HTML file in question.

# The XML Choice

![XML script](../images/script_xml.png)

Allows you to retrieve XML and search for a specific value within it.

The options field includes a "XML file URL" field: this field contains the link to the server hosting the XML file in question.

> **Important**
>
> Only values can be retrieved; attributes cannot be retrieved.

# The JSON Choice

![JSON script](../images/script_json.png)

Allows you to retrieve JSON and specifically search for a value within it.

The options field includes a "JSON file URL" field: this field contains the link to the server hosting the JSON file in question.

# Examples

## HTTP: Controlling a Vera

This example is based on a Vera and demonstrates how to control a dimmable light bulb. I won’t go into detail about how to control a Vera via HTTP requests—the TLD forum is full of answers on that topic. Additionally, this example is tailored to my type of hardware and will need to be adapted to yours.

> **Tip**
>
> A tip for those who are still figuring out how to write HTTP requests: first validate the syntax in your browser, and only then move on to configuring it in Jeedom. When an action script isn’t working, switching to an info/other script allows you to see the error message returned.

Let's get started:

- Let's create a device: for example, KITCHEN LIGHT (I think we all have a kitchen handy)
- It’s linked to a parent object—for example, VERA. For me, this lets me centralize all VERA-related commands under a single parent object.
- Select a category.
- Turn on your device; don't check the "Visible" box—we'll see a little later how to pair it with a virtual device (more stylish, more WAF-friendly)
- For self-updating, leave this field blank—this is a one-time command triggered by pressing a button or running a scenario!
- Add a script command
- Remember to back up

Explanations:

- Name: 100% because we're going to turn on a light at full power
- Script type: http
- Type: Action (this is a command)
- Type: Default
- Query:

```url
http://<IP_VERA>:3480/data_request?id=lu_action&output_format=json&DeviceNum=12&serviceId=urn:upnp-org:serviceId:Dimming1&action=SetLoadLevelTarget&newLoadlevelTarget=100
```

> **Tip**
>
> The "100" at the end of the request corresponds to the percentage of power to be allocated; therefore, entering "0" at the end of the request turns the light off.

The "Test" button lets you test your command!

You can therefore set multiple commands for the same device—for example, by setting one command to 60% for soft lighting, creating a third command at 30% for nighttime movement, and combining them in a scenario, …

It is also possible to create a slider type command by adding the tag `#slider#` in the query:

```url
http://<IP_VERA>:3480/data_request?id=lu_action&output_format=json&DeviceNum=12&serviceId=urn:upnp-org:serviceId:Dimming1&action=SetLoadLevelTarget&newLoadlevelTarget=#slider#
```

> **Tip**
>
> If your command is of the message type, you can use tags `#message#` and `#title#`, same goes for a color-type command using the tag `#color#`, or a slider-type control with `#slider#` or list with `#select#`

## HTTP: Send a notification to XBMC

Goal: Send a notification to XBMC when the front port is opened.

- Name: PUSH XBMC
- Script type: http
- Type: Action (this is a command)
- Subtype: default
- Query:

```url
http://IP_DE_XBMC:8080/jsonrpc?request={ %22jsonrpc%22:%222.0%22,%22method%22:%22GUI.ShowNotification%22,%22params%22:{ %22title%22:%22Mouvement%20Détecté%22,%22message%22:%22Porte%20Entrée%22},%22id%22:1}
```

Why not try this out in a scenario, for example!

XBMC API [here](http://wiki.xbmc.org/index.php?title=JSON-RPC_API/v6) (only fields marked "required" are mandatory)

Goal: Send a notification to XBMC when the temperature drops below a certain threshold

Take the example above:

- replace `Mouvement%20Détecté` by `Risque%20de%20gel`
- replace `Porte%20Entrée` by `Température%20extérieur%20:%20#[EXTERIEUR][EXTERIEUR][TEMPERATURE]#`

Test it in a scenario `#[EXTERIEUR][EXTERIEUR][TEMPERATURE]# < 5` for example

Action: Run the script using a virtual device linked to your script!

## SCRIPT

The coolest one, but not the easiest to explain.

**Prerequisite: know how to develop a script**

>**IMPORTANT**
>
> - If the script at the beginning of the command line contains a shebang, the script plugin will launch a shell that will execute it based on the directive in the first line (shebang).
> - If the first element of the command line is an executable recognized by the system, for example `/usr/bin/python3`, the script plugin will launch a shell that will execute this command line.
> - If the script at the beginning of the command line does not contain a shebang line AND the first element of the command line is not an executable recognized by the system, your script's file extension must match its type. This is because the script plugin uses the script's file extension to determine which executable to run.

In the latter case, if your file name does not end in .php, .py, .pl, or .rb, the script plugin will launch a shell that will execute it as a command-line command.

Examples of shebang lines:

```
#!/bin/csh -f
#!/bin/ksh
#!/usr/bin/env python3
#!/usr/bin/env php
#!/usr/bin/env node
```

The Raspberry Pi temperature monitoring script will serve as an example of how to use this type of script: Script

After downloading the script, click the "Browse" button to select the temp\_rasp.php file.

If you're curious, you can view the file's contents by clicking the "Edit" button; you should see the following code:

This is a PHP script that can definitely be reused outside of Jeedom!

```php
<?php
$temp = shell_exec("cat /sys/class/thermal/thermal_zone0/temp");
$temp = $temp / 1000;
$temp = round($temp,1);
echo $temp;
?>
 ```

Note: Specifically, it is the PHP "echo" function that will assign the value to Jeedom

### Settings

Retrieve data from Jeedom to use it in a script. The retrieval process depends on the type of script used:

- In the line: `/var/www/html/plugins/script/data/my_script.php my_value`, the selling point `my_value` is a (fixed) string retrieved from the PHP script in the argument array `$argv` see <https://www.php.net/manual/fr/reserved.variables.argv.php> for more details.
- We saw earlier that it is possible to retrieve dynamic values from Jeedom.
- In the line: `/var/www/html/plugins/script/data/radio.py VOL #slider#`, the selling point `#slider#` is retrieved this way `$argv[2]`. When Jeedom runs the script, it will automatically replace `#slider#` based on the (numeric) value of the slider. See Google for more details on retrieving parameters in Python.

- Even better: Potentially, all variables accessible via Jeedom can be used by the script plugin:
  - Do you want to retrieve the kitchen temperature reading to log it outside of Jeedom?
  - Skip `#[MAISON][CUISINE][Température]#` as a parameter to the script, and Jeedom will replace it with the value read when the command is sent.

Recommendation for testing the parameters in the PHP script:

```php
if (isset($argv)) {
    foreach ($argv as $arg) {
        $argList = explode('=', $arg);
        if (isset($argList[0]) && isset($argList[1])) {
            $_GET[$argList[0]] = $argList[1];
        }
    }
}
```

## Simple XML

Here is the XML type format:

```xml
<root>
    <led0>1</led0>
    <leds>
        <led1>toto</led1>
    </leds>
</root>
```

If you want the value of led0 in the query, enter led0. If you want the value of led1, which is a child of leds, enter leds &gt; led1.

Note that the root element &lt;root&gt; should not be specified in the request field.

## Complex XML

```xml
<root>
    <led0>1</led0>
    <leds>
        <led1>toto</led1>
    </leds>
    <leds>
        <led1>tata</led1>
    </leds>
</root>
 ```

The syntax is:

`leds > 1 > led1` which returns "tata," where 1 is the index number in the array!

## More complex XML

```xml
<AKT_Data ID="SMS-Liste" ZeitSt="01.05.2017 18:55">
    <MesPar DH="HBCHa" StrNr="2167" Typ="02" Var="02">
        <Name>Tresa - Ponte Tresa, Rocchetta</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:50</Zeit>
        <Wert>268.56</Wert>
        <Wert dt="-24h">268.51</Wert>
        <Wert Typ="delta24">0.051</Wert>
        <Wert Typ="m24">268.52</Wert>
        <Wert Typ="max24">268.56</Wert>
        <Wert Typ="min24">268.50</Wert>
    </MesPar>
    <MesPar DH="HBCHa" StrNr="2265" Typ="03" Var="02">
        <Name>Inn - Tarasp</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:50</Zeit>
        <Wert>4.85</Wert>
        <Wert dt="-24h">7.98</Wert>
        <Wert Typ="delta24">-3.130</Wert>
        <Wert Typ="m24">6.15</Wert>
        <Wert Typ="max24">7.98</Wert>
        <Wert Typ="min24">4.85</Wert>
    </MesPar>
    <MesPar DH="HBCHa" StrNr="2270" Typ="02" Var="32">
        <Name>Doubs - Combe des Sarrasins</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:00</Zeit>
        <Wert>500.65</Wert>
        <Wert dt="-24h">500.65</Wert>
        <Wert Typ="delta24">0.000</Wert>
        <Wert Typ="m24">500.65</Wert>
        <Wert Typ="max24">500.65</Wert>
        <Wert Typ="min24">500.64</Wert>
    </MesPar>
</AKT_Data>
```

To retrieve the information from the "Wert" field in the first block:

`MesPar>0>Wert>0` which therefore returns "268.56"

To return the next element in the Wert "structure," simply specify the index number in the structure. This results in the following for the element `<Wert Typ="delta24">0.051</Wert>` the following code:

`MesPar>1>Wert>2`

To move on to the next "MesPar" block, you must change the index accordingly: for example, change 1 to 2.

CAUTION: If the order changes in the XML file, the query will no longer work. You will need to adjust the query based on the returned order.

## JSON

Just like with the XML type, it is possible to read information from a JSON response.

To explain, I’ll use JSON data from the Sickbeard app (yuck… not great), but here it’s the technique that matters, not the tool!

You can access this file using the following URL:

`http://<IP_DELAMACHINEQUIEBERGESICKBEARD>:8083/api/XXXX/?cmd=history&limit=3`

NOTE: XXXX is the API key specific to each SICKBEARD.

First of all, before you start configuring the JSON script plugin, you need to correctly identify the information to be retrieved, because here we’ll be incorporating the concept of an array into the responses.

Confirm that the information is displayed correctly in your browser (tested in Chrome).

Example response:

```json
{
    "data": [
        {
            "date": "2014-09-10 01:37",
            "episode": 4,
            "provider": "RNT",
            "quality": "SD TV",
            "resource": "XXX",
            "resource_path": "XXXX",
            "season": 2,
            "show_name": "Totovaalaplage S2E4",
            "status": "Downloaded",
            "tvdbid": XXXXX
        },
        {
            "date": "2014-09-10 01:36",
            "episode": 3,
            "provider": "RNT",
            "quality": "SD TV",
            "resource": "XXXX",
            "resource_path": "XXX",
            "season": 2,
            "show_name": "Totovaalaplage S2E3",
            "status": "Downloaded",
            "tvdbid": XXXXX
        },
        {
            "date": "2014-09-10 01:21",
            "episode": 1,
            "provider": "Cpasbien",
            "quality": "SD TV",
            "resource": "XXXX",
            "resource_path": "XXXX",
            "season": 1,
ICI -->     "show_name": "Totovaplusauski mais Totovaalaplage S1E1",
            "status": "Snatched",
            "tvdbid": XXXX
        }
    ],
    "message": "",
    "result": "success"
}
```

If we want to return the `show_name` of the third element in PHP (as shown HERE), we would need to do: `data > 2 > show_name`, since the return array’s index starts at zero.

In this example, the "Test" button will return "Totovaplusauski but Totovaalaplage S1E1."

Details:

Note the syntax of the Query command: it has the type element0 > array index > element1

Disadvantages:

- This method only allows you to retrieve one item at a time.
- If you want to return all the values of "show\_name," unfortunately that's not possible; you'll need to duplicate the script as many times as necessary.

## HTML

Here, we'll try to retrieve the latest VDM.

First, you need to configure the URL:

``http://www.viedemerde.fr``

Next, you need to find the "path" to the latest VDM. To do this, go to the website, right-click on the desired element, and inspect the element. You’ll get:

![HTML Example 1](../images/exemple_HTML_1.png)

This is the most complex part and requires a bit of analysis. Here, my text is inside an "a" tag, which is itself inside a "p" element of type "div" with the class "post article." So I need to select the first `div` element with the classes “post” and “article,” then the first `p` element, and retrieve everything inside the `a` tags it contains. So I have: “div.post.article:first p:first a”.

So we get:

![VDM HTML Example](../images/exemple_HTML_VDM.png)

For real-time updates, you can set up a Cron job to update the system.

> **Tip**
>
> When setting up a Cron job for an update, Jeedom will automatically check the "Event" box; this is completely normal.

Here's another example: you can set up a scenario that sends you the latest VDM via text message.
