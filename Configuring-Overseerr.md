Overseerr can be used as a download client for both Movies and TV Shows.

### Configuring Overseerr

- [Connecting Requestrr to Overseerr](https://github.com/darkalfx/requestrr/wiki/Configuring-Overseerr#connecting-requestrr-to-overseerr)
- [Configuring Permissions](https://github.com/darkalfx/requestrr/wiki/Configuring-Overseerr#configuring-permissions)

## Connecting Requestrr to Overseerr

### **#1** Open Overseerr in your browser, then login, go to the Settings page and then make sure CSRF protection is **disabled**

![copyoverseerrcsrf](https://i.imgur.com/Js12SFQ.png)

This setting **must be disabled** for Requestrr to work.

### **#2** Still in Overseerr setting's page, copy the API key

![copyoverseerrapikey](https://i.imgur.com/Lk0SoNU.png)

### **#3** Then in Requestrr, paste the api key in the api key field.

![pasteapikey](https://i.imgur.com/7RSA6Ak.png)

### **#4** Enter the host or IP address for Overseerr (without the http://)

![overseerrhostname](https://i.imgur.com/zvWHad3.png)

### **#5** Now click on the Test Settings button, it should say that everything is good

![testsettings](https://i.imgur.com/VW3fZbj.png)

If not, then the error message will tell you what to do.

### **#6** Click on the Save Changes button at the bottom of the page to save the work we've done so far

![savechanges](https://i.imgur.com/gkDLNs7.png)

That's it, the bot should now be correctly connected to Overseerr!

## Configuring Permissions

### Default Overseerr User ID

Requestrr supports per user permission coming from Overseerr, this means that you can link all of your discord users to Overseerr users in order to manage your quotas/permissions/etc in Overseerr, and the bot will respect those settings.

Whenever a request is made through the bot and the bot is unable to find a "linked" user, it will then use permissions from the Default Overseerr User ID configured in Requestrr's web portal.

First get the User ID in Overseerr of the user you want to use the permissions from:

![defaultapiuser](https://i.imgur.com/FDOZJds.png)

Then write the user ID in requestrr here:

![defaultapiuser](https://i.imgur.com/Qd5MpuX.png)

If you don't manually specify a default Overseerr User ID, then the bot will auto-approve all requests.

### How to link a discord user to an Overseerr user

**#1** Go in Discord enable developer mode:

![developermode](https://i.imgur.com/ldS8q9k.png)

**#2** Find the discord that you wish to link to Overseerr, right click his name in discord and click Copy ID:

![copyid](https://i.imgur.com/EGhFsXj.png)

**#3** Now go in Overseerr, create a new user, then go into that user's Notification Preferences and paste the ID that you got from discord in the discord field:

![overseerrdiscordid](https://i.imgur.com/RohuSPU.png)

**#4** Save the user

That's it, now whenever that discord user makes a request through the bot, the permissions/quotas you set for the Overseerr user will be applied.