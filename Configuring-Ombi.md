# Configuring Ombi

Ombi can be used as a download client for both Movies and TV Shows.

- [Connecting Requestrr to Ombi](#connecting-requestrr-to-ombi)
    1. [Check your Ombi Version](#1-check-your-ombi-version)
    1. [Copy your Ombi API Key](#2-copy-your-ombi-api-key)
    1. [Paste API Key into Requestrr](#3-paste-api-key-into-requestrr)
    1. [Enter your Ombi Servers IP](#4-enter-your-ombi-servers-ip)
    1. [Enter Ombi base URL](#5-enter-ombi-base-url)
    1. [Test your Settings](#6-test-your-settings)
    1. [Save your Settings](#7-save-your-settings)
- [Configuring Permissions](#configuring-permissions)
    - [Default API User](#default-api-user)
    - [How to link a discord user to an Ombi user](#how-to-link-a-discord-user-to-an-ombi-user)
        1. [Enable Developer Mode in Discord](#1-enable-developer-mode-in-discord)
        1. [Copy Discord User ID](#2-copy-discord-user-id)
        1. [Paste User ID into Ombi](#3-paste-user-id-into-ombi)
        1. [Save the user](#4-save-the-user)
    - [Enabling Issues submissions](#enabling-issues-submissions)

<br />
<br />

## Connecting Requestrr to Ombi

### **#1** Check your Ombi Version

Check your version of Ombi, currently version 4 is recommended, however, Requestrr supports version 3 and 4. To find your Ombi version go in to Ombi, then click on "Settings" on the menu.  (**Note:** If you do not see your version, you may need to click on "System" and "About")

[[images/ombi/step1.png]]

<br />

### **#2** Copy your Ombi API Key

Open Ombi in your browser, once you have logged in, go into "Settings", click on "Configuration" and then "General". <br />
Copy the API key in the "API Key" text-box.

[[images/ombi/step2.png]]

<br />

### **#3** Paste API Key into Requestrr

Open Requstrr, go into the  section you would like to connect Ombi to ("Movie" or "TV Show"), select "Ombi" in the "Download Client", paste the API key in the "API Key" field.

[[images/ombi/step3.png]]

<br />

### **#4** Enter your Ombi Servers IP

Enter the host or IP address for Ombi Server (without the http://). <br />
**Note:** If you are using Requestrr in a docker container,  any localhost addresses will not work, you should use your servers local IP address in this situation (e.g. 192.168.0.10)

[[images/ombi/step4.png]]

<br />

### **#5** Enter Ombi base URL
If you use a base URL for Ombi, you will need to specify this in Requestrr.  To find this setting in Ombi, go into Settings->Configuration->General.

[[images/ombi/step5-1.png]]

Go back into your Requestrr window and make sure that the base url is **exactly the same** in Requestrr as it is in Ombi.  This setting can be blank if this is not used.

[[images/ombi/step5-2.png]]

<br />

### **#6** Test your Settings
Now click on the Test Settings button, it should say that everything is good.

[[images/ombi/step6.png]]

If not, then the error message will tell you what to do.

<br />

### **#7** Save your Settings
Click on the "Save Changes" button at the bottom of the page to save the work we've done so far.

[[images/ombi/step7.png]]

That's it, the bot should now be correctly connected to Ombi!

<br />
<br />

# Configuring Permissions

## Default API User

Requestrr supports per user permission and roles coming from Ombi, this means that you can link all of your discord users to Ombi users in order to manage your quotas/roles/etc in Ombi, and the bot will respect those settings.

Whenever a request is made through the bot and the bot is unable to find a "linked" user, it will then use permissions from the Default Api User configured in Requestrr's web portal.

[[images/ombi/default-user.png]]

If you don't manually specify a default api user, then the bot will auto-approve all requests.

<br />

## How to link a discord user to an Ombi user

### **#1** Enable Developer Mode in Discord

Go into Discord and enable developer mode, to do this, go into "User Settings", "Advanced" under the "App Settings" section, from here, you can enable "Developer Mode":

[[images/ombi/link_step1.png]]

<br />

### **#2** Copy Discord User ID

Find the Discord user that you wish to link to Ombi, right click their name in Discord and click "Copy User ID":

[[images/ombi/link_step2.png]]

<br />

### **#3** Paste User ID into Ombi

Now go in Ombi, create or go into "Edit" for the user you want to connect, paste the User ID that you got from Discord in the "Discord" field under "Notification Preferences":

[[images/ombi/link_step3.png]]

<br />

### **#4** Save the user

Click the "Update" or "Create" (for a new user) button down the bottom. <br />
That's it, now whenever that discord user makes a request through the bot, the permissions/quotas you set for the Ombi user will be applied.

<br />

## Enabling Issues submissions

Before enabling issues, make sure to enable issues in Ombi and create categories for issues to be submitted to.

This can be done by going into Setting -> Configuration -> Issues. <br />
Make sure Issues is "Enabled" and add your custom categories in the "Add Category" section.

[[images/ombi/issue_setup1.png]]

[[images/ombi/issue_setup2.png]]

Requestrr allows for the submission of "Issues" to Ombi, this enables users to report issues with linked media. <br />
To do this simple enable "Use Issues" in the "Movies" or "TV Shows" section/s.

[[images/ombi/issue_step1.png]]

Users will be able to submit issues using the ```/issue``` command.
Users will need to enter the category they wish to submit to with the media's name, e.g. ```/issue movie deadpool``` or ```/issue tv south park```. <br />
Upon submitting, the user will need to select from already managed media for any matching names to make sure the correct media is selected, then chose the type of issue, the user can make a submission and fill in a report of the issue.

[[images/ombi/issue_step2.png]]

[[images/ombi/issue_step3.png]]


Issues will be reported in Ombi and can be viewed there. <br />
**Note:** Due to an issue, some movies or TV shows may not link correctly in Ombi, this is due to movies or shows not being linked correctly in Ombi, this appears to only effect TV shows, and does not stop the issue showing in "Issues" section, it may however, not be on the show/movie page when viewing the media.

[[images/ombi/issue_step4.png]]

[[images/ombi/issue_step5.png]]