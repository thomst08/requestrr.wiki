# Request Logs

The Request Logs page keeps a history of what users do through the bot, such as requesting a movie, TV show or music, reporting an issue or subscribing to a notification. Logs can be viewed in the web portal and can also be posted to a Discord channel as they happen.

**Note:** Request logs are not the same as the application logs used for troubleshooting, see [Where are the logs?](https://github.com/thomst08/requestrr/wiki/Where-are-the-logs%3F) for those.

- [Enabling Request Logging](#enabling-request-logging)
    1. [Open the Request Logs page](#1-open-the-request-logs-page)
    1. [Enable request logging](#2-enable-request-logging)
    1. [Set how long to keep logs](#3-set-how-long-to-keep-logs)
    1. [Save your Settings](#4-save-your-settings)
- [Logging to a Discord Channel](#logging-to-a-discord-channel)
    1. [Enable Developer Mode in Discord](#1-enable-developer-mode-in-discord)
    1. [Copy the Channel ID](#2-copy-the-channel-id)
    1. [Enter the Channel ID into Requestrr](#3-enter-the-channel-id-into-requestrr)
    1. [Save your Settings](#4-save-your-settings-1)
- [Viewing the Logs](#viewing-the-logs)
    - [Statistics](#statistics)
    - [Filtering the logs](#filtering-the-logs)
    - [What gets logged](#what-gets-logged)
    - [Where are the logs stored?](#where-are-the-logs-stored)

<br />
<br />

# Enabling Request Logging

### **#1** Open the Request Logs page

Open up Requestrrs web portal and go to "Request Logs" on the left-hand side.

[[images/request_logs/step1.png]]

<br />

### **#2** Enable request logging

Under "Logging Settings", tick "Enable request logging". <br />
**Note:** Logging is disabled by default, nothing will be recorded until this is enabled.

[[images/request_logs/step2.png]]

<br />

### **#3** Set how long to keep logs

Enter the number of days to keep logs for in the "Retention (Days)" field, the default is 90 days. Set this to 0 to keep logs forever. <br />
Old logs are removed when a new log entry is recorded.

[[images/request_logs/step3.png]]

<br />

### **#4** Save your Settings

Click on the "Save Changes" button to save your settings. The settings take effect straight away, there is no need to restart the bot.

[[images/request_logs/step4.png]]

That's it, Requestrr will now record requests made through the bot!

<br />
<br />

# Logging to a Discord Channel

Requestrr can also post each log entry into a Discord channel, this is handy for keeping an eye on requests without opening the web portal. <br />
Request logging must be [enabled](#enabling-request-logging) for this to work.

<br />

### **#1** Enable Developer Mode in Discord

Go into Discord and enable developer mode, to do this, go into "User Settings", "Advanced" under the "App Settings" section, from here, you can enable "Developer Mode":

[[images/seerr/link_step1.png]]

<br />

### **#2** Copy the Channel ID

Right click on the channel you want the logs posted to and click "Copy Channel ID". <br />
**Note:** The bot must be able to see the channel, send messages and embed links in it. A private channel that only admins can see works well for this.

[[images/request_logs/discord_step2.png]]

<br />

### **#3** Enter the Channel ID into Requestrr

Go back to the "Request Logs" page in Requestrr, tick "Enable Discord channel logging", then paste the Channel ID into the "Discord Channel ID" field.

[[images/request_logs/discord_step3.png]]

<br />

### **#4** Save your Settings

Click on the "Save Changes" button to save your settings. The next request made through the bot will be posted into the channel.

[[images/request_logs/step3.png]]

<br />
<br />

# Viewing the Logs

The bottom of the Request Logs page shows every logged request, with the newest at the top. Each entry shows the time, the Discord user (name and ID), the type of request, the title, extra details such as the season or issue description, and whether it was successful. If a request failed, the reason is shown under the status.

The table does not refresh on its own, click the "Refresh" button to load any new entries.

[[images/request_logs/view_step1.png]]

<br />

### Statistics

The top of the page shows totals for the selected time period: total requests, movie requests, TV show requests, music requests and denied requests. Approved requests are counted as movie or TV show requests, and declined requests are counted as denied. Total requests is these added together, pending requests, issues and notifications are not included.

[[images/request_logs/view_step2.png]]

<br />

### Filtering the logs

The logs can be filtered by:
- **User** - Type part of a Discord username or a Discord user ID.
- **Type** - Show only certain kinds of entries, such as TV show requests, music requests or movie issues. More than one type can be selected, and the list can be searched by typing. Leave it empty to show all types.
- **Time period** - Show the last 7 days, 30 days, 90 days or year. This also changes the statistics at the top of the page.

[[images/request_logs/view_step3.png]]

<br />

### What gets logged

| Type | When it is logged |
|---|---|
| Movie / TV Show / Music Request | A user successfully requests a movie, TV show or music artist |
| Movie / TV Show / Music Denied | A request was made but did not go through, the reason is recorded |
| Movie / TV Show Pending | A request was sent to Seerr and is waiting to be approved |
| Movie / TV Show Approved | A pending request was approved, either by an admin reacting to the request in Discord or in Seerr. The details show who approved it |
| Movie / TV Show Declined | A pending request was declined, either by an admin reacting to the request in Discord or in Seerr. The details show who declined it |
| Movie / TV Show Issue | A user reports an issue with a movie or TV show |
| Movie / TV Show / Music Notification | A user subscribes to be notified when a movie, TV show or music artist is available |

**Note:** Requests approved or declined in Seerr are picked up by the bot within 10 minutes, so they can take a little while to show up in the logs.

<br />

### Where are the logs stored?

Logs are saved in the `logs/requests.json` file inside Requestrrs configuration folder (see [Changing the configuration folder location](https://github.com/thomst08/requestrr/wiki/Installation#changing-the-configuration-folder-location)). <br />
If you want to keep your logs when moving or reinstalling Requestrr, make sure to copy this file across with the rest of your configuration.
