# Table of Contents:

- [Creating a Webhook for the channel(s)](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#creating-a-webhook-for-the-channels)
- [Downloading the Siri Shortcuts](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#downloading-the-siri-shortcuts)
- [Configuring the Siri Shortcuts](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#configuring-the-siri-shortcuts)
- [Using the Siri shortcuts](https://github.com/darkalfx/requestrr/wiki/How-to-use-Apple's-Siri#using-the-siri-shortcuts)

## Creating a Webhook for the channel(s)
Open up Discord and find the server with the channel that you want to send the messages via Siri to, then create a webhook to that channel

![editchannel](https://i.imgur.com/g8dF4ZX.png)

Then 

![createwebhook](https://i.imgur.com/7fjAJaS.png)

Then **after saving** copy the webhook URL

![copywebhook](https://i.imgur.com/GThSWwt.png)

### Downloading the Siri Shortcuts
Now go on your Apple device and make sure that the **Allow Untrusted Shortcuts** settings is enabled
(This is found in Settings -> Shortcuts)

![allowuntrustedshortcuts](https://i.imgur.com/LeBy0qr.png)

Then download and install the following shortcuts:

[Click here to download the tv show Siri Shortcut](https://www.icloud.com/shortcuts/bc6febed7d184c0191e077bf740b3fb3)

[Click here to download the movie Siri Shortcut](https://www.icloud.com/shortcuts/c08e5d16e00d4e4c9a4b87a1983ff8fe)

## Configuring the Siri Shortcuts

Open the Siri Shortcut application and then click on the three little dots for the shortcut that you want to configure.

![configureshortcut](https://i.imgur.com/EEPlrmR.jpg)

Once opened, you'll have to add your discord webhook to the "Get Contents of URL" action 

![configurewebhook](https://i.imgur.com/uBNFwwr.jpg)

After you're done it should look like this

![configuredwebhook](https://i.imgur.com/E9ty6JU.jpg)

You have one URL to configure in the movie shortcut, but three URL to configure in the tv show shortcut.

**If you have changed the command or the command prefix for movie/tv in Discord, you will have to do additional configuration**

In the "Get Content of URL" action, click on "Show More" and go into the "Request Body -> Content" section and change the prefix/command to what you have configured in Discord

![configureprefixcommand](https://i.imgur.com/9Xtpeb8.jpg)

**Only change the prefix/command, changing anything else will break the shortcut**

### Using the Siri shortcuts

The first time you run either command, Siri will ask you to confirm that you want it to talk with Discord, simply press Yes/Ok, this will only happen the first time.

### Download Movie
Press the Siri button on your device and then either say or type "Download Movie"

Then when Siri asks you for the movie, say/type the full name of the movie. 

**I highly recommend always also saying/typing the year that the movie was released, ex: The Matrix 1999, this greatly improves accuracy.**


### Download Tv Show
Press the Siri button on your device and then either say or type "Download Tv Show"

Then when Siri asks you for the tv show name, say/type the full name of the tv show. 

Then say/select "All Seasons" to download all seasons, "Future Seasons" for future seasons or "One Season" for a specific season.

**I highly recommend always also saying/typing the year that the tv show was released, ex: House 2004, this greatly improves accuracy.**