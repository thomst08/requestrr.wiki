# Configuring Bot Settings

- [Steps](#steps)
    1. [Open your Requestrr Web Portal](#1-open-your-requesterr-web-portal)
    1. [Click on "Chat Clients"](#2-click-on-chat-clients)
    1. [Open a new window to the Discord Developer Portal](#3-open-a-new-window-to-the-discord-developer-portal)
    1. [Copy the Application ID](#4-copy-the-application-id)
    1. [Paste in the Application ID](#5-paste-in-the-application-id)
    1. [Create the bot](#6-create-the-bot)
    1. [Enable the three "Privileged Gateway Intents"](#7-enable-the-three-privileged-gateway-intents)
    1. [Copy the bot token](#8-copy-the-bot-token)
    1. [Paste in the bot token](#9-paste-in-the-bot-token)
    1. [Test Bot Settings](#10-test-bot-settings)
    1. [Click "Save Changes"](#11-click-save-changes)
    1. [Create your Discord Server](#12-create-your-discord-server)
    1. [Copy the invite link](#13-copy-the-invite-link)
    1. [Go to the copied URL](#14-go-to-the-copied-url)
    1. [Add bot to your server](#15-add-bot-to-your-server)
    1. [Test the bot](#16-test-the-bot)
- [Creating custom language file](#creating-custom-language-file)


<br />

# Steps

### **#1** Open your [Requesterr Web Portal](http://localhost4545) 
Open your browser to access the web portal using [http://localhost:4545](http://localhost4545), then login.

<br />

### **#2** Click on "Chat Clients"
Click on the "Chat Clients" menu option on the left-hand side of the page:

[[images/discord_bot_setup/step2.png]]

<br />

### **#3** Open a new window to the [Discord Developer Portal](https://discordapp.com/developers/applications)
Keep the Requestrr web portal open and open a new browser window/tab to the [Discord Developer Portal](https://discordapp.com/developers/applications), log into your Discord account and create an application:

[[images/discord_bot_setup/step3.png]]

<br />

### **#4** Copy the Application ID
Once on the new page, enter a name for your bot and give it a icon if you chose to, once your ready, copy the application ID:

[[images/discord_bot_setup/step4.png]]

<br />

### **#5** Paste in the Application ID
Once copied, switch to the Requestrr web portal and paste the ID into the "Application Id" section found here:

[[images/discord_bot_setup/step5.png]]

<br />

### **#6** Create the bot
Switch back to the developer portal, click "Bot" on the left hand side and click "Add Bot".

[[images/discord_bot_setup/step6.png]]

<br />

### **#7** Enable the three "Privileged Gateway Intents"
Enable the following three "Privileged Gateway Intents" settings:

[[images/discord_bot_setup/step7.png]]

<br />

### **#8** Copy the bot token
Scroll back to the top of the page and click the "Copy" button to copy the bots token, if you need to regenerate the token, it can be done here:

[[images/discord_bot_setup/step8.png]]

<br />

### **#9** Paste in the bot token
Switch back to Requestrrs web portal and  paste in the token here:

[[images/discord_bot_setup/step9.png]]

<br />

### **#10** Test Bot Settings
Click on the "Test Settings" button, if you have done everything correctly, it will let you know your settings are valid as seen here:

[[images/discord_bot_setup/step10.png]]

If not, then the error message will tell you what to do.

<br />

### **#11** Click "Save Changes"
Click on the "Save Changes" button at the bottom of the page to save the work we've done so far.

[[images/discord_bot_setup/step11.png]]

<br />

### **#12** Create your Discord Server
Now create a new Discord server that you'll invite the bot to, go on Discord and click the "Add a Server" button.  If you have already set-up your Discord server, you can skip this step.

[[images/discord_bot_setup/step12.png]]

<br />

### **#13** Copy the invite link
Once you finished creating the new Discord server, go back to the Requestrr web portal and click on the "Copy Invite Link"

[[images/discord_bot_setup/step13.png]]

<br />

### **#14** Go to the copied URL
Paste the URL that you got from the "Copy Invite Link" button in your browser's URL bar.

If the button doesn't work, you can manually make the link yourself:
https://discord.com/api/oauth2/authorize?client_id=YOURAPPLICATIONID&permissions=522304&scope=bot%20applications.commands

Simply replace **YOURAPPLICATIONID** by the application id we made earlier.

If you instead choose to make your own link via the Discord Developer Portal make sure to give the bot the following permissions:

```
    Read Messages
    Embed Links
    Read Message History
    Use External Emojis
    Send Messages
    Manage Messages
    Mention @everyone
    Add Reactions
```

<br />

### **#15** Add bot to your server

Once the link opens, simply choose the discord server you created earlier to invite the bot into it:

[[images/discord_bot_setup/step15.png]]

### **#16** Test the bot

Now that the bot has joined your server, it's time to test the bot.

Type **/** in the chat and you should see a list of commands pop up, select **/ping** and press enter, and the bot should reply **Pong**

You're now ready to go back to the web portal and do the rest of the configuration in the TV Shows and Movie pages.



# Creating custom language file

Requestrr supports custom language files, these files need to be created and added to the ```locales``` folder.  Once done, the file will need to be selected in the "Chat clients" section.


To start, make a copy of a current lanaguage file located in the ```locales``` folder or [here](https://github.com/thomst08/requestrr/blob/master/Requestrr.WebApi/locales/english.json).  Rename this copy to an appropriate name, then edit this file (using Notepad, VSCode, etc). Make sure to only change the the text on the right-hand side and maintain the JSON struction.  See an example bellow:

```json
{
....
  "Discord.Command.Movie.Request.Title.Name": "text-for-requesting-movie",
  "Discord.Command.Movie.Request.Title.Description": "Test used for the description when requesting a movie",
....
}
```

If you are using docker, you will need to insert the new language file into the locales folder, this can be done with like the following example.

Assuming you have the follow folder setup for your Requestrr
```/opt/Requestrr/``` and in this folder, you have:
```
./config
./example.json
```

Resetup your docker container with an extra volumn:
```-v /opt/Requestrr/example.json:/root/locales/example.json```

Full example:
```
docker run -d
    -v /opt/Requestrr/config:/root/config
    -v /opt/Requestrr/example.json:/root/locales/example.json
    -p 4545:4545
    --restart=unless-stopped
    thomst08/requestrr
```
<br />

**Caution:** Using a custom langauge file is supported, however, your custom file will need contain all the most most recent propities from the your current build, if any propities is missing, this can result in an error when running Requestrr.