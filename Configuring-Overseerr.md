# Configuring Overseerr

Overseerr can be used as a download client for both Movies and TV Shows.

- [Connecting Requestrr to Overseerr](#connecting-requestrr-to-overseerr)
    1. [Disable CSRF in Overseerr](#1-disable-csrf-in-overseerr)
    1. [Copy your Overseerr API Key](#2-copy-your-overseerr-api-key)
    1. [Paste in your Overseerr API Key](#3-paste-in-your-overseerr-api-key)
    1. [Enter your Overseerr Servers IP](#4-enter-your-overseerr-servers-ip)
    1. [Test your Settings](#5-test-your-settings)
    1. [Save your Settings](#6-save-your-settings)
- [Configuring Extra Settings](#configuring-extra-settings)
    - [Configuring Permissions](#configuring-permissions)
        - [Default Overseerr User ID](#default-overseerr-user-id)
        - [How to link a discord user to an Overseerr user](#how-to-link-a-discord-user-to-an-overseerr-user)
            1. [Enable Developer Mode in Discord](#1-enable-developer-mode-in-discord)
            1. [Copy Discord User ID](#2-copy-discord-user-id)
            1. [Paste User ID into Overseerr](#3-paste-user-id-into-overseerr)
            1. [Save the user](#4-save-the-user)
    - [Enabling Issues submissions](#enabling-issues-submissions)

<br />
<br />

# Connecting Requestrr to Overseerr

### **#1** Disable CSRF in Overseerr

CSRF in Overseerr needs to be disabled for Requestrr to fully interact with Overseer, to do this, open Overseerr in your browser, then login. <br />
Go to the Settings page and then make sure CSRF protection is **disabled**

[[images/overseerr/step1.png]]

<br />

### **#2** Copy your Overseerr API Key

Before closing Overseerr, copy the API key found in the settings page.

[[images/overseerr/step2.png]]

<br />

### **#3** Paste in your Overseerr API Key

Open Requstrr, go into the  section you would like to connect Overseerr to ("Movie" or "TV Show"), select "Overseerr" in the "Download Client", paste the API key in the "API Key" field.

[[images/overseerr/step3.png]]

<br />

### **#4** Enter your Overseerr Servers IP

Enter the host or IP address for Overseerr Server (without the http://). <br />
**Note:** If you are using Requestrr in a docker container,  any localhost addresses will not work, you should use your servers local IP address in this situation (e.g. 192.168.0.10)

[[images/overseerr/step4.png]]

<br />

### **#5** Test your Settings

Now click on the Test Settings button, it should say that everything is good

[[images/overseerr/step5.png]]

If not, then the error message will tell you what to do.

<br />

### **#6** Save your Settings

Click on the "Save Changes" button at the bottom of the page to save the work we've done so far.

[[images/overseerr/step6.png]]

That's it, the bot should now be correctly connected to Overseerr!

<br />

# Configuring Extra Settings


## Configuring Permissions

### Default Overseerr User ID

Requestrr supports per user permission coming from Overseerr, this means that you can link all of your discord users to Overseerr users in order to manage your quotas/permissions/etc, in Overseerr, and the bot will respect those settings.

Whenever a request is made through the bot and the bot is unable to find a "linked" user, it will then use permissions from the Default Overseerr User ID configured in Requestrr's web portal.

First get the ID of your Overseerr user, this can be found by going into "Users" and clicking "Edit" on your selected user or simply clicking on the user.  The ID is found under their user-name at the top:

[[images/overseerr/perm_step1.png]]

When in the "Movies" or "TV Show" section, enter the ID into the "Default Overseerr User ID for requests":

[[images/overseerr/perm_step2.png]]

If you don't manually specify a default Overseerr User ID, then the bot will auto-approve all requests.

<br />

### How to link a discord user to an Overseerr user

#### **#1** Enable Developer Mode in Discord

Go into Discord and enable developer mode, to do this, go into "User Settings", "Advanced" under the "App Settings" section, from here, you can enable "Developer Mode":

[[images/overseerr/link_step1.png]]

<br />

#### **#2** Copy Discord User ID

Find the Discord user that you wish to link to Overseerr, right click their name in Discord and click "Copy User ID":

[[images/overseerr/link_step2.png]]

<br />

#### **#3** Paste User ID into Overseerr

For Seerr version `3.3.0` and above, you will need to enable the `Discord Notification Agent`, this is done first by going into `Settings`, `Notifications`, clicking the `Discord` section and making sure `Enable Agent` and `Enable Mentions` is ticked.  Without these settings, you cannot access the Discord Id section for each user.  You can disable these setting after setting/changing the Discord Id, but this will need to be done each time.  At the current time, `Webhook URL` is required, but you can fill this in with an invalid address such as `http://domain.fake` so this does not contain Discord.

Now go in Overseerr, create or go into "Edit Settings" for the user you want to connect, make sure you are on the "General" tab and paste the User ID that you got from Discord in the "Discord User ID" field:

[[images/overseerr/link_step3.png]]

Note: for Seerr version `3.3.0` and above, when in the user screen, you will need to go into the `Notifications` section and click on the `Discord` notification settings.  This will not show if the `Discord Notification Agent` is not enabled and/or `Mentions` is not enabled.  In here you can add multiple Discord Id's for that user as required, this will work with Requestrr version `2.1.10` and above.

[[images/overseerr/link_step3_b.png]]

<br />

#### **#4** Save the user

Click "Save Changes" down the bottom. <br />
That's it, now whenever that Discord user makes a request through the bot, the permissions/quotas you set for the Overseerr user will be applied.

<br />

## Enabling Issues submissions

Requestrr allows for the submission of "Issues" to Overseerr, this enables users to report issues with linked media. <br />
To do this simple enable "Use Issues" in the "Movies" or "TV Shows" section/s.

[[images/overseerr/issue_step1.png]]

Users will be able to submit issues using the ```/issue``` command.
Users will need to enter the category they wish to submit to with the media's name, e.g. ```/issue movie deadpool``` or ```/issue tv south park```. <br />
Upon submitting, the user will need to select from already managed media for any matching names to make sure the correct media is selected, then chose the type of issue, the user can make a submission and fill in a report of the issue.

[[images/overseerr/issue_step2.png]]

[[images/overseerr/issue_step3.png]]


Issues will be reported in Overseerr and can be viewed there.  <br />
**Note:** Issues do not link to the user who created the issue.

[[images/overseerr/issue_step4.png]]