# Click Link Plugin

This plugin allows you to manage links and events directly within the Jeedom interface. For example, you can create a command that opens a modal (dialog box) displaying a view of your cameras. This allows you to display the entryway camera on your Jeedom when someone rings your doorbell.

# Plugin Configuration

After downloading the plugin, simply activate it—no configuration is required at this stage.

![clink1](../images/clink1.PNG)

# Device Setup

You can configure Clink devices from the **Plugins** menu:

![clink2](../images/clink2.PNG)

Here's what the **Clink** plugin page looks like (with one device already added):

![clink3](../images/clink3.PNG)

Once you click on one of them, you'll see:

![clink4](../images/clink4.PNG)

Here you'll find all the settings for your equipment:

-   **Clink device name**: the name of your Clink device.
-   **Parent object**: Specifies the parent object to which the device belongs.
-   **Activate**: Turns your device active.
-   **Visible**: Makes your device visible on the dashboard.

Below is a list of commands:

-   **Name**: the name displayed on the dashboard,
-   **Mode**: how the element is displayed (in a modal, in a new window, or in the current window)

   > **NOTE**
>
   > On mobile devices, "new window" and "current window" do the same thing: they open the link in the current window.

-   **Type**: type of item to open (view, design, panel, or URL).
-   **Name**: option depending on the item selected to open.
-   **User Filter**: Allows you to filter so that the item is opened only if that user is logged in.

-   **Page filter**: allows you to filter so that the item opens only if you are on the specified page.

    > **NOTE**
>
    > In the mobile version, this option does nothing

-   **Interface filter**: allows you to filter so that the item opens only in the mobile or desktop version, or on both.
-   **Display**: Displays the data on the dashboard.
-   **Test**: Allows you to test the command.
-   **Delete** (minus sign): Deletes the command.

> **IMPORTANT**
>
> Be sure not to open the same view onto itself—the same goes for designs!

> **IMPORTANT**
>
> On mobile devices, a URL cannot be opened in a modal window as is done in designs.

> **IMPORTANT**
>
> Not all URLs can be opened in a modal window; it depends on the site *(e.g., google.fr cannot be opened in a modal window)*. Also, be aware that if you're using HTTPS, the site to be opened in the modal window must also use HTTPS.
