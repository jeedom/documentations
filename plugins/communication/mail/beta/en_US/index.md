# Mail Plugin

Plugin for sending and receiving emails:

-   **Sending**: from a scenario, an interaction, or any other Jeedom element, via SMTP, Sendmail, Qmail, PHP's mail() function, or the Jeedom Cloud service
-   **Reception**: Monitoring an IMAP email account; each new email updates "info" commands that can trigger scenarios
-   **OAuth2 authentication** for Google (Gmail, Google Workspace) and Microsoft (Microsoft 365, Outlook.com, Hotmail), for both sending and receiving

# Plugin Configuration

After installing the plugin, enable it and then run the dependency installation if Jeedom prompts you to do so.

![mail1](../images/mail1.PNG)

The configuration page can be accessed from **Plugins → Plugin Management → Mail**, or via the **Configuration** button on the plugin page. For simple password-based sending, no configuration is necessary. It contains:

-   **Daemon**: Status of the email reception daemon. It runs only if at least one device has reception enabled; otherwise, it appears as OK with the message “No devices receiving email.”
-   **Internal port**: Local port used by Jeedom to communicate with the daemon (55072 by default). Change this only if there is a conflict with another plugin.
-   **Google OAuth2 Application**: Google application client ID and secret, required only for Google OAuth2 authentication
-   **Microsoft OAuth2 Application**: Application ID and Microsoft application tenant—required only for Microsoft OAuth2 authentication

The process of creating these applications is described in detail in the “OAuth2 Authentication” section below.

The daemon has its own log, `mail_daemon`, in addition to the log `mail` of the plugin.

# Device Setup

You can access the Mail device settings from the plugin menu:

![mail2](../images/mail2.PNG)

This is what the Mail plugin page looks like (shown here with one email already; you can add as many as you want using the "Add" button). The "Settings" button opens the plugin's settings page:

![mail3](../images/mail3.PNG)

Once you click on one of them, you'll see:

![mail4](../images/mail4.PNG)

Here you'll find all the settings for your equipment:

