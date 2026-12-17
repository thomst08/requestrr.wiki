# Configuring Radarr

Radarr can be used as a download client for Movies.

- [Connecting Requestrr to Radarr](#connecting-requestrr-to-radarr)
    1. [Find your Radarr version](#1-find-your-radarr-version)
    1. [Copy your Radarr API key](#2-copy-your-radarr-api-key)
    1. [Paste in your Radarr API key](#3-paste-in-your-radarr-api-key)
    1. [Enter your Radarr Servers IP](#4-enter-your-radarr-servers-ip)
    1. [Enter Radarr base URL](#5-enter-radarr-base-url)
    1. [Test your Settings](#6-test-your-settings)
    1. [Load your Radarr Media Settings](#7-load-your-radarr-media-settings)
    1. [Save your Settings](#8-save-your-settings)
- [Configuring Extra Settings](#configuring-extra-settings)
    - [Automatically monitor newly added movies](#automatically-monitor-newly-added-movies)
    - [Automatically search for movie when request is made](#automatically-search-for-movie-when-request-is-made)
    - [Automatically tag requests with Discord username](#automatically-tag-requests-with-discord-username)

<br />
<br />

# Connecting Requestrr to Radarr

### **#1** Find your Radarr version

To find your version go in Radarr, then go into System->Status->About.  Keep Radarr open in your browser.  This is important as Requestrr needs to know what version it is communicating with, Radarr version 3 and above use API version 3, this needs to be selected in Requestrrs options, version 3 is default.<br />
**Note:** Version 3 or higher is recommended.

[[images/radarr/step1.png]]

<br />

### **#2** Copy your Radarr API key

On Radarr, go to Settings->General, then copy the API key, you can click on the copy icon to quickly copy the key.

[[images/radarr/step2.png]]

<br />

### **#3** Paste in your Radarr API key
Open up Requestrrs web portal if not already open, go to "Movies" on the left-hand side and make sure your "Download Client" is set to "Radarr". Once done, paste the API key in the "API Key" field.

[[images/radarr/step3.png]]

<br />

### **#4** Enter your Radarr Servers IP
Enter the host or IP address for your Radarr Server (without the http://). <br />
**Note:** If you are using Requestrr in a docker container, any localhost addresses will not work, you should use your servers local IP address in this situation (e.g. 192.168.0.10)

[[images/radarr/step4.png]]

<br />

### **#5** Enter Radarr base URL
If you use a base URL for Radarr, you will need to specify this in Requestrr.  To find this setting in Radarr, go into Settings->General

[[images/radarr/step5-1.png]]

Go back into your Requestrr window and make sure that the base url is **exactly the same** in Requestrr as it is in Radarr.  This setting can be blank if this is not used.

[[images/radarr/step5-2.png]]

<br />

### **#6** Test your Settings
Now click on the Test Settings button, it should say that everything is good.

[[images/radarr/step6.png]]

If not, then the error message will tell you what to do.

<br />

### **#7** Load your Radarr Media Settings
By default, Requestrr will have one category for movies, you can edit this category and change the default settings for when a user requests a movie such as the location where the movie is stored. <br />
If you would like multiple categories to store movies, you can edit/add new categories here.  Click the "Edit" button and edit each option for this category, you might need to click the load button next to a drop-down before all the options are ready.

[[images/radarr/step7.png]]

<br />

### **#8** Save your Settings
Click on the "Save Changes" button at the bottom of the page to save the work we've done so far.

[[images/radarr/step8.png]]

That's it, the bot should now be correctly connected to Radarr!

<br />
<br />

# Configuring Extra Settings


### Automatically monitor newly added movies

Enabling this setting will automatically set requested movies as monitored in Radarr, meaning that eventually Radarr will automatically pick them up when new releases become available.

<br />

### Automatically search for movie when request is made

Enabling this setting will automatically search for requested movies so that they can be downloaded immediately.

<br />

### Automatically tag requests with Discord username

Enabling this setting will add a tag to each requested movie in Radarr with the Discord username of the person who requested it. This makes it easy to see who requested what, as movies can be filtered by tag in Radarr.

The tag is named `requestrr-` followed by the Discord username in lower case, with any character that isn't a letter, number or `-` replaced by a `-` (e.g. the user `John_Doe` will get the tag `requestrr-john-doe`). The tag is created in Radarr automatically the first time that user makes a request, and is added alongside any tags set on the category. If the movie is already in Radarr, its existing tags are kept. If the tag can't be created, the request will still go through, just without the tag. <br />
**Note:** This setting is only available when using Radarr version 3 or higher.
