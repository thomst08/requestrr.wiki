# Configuring Lidarr

Lidarr can be used as a download client for Music.

- [Connecting Requestrr to Lidarr](#connecting-requestrr-to-lidarr)
    1. [Find your Lidarr version](#1-find-your-lidarr-version)
    1. [Copy your Lidarr API key](#2-copy-your-lidarr-api-key)
    1. [Paste in your Lidarr API key](#3-paste-in-your-lidarr-api-key)
    1. [Enter your Lidarr Servers IP](#4-enter-your-lidarr-servers-ip)
    1. [Enter Lidarr base URL](#5-enter-lidarr-base-url)
    1. [Test your Settings](#6-test-your-settings)
    1. [Load your Lidarr Media Settings](#7-load-your-lidarr-media-settings)
    1. [Save your Settings](#8-save-your-settings)
- [Configuring Extra Settings](#configuring-extra-settings)
    - [Automatically monitor newly added music](#automatically-monitor-newly-added-music)
    - [Automatically search for music when request is made](#automatically-search-for-music-when-request-is-made)
    - [Automatically tag requests with Discord username](#automatically-tag-requests-with-discord-username)

<br />
<br />

# Connecting Requestrr to Lidarr

### **#1** Find your Lidarr version

To find your version go in Lidarr, then go into System->Status->About.  Keep Lidarr open in your browser.  This is important as Requestrr needs to know what version it is communicating with, Lidarr version 1 and above use API version 1, this needs to be selected in Requestrrs options, version 1 is default.<br />
**Note:** Version 1 or higher is recommended.

[[images/lidarr/step1.png]]

<br />

### **#2** Copy your Lidarr API key

On Lidarr, go to Settings->General, then copy the API key, you can click on the copy icon to quickly copy the key.

[[images/lidarr/step2.png]]

<br />

### **#3** Paste in your Lidarr API key
Open up Requestrrs web portal if not already open, go to "Music" on the left-hand side and make sure your "Download Client" is set to "Lidarr". Once done, paste the API key in the "API Key" field.

[[images/lidarr/step3.png]]

<br />

### **#4** Enter your Lidarr Servers IP
Enter the host or IP address for your Lidarr Server (without the http://). <br />
**Note:** If you are using Requestrr in a docker container, any localhost addresses will not work, you should use your servers local IP address in this situation (e.g. 192.168.0.10)

[[images/lidarr/step4.png]]

<br />

### **#5** Enter Lidarr base URL
If you use a base URL for Lidarr, you will need to specify this in Requestrr.  To find this setting in Lidarr, go into Settings->General

[[images/lidarr/step5-1.png]]

Go back into your Requestrr window and make sure that the base url is **exactly the same** in Requestrr as it is in Lidarr.  This setting can be blank if this is not used.

[[images/lidarr/step5-2.png]]

<br />

### **#6** Test your Settings
Now click on the Test Settings button, it should say that everything is good.

[[images/lidarr/step6.png]]

If not, then the error message will tell you what to do.

<br />

### **#7** Load your Lidarr Media Settings
By default, Requestrr will have one category for music, you can edit this category and change the default settings for when a user requests music, such as the location where the music is stored. <br />
If you would like multiple categories to store music, you can edit/add new categories here.  Click the "Edit" button and edit each option for this category, you might need to click the load button next to a drop-down before all the options are ready.

[[images/lidarr/step7.png]]

<br />

### **#8** Save your Settings
Click on the "Save Changes" button at the bottom of the page to save the work we've done so far.

[[images/lidarr/step8.png]]

That's it, the bot should now be correctly connected to Lidarr!

<br />
<br />

# Configuring Extra Settings


### Automatically monitor newly added music

Enabling this setting will automatically set requested music as monitored in Lidarr, meaning that eventually Lidarr will automatically pick them up when new releases become available.

<br />

### Automatically search for music when request is made

Enabling this setting will automatically search for requested music so that they can be downloaded immediately.

<br />

### Automatically tag requests with Discord username

Enabling this setting will add a tag to each requested artist in Lidarr with the Discord username of the person who requested it. This makes it easy to see who requested what, as artists can be filtered by tag in Lidarr.

The tag is named `requestrr-` followed by the Discord username in lower case, with any character that isn't a letter, number or `-` replaced by a `-` (e.g. the user `John_Doe` will get the tag `requestrr-john-doe`). The tag is created in Lidarr automatically the first time that user makes a request, and is added alongside any tags set on the category. If the artist is already in Lidarr, its existing tags are kept. If the tag can't be created, the request will still go through, just without the tag.