-   **Email device name**: the name of your email device
-   **Parent object**: specifies the parent object to which the device belongs
-   **Activate**: turns your device active
-   **Visible**: makes your equipment visible on the dashboard
-   **Sender Name**: Name of the email sender (e.g., Jeedom)
-   **Sender's email**: the sender's email address (e.g., <jeedom@moi.fr>)
-   **Authentication**: password, Google (OAuth2), or Microsoft 365 / Outlook (OAuth2). This is used for both SMTP sending and IMAP receiving; see the “OAuth2 Authentication” section below
-   **Delivery mode**: email delivery mode:
    -   Jeedom Cloud: No configuration required; emails are sent via the Jeedom Cloud service, which is currently in beta and limited to 5 emails per day
    -   SMTP: the most common mode for sending emails
    -   Sendmail
    -   Qmail
    -   Mail()\[PHP Function\]: uses the [PHP's standard submission function, window="\_blank"](http://fr.php.net/manual/fr/function.mail.php), requires configuring the operating system

With the exception of the SMTP option, the other options require configuration of the operating system (Linux) to function. In other words, by default, only the SMTP function works; the others are intended for experts who can, if they wish, configure these options themselves.

The SMTP Configuration tab allows you to enter the details of the email server you want to use.

![email screenshot3](../images/mail_screenshot3.jpg)

Here are a few examples for the major email service providers:

-   **Gmail**
    -   SMTP server: smtp.gmail.com
    -   SMTP port: 587
    -   SMTP Security: TLS
-   **Hotmail**
    -   SMTP server: smtp.live.com
    -   SMTP port: 587
    -   SMTP Security: TLS
-   **iCloud**
    -   SMTP server: smtp.me.com
    -   SMTP port: 25
-   **Yahoo.com**
    -   SMTP server: smtp.mail.yahoo.com
    -   SMTP port: 465
    -   SMTP Security: SSL

> **Important**
>
> Google and Microsoft are increasingly restricting password-based access. For Gmail, Google Workspace, Microsoft 365, Outlook.com, and Hotmail, use OAuth2 authentication.

The “SMTP User” and “SMTP Password” fields correspond to your email account credentials. They are hidden when using OAuth2 authentication: in that case, the identity of the logged-in account is used instead.

From the "Commands" tab, you can add commands that correspond to the email addresses to which you want to be able to send emails using Jeedom:

![email screenshot4](../images/mail_screenshot4.jpg)

-   **name**: command name
-   **email**: The email address to which the message should be sent. You can enter multiple addresses by separating them with commas,
-   **Advanced settings** (small cog icons): allows you to view the command's advanced settings (logging method, widget, etc.)
-   **Test**: allows you to test the command,
-   **delete** (minus sign): deletes the command.

# Receiving emails

Each device can also monitor an IMAP email account. As soon as a new email arrives, the device’s info commands are updated and can trigger a scenario.

Configuration is done in the **Reception** tab of the device:

-   **Enable Receiving**: Enables monitoring of the email inbox
-   **IMAP Server**, **IMAP Security**, and **IMAP Port**: server connection settings (993 for SSL/TLS, 143 for STARTTLS or unsecured)
-   **IMAP username** and **IMAP password**: account credentials (the password is stored in plain text). They are hidden during OAuth2 authentication
-   **Do not verify the SSL certificate**: to be used only for a local server with a self-signed certificate
-   **Monitored folder**: IMAP folder to monitor, `INBOX` by default
-   **Mark as Read**: Marks processed emails as read on the server. Without this option, the inbox remains unchanged
-   **Senders**: Processes only emails whose sender address contains one of the specified values (separated by commas), for example `alarme@exemple.com, @mondomaine.fr`
-   **Subject contains**: processes only emails whose subject line contains this text
-   **Save Attachments**: Saves attachments to Jeedom. They are automatically deleted after the number of days specified in **Retention** (7 by default)

The reception feature uses a daemon, which can be viewed on the plugin's configuration page. It is launched only if at least one device has reception enabled. It is notified instantly by the server (IMAP IDLE); if the server does not support this, the mailbox is checked every minute.

Upon first launch, only emails received after activation are processed. If the daemon is stopped and then restarted, emails received in the meantime are processed when it restarts.

Once reception is enabled and the equipment is saved, the following info commands are created:

-   **Date Received**
-   **Sender**: sender's email address
-   **Sender's Name**
-   **Recipient**
-   **HTML**: HTML content of the email
-   **Text**: the text content of the email (derived from the HTML if the email does not have a text-only version)
-   **Attachments**: Paths to saved attachments, separated by commas. These can be reused as-is in the “Files” option of an email-sending command.
-   **Topic**

Commands are updated in this order, with the **Subject** command last. To trigger a scenario when an email is received, use the **Subject** command as the trigger: all other information in the email is already up to date. The scenario is triggered even if two consecutive emails have the same subject.

> **Important**
>
> Microsoft (Outlook, Hotmail, Microsoft 365) no longer supports IMAP or SMTP connections using a password: use the OAuth2 authentication described below. For Gmail, you can use OAuth2 or an app password.

Some examples of IMAP servers:

-   **Gmail**: imap.gmail.com, port 993, SSL/TLS
-   **iCloud**: imap.mail.me.com, port 993, SSL/TLS
-   **Yahoo.com**: imap.mail.yahoo.com, port 993, SSL/TLS
-   **Orange**: imap.orange.fr, port 993, SSL/TLS
-   **Free**: imap.free.fr, port 993, SSL/TLS

# OAuth2 Authentication (Google and Microsoft 365)

The **Authentication** field for the device allows you to choose between a password and an OAuth2 connection to a Google or Microsoft account (Microsoft 365, Outlook.com, Hotmail). The selected authentication method is used for both sending (SMTP) and receiving (IMAP). With OAuth2, no password is stored in Jeedom.

If you choose Google or Microsoft, the SMTP and IMAP servers and ports are automatically filled in if they are empty.

## Prerequisites: Register an OAuth2 application

Google and Microsoft only allow access to email through an app that has been registered with them. You enter your login credentials just once, on the plugin’s configuration page (the **Configuration** button on the plugin page); the same app is used for all devices.

### Google

1.  In the [Google Cloud console](https://console.cloud.google.com/), create a project
2.  Under **APIs and Services → OAuth Consent Screen**, configure the consent screen (select the “External” type for a Gmail account or the “Internal” type for Google Workspace), then add your email address as a test user
3.  Under **APIs and Services → Credentials**, create an **OAuth client ID** of the **Desktop Application** type
4.  Copy the **Customer ID** and **Customer Secret** into the plugin's configuration

> **Important**
>
> With Google Workspace, select the “Internal” type: no Google authentication is required, and the connection does not expire. If IMAP is disabled, the administrator must enable it in the Admin console (**Apps → Google Workspace → Gmail → End-user access**).
>
> As long as the app is in “Test” mode with Google, the connection expires after 7 days. For a personal Gmail account, switch the app to “Production” on the consent screen (Google will display a “unverified app” warning when you log in; just click “Continue”). This is not necessary for a Google Workspace “Internal” app.

### Microsoft

1.  In the [Microsoft Entra portal](https://entra.microsoft.com/), open **Application Registrations → New Registration**
2.  Select “Accounts in an organizational directory and personal Microsoft accounts” (or just your organization), without a redirect URI
3.  Under **Authentication**, enable **Allow public client flows**
4.  In **API Permissions → Add a permission → APIs used by my organization → Office 365 Exchange Online**, add the delegated permissions **IMAP.AccessAsUser.All** and **SMTP.Send**
5.  Copy the **application (client) ID** into the plugin's configuration. If the application only accepts accounts from your organization, also enter the tenant ID (otherwise leave `common`)

In Microsoft 365, the administrator must also enable IMAP and “authenticated SMTP” for the relevant email account.

## Connect Account

Save the device after selecting Google or Microsoft, then click **Connect Account**:

-   **Google**: A Google window opens to grant access. Google then redirects to a page that does not load (address `http://127.0.0.1:47823/...`): That's normal. Copy the full URL of this page, paste it into the field displayed by Jeedom, and click **Validate**
-   **Microsoft**: Jeedom displays a code. Enter it on the Microsoft page that opens, then sign in; Jeedom automatically detects when the authorization is complete

The connected account is then displayed next to the button. The connection is automatically renewed. The **Disconnect** button removes the access credentials saved in Jeedom.

If a problem occurs (app deleted, access revoked from the Google or Microsoft account, account password changed, etc.), the error is logged `mail` and `mail_daemon` : Click **Connect Account** again.

# Usage

This plugin works like a module, meaning that once saved, it appears in the list of actions or commands. This makes it very easy to use when creating scenarios, for example.

In a scenario, once selected in an action, you will need to enter the title and message.

![mail5](../images/mail5.jpg)

> **Important**
>
> When authenticating with a password using Gmail, you must use an app password: My Account ⇒ Security ⇒ Two-Step Verification ⇒ App Passwords. OAuth2 authentication eliminates this step.

> **Tip**
>
> The scenario editor supports HTML for the body of messages.

> **Tip**
>
> Be sure to save all changes.
