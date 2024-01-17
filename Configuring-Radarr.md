Radarr can be used as a download client for Movies.

### Configuring Radarr

- [Connecting Requestrr to Radarr](https://github.com/thomst08/requestrr/wiki/Configuring-Radarr#connecting-requestrr-to-radarr)
- [Configuring Extra Settings](https://github.com/thomst08/requestrr/wiki/Configuring-Radarr#configuring-extra-settings)

## Connecting Requestrr to Radarr

### **#1** Select your Radarr version (version 3 or higher is recommended)
To find your version go in Radarr then in System->Status->About

![radarrversion](https://i.imgur.com/q3fuES1.png)

### **#2** Open Radarr in your browser, then go to in Radarr then Settings->General, then copy the API key

![copyradarrkey](https://i.imgur.com/xTfK16U.png)

### **#3** Then in Requestrr, paste the api key in the api key field.

![pasteapikey](https://i.imgur.com/BzivMFK.png)

### **#4** Enter the host or IP address for Radarr (without the http://)

![radarrhostname](https://i.imgur.com/kHZjV1x.png)

### **#5** Enter the base URL configured in Radarr, this is found in Radarr in Settings->General

![radarrbaseurl](https://i.imgur.com/9icIcp9.png)

Make sure that the base url is **exactly the same** in Requestrr as it is in Radarr.

![rebaseurl](https://i.imgur.com/Ecmjxt3.png)

### **#6** Now click on the Test Settings button, it should say that everything is good

![testsettings](https://i.imgur.com/VW3fZbj.png)

If not, then the error message will tell you what to do.

### **#7** Then click on all of the load buttons to load all of the different options from Radarr

![loadoptions](https://i.imgur.com/9OG0skV.png)

Then select the options that you want

### **#8** Click on the Save Changes button at the bottom of the page to save the work we've done so far

![savechanges](https://i.imgur.com/gkDLNs7.png)

That's it, the bot should now be correctly connected to Radarr!

## Configuring Extra Settings

### Automatically monitor newly added movies

Enabling this setting will automatically set requested movies as monitored in Radarr, meaning that eventually Radarr will automatically pick them up when new releases become available.

### Automatically search for movie when request is made

Enabling this setting will automatically search for requested movies so that they can be downloaded immediately.