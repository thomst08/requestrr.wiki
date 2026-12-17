# Configuring Seerr

Seerr can be used as a download client for both Movies and TV Shows.

- [Connecting Requestrr to Seerr](#connecting-requestrr-to-seerr)
    1. [Disable CSRF in Seerr](#1-disable-csrf-in-seerr)
    1. [Copy your Seerr API Key](#2-copy-your-seerr-api-key)
    1. [Paste in your Seerr API Key](#3-paste-in-your-seerr-api-key)
    1. [Enter your Seerr Servers IP](#4-enter-your-seerr-servers-ip)
    1. [Test your Settings](#5-test-your-settings)
    1. [Save your Settings](#6-save-your-settings)
- [Configuring Extra Settings](#configuring-extra-settings)
    - [Configuring Permissions](#configuring-permissions)
        - [Default Seerr User ID](#default-seerr-user-id)
        - [How to link a discord user to an Seerr user](#how-to-link-a-discord-user-to-an-seerr-user)
            1. [Enable Developer Mode in Discord](#1-enable-developer-mode-in-discord)
            1. [Copy Discord User ID](#2-copy-discord-user-id)
            1. [Paste User ID into Seerr](#3-paste-user-id-into-seerr)
            1. [Save the user](#4-save-the-user)
    - [Enabling Issues submissions](#enabling-issues-submissions)
    - [Enabling approval and denying requests](#enabling-approval-and-denying-requests)

<br />
<br />

# Connecting Requestrr to Seerr

### **#1** Disable CSRF in Seerr

CSRF in Seerr needs to be disabled for Requestrr to fully interact with Overseer, to do this, open Seerr in your browser, then login. <br />
Go to the Settings page and then make sure CSRF protection is **disabled**

[[images/seerr/step1.png]]

<br />

### **#2** Copy your Seerr API Key

Before closing Seerr, copy the API key found in the settings page.

[[images/seerr/step2.png]]

<br />

### **#3** Paste in your Seerr API Key

Open Requstrr, go into the  section you would like to connect Seerr to ("Movie" or "TV Show"), select "Seerr" in the "Download Client", paste the API key in the "API Key" field.

[[images/seerr/step3.png]]

<br />

### **#4** Enter your Seerr Servers IP

Enter the host or IP address for Seerr Server (without the http://). <br />
**Note:** If you are using Requestrr in a docker container,  any localhost addresses will not work, you should use your servers local IP address in this situation (e.g. 192.168.0.10)

[[images/seerr/step4.png]]

<br />

### **#5** Test your Settings

Now click on the Test Settings button, it should say that everything is good

[[images/seerr/step5.png]]

If not, then the error message will tell you what to do.

<br />

### **#6** Save your Settings

Click on the "Save Changes" button at the bottom of the page to save the work we've done so far.

[[images/seerr/step6.png]]

That's it, the bot should now be correctly connected to Seerr!

<br />

# Configuring Extra Settings


## Configuring Permissions

### Default Seerr User ID

Requestrr supports per user permission coming from Seerr, this means that you can link all of your discord users to Seerr users in order to manage your quotas/permissions/etc, in Seerr, and the bot will respect those settings.

Whenever a request is made through the bot and the bot is unable to find a "linked" user, it will then use permissions from the Default Seerr User ID configured in Requestrr's web portal.

First get the ID of your Seerr user, this can be found by going into "Users" and clicking "Edit" on your selected user or simply clicking on the user.  The ID is found under their user-name at the top:

[[images/seerr/perm_step1.png]]

When in the "Movies" or "TV Show" section, enter the ID into the "Default Seerr User ID for requests":

[[images/seerr/perm_step2.png]]

If you don't manually specify a default Seerr User ID, then the bot will auto-approve all requests.

<br />

### How to link a discord user to an Seerr user

#### **#1** Enable Developer Mode in Discord

Go into Discord and enable developer mode, to do this, go into "User Settings", "Advanced" under the "App Settings" section, from here, you can enable "Developer Mode":

[[images/seerr/link_step1.png]]

<br />

#### **#2** Copy Discord User ID

Find the Discord user that you wish to link to Seerr, right click their name in Discord and click "Copy User ID":

[[images/seerr/link_step2.png]]

<br />

#### **#3** Paste User ID into Seerr

For Seerr version `3.3.0` and above, you will need to enable the `Discord Notification Agent`, this is done first by going into `Settings`, `Notifications`, clicking the `Discord` section and making sure `Enable Agent` and `Enable Mentions` is ticked.  Without these settings, you cannot access the Discord Id section for each user.  You can disable these setting after setting/changing the Discord Id, but this will need to be done each time.  At the current time, `Webhook URL` is required, but you can fill this in with an invalid address such as `http://domain.fake` so this does not contain Discord.

Now go in Seerr, create or go into "Edit Settings" for the user you want to connect, make sure you are on the "General" tab and paste the User ID that you got from Discord in the "Discord User ID" field:

[[images/seerr/link_step3.png]]

Note: for Seerr version `3.3.0` and above, when in the user screen, you will need to go into the `Notifications` section and click on the `Discord` notification settings.  This will not show if the `Discord Notification Agent` is not enabled and/or `Mentions` is not enabled.  In here you can add multiple Discord Id's for that user as required, this will work with Requestrr version `2.1.10` and above.

[[images/seerr/link_step3_b.png]]

<br />

#### **#4** Save the user

Click "Save Changes" down the bottom. <br />
That's it, now whenever that Discord user makes a request through the bot, the permissions/quotas you set for the Seerr user will be applied.

<br />

## Enabling Issues submissions

Requestrr allows for the submission of "Issues" to Seerr, this enables users to report issues with linked media. <br />
To do this simple enable "Use Issues" in the "Movies" or "TV Shows" section/s.

[[images/seerr/issue_step1.png]]

Users will be able to submit issues using the ```/issue``` command.
Users will need to enter the category they wish to submit to with the media's name, e.g. ```/issue movie deadpool``` or ```/issue tv south park```. <br />
Upon submitting, the user will need to select from already managed media for any matching names to make sure the correct media is selected, then chose the type of issue, the user can make a submission and fill in a report of the issue.

[[images/seerr/issue_step2.png]]

[[images/seerr/issue_step3.png]]


Issues will be reported in Seerr and can be viewed there.  <br />
**Note:** Issues do not link to the user who created the issue.

[[images/seerr/issue_step4.png]]


<br />

## Enabling approval and denying requests

Requestrr (as of version 2.1.11) allows the approval or denying of requests made to Seerr can be done through Requestrr.
A notification can be sent to a channel on your Discord server and using the attached reactions to the post allows an admin (a Discord user with a set role) to approve or deny the request, this will appove the request or not on Seerr.

To set this up, go into the `Chat clients` section in the admin portal and enable option in the `Discord request approval settings` section.  You will need to enter a `Admin role ids for approvals` and `Admin channel ids for request`.

- `Admin role ids for approvals` sets what user can approve a request, multiple roles can be listed and only one needs to match the user for their approval to be considered.
- `Admin channel ids for request` sets the channel for where the notificiations will be sent.

You can also change the emoji's used for approving or denying a request.

Enabling `Delete the admin channel message once a request is approved or denied` will remove the request from the admin channel(s) once it has been approved or denied, keeping the channel clear of finished requests. The requester's own message is not deleted and will still show if their request was approved or denied. If the message can't be deleted for any reason, it will be updated as normal instead.

If request approval is turned off again, the bot stops checking pending requests with Seerr and ignores any reactions to request messages, new pending requests will no longer show the approve/deny reactions. Requests that were still waiting are remembered for 7 days in case approval is turned back on, after that they are forgotten.

[[images/seerr/approval_step1.png]]