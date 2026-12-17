# Configuring Sonarr

Sonarr can be used as a download client for TV Shows.

- [Connecting Requestrr to Sonarr](#connecting-requestrr-to-sonarr)
    1. [Find your Sonarr version](#1-find-your-sonarr-version)
    1. [Copy your Sonarr API key](#2-copy-your-sonarr-api-key)
    1. [Paste in your Sonarr API key](#3-paste-in-your-sonarr-api-key)
    1. [Enter your Sonarr Servers IP](#4-enter-your-sonarr-servers-ip)
    1. [Enter Sonarr base URL](#5-enter-sonarr-base-url)
    1. [Test your Settings](#6-test-your-settings)
    1. [Load your Sonarr Media Settings](#7-load-your-sonarr-media-settings)
    1. [Save your Settings](#8-save-your-settings)
- [Configuring Extra Settings](#configuring-extra-settings)
    - [Automatically monitor newly added tv shows](#automatically-monitor-newly-added-tv-shows)
    - [Automatically search for episodes when a request is made](#automatically-search-for-episodes-when-a-request-is-made)
    - [Automatically tag requests with Discord username](#automatically-tag-requests-with-discord-username)

<br />
<br />

# Connecting Requestrr to Sonarr

### **#1** Find your Sonarr version

To find your Sonarr version, open Sonarr and go to System->Status->About.  Keep Sonarr open in your browser.  This is important as Requestrr needs to know what version it is communicating with.  The correct version will need to be selected in the "TV Show" section of Requestrr.

**Note:** Version 4 or higher is recommend.

[[images/sonarr/step1.png]]

<br />

### **#2** Copy your Sonarr API key

On Sonarr, go to Settings->General, then copy the API key, you can click on the copy icon to quickly copy the key.

[[images/sonarr/step2.png]]

<br />

### **#3** Paste in your Sonarr API key
Open up Requestrrs web portal if not already open, go to "TV Shows" on the left-hand side and make sure your "Download Client" is set to "Sonarr".  Once done,  paste the API key into the "API Key" field.

[[images/sonarr/step3.png]]

<br />

### **#4** Enter your Sonarr Servers IP
Enter the host or IP address for Sonarr Server (without the http://). <br />
**Note:** If you are using Requestrr in a docker container, any localhost addresses will not work, you should use your servers local IP address in this situation (e.g. 192.168.0.10)

[[images/sonarr/step4.png]]

<br />

### **#5** Enter Sonarr base URL
If you use a base URL for Sonarr, you will need to specify this in Requestrr.  To find this setting in Sonarr, go into Settings->General

[[images/sonarr/step5-1.png]]

Go back into your Requestrr window and make sure that the base url is **exactly the same** in Requestrr as it is in Sonarr.  This setting can be blank if this is not used.

[[images/sonarr/step5-2.png]]

<br />

### **#6** Test your Settings

Now click on the Test Settings button, it should say that everything is good

[[images/sonarr/step6.png]]

If not, then the error message will tell you what to do.

<br />

### **#7** Load your Sonarr Media Settings
By default, Requestrr will have one category for TV Shows, you can edit this category and change the default settings for when a user requests a TV Show, such as the location where the movie is stored. <br />
If you would like multiple categories to store shows, you can edit/add new categories here.  Click the "Edit" button and edit each option for this category, you might need to click the load button next to a drop-down before all the options are ready.

[[images/sonarr/step7.png]]

<br />

### **#8** Save your Settings
Click on the "Save Changes" button at the bottom of the page to save the work we've done so far.

[[images/sonarr/step8.png]]

That's it, the bot should now be correctly connected to Sonarr!

<br />
<br />

# Configuring Extra Settings

### Automatically monitor newly added tv shows

This setting only affects the TV Show monitored status, the seasons will **always** be set be monitored in Sonarr.

Enabling this setting will automatically set requested tv shows as monitored in Sonarr, meaning that eventually Sonarr will automatically pick them up when new releases become available.

<br />

### Automatically search for episodes when a request is made

Enabling this setting will automatically search for **missing** episodes within a request so that they can be downloaded immediately.

<br />

### Automatically tag requests with Discord username

Enabling this setting will add a tag to each requested TV show in Sonarr with the Discord username of the person who requested it. This makes it easy to see who requested what, as TV shows can be filtered by tag in Sonarr.

The tag is named `requestrr-` followed by the Discord username in lower case, with any character that isn't a letter, number or `-` replaced by a `-` (e.g. the user `John_Doe` will get the tag `requestrr-john-doe`). The tag is created in Sonarr automatically the first time that user makes a request, and is added alongside any tags set on the category. If the TV show is already in Sonarr, its existing tags are kept. If the tag can't be created, the request will still go through, just without the tag.
