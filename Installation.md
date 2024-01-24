# Table of Contents:

- [Unraid](https://github.com/thomst08/requestrr/wiki/Installation#unraid)
- [Docker](https://github.com/thomst08/requestrr/wiki/Installation#docker)
- [Linux](https://github.com/thomst08/requestrr/wiki/Installation#linux)
- [Windows](https://github.com/thomst08/requestrr/wiki/Installation#windows)
- [macOS](https://github.com/thomst08/requestrr/wiki/Installation#macos)

<br />

## Unraid
Install the [Unraid Communication Applications Plugin](https://forums.unraid.net/topic/38582-plug-in-community-applications/), then inside the plugin search for Requestrr and then click download.

### Updating for Unraid
Unraid should automatically detect that updates are available and present you with an update button to click on.
Some users have reported that sometimes it takes a while for Unraid to realize that's an update, apparently restarting Unraid fixes it.

<br />

## Docker
Make sure that you've installed [docker](https://docs.docker.com/install/) on your computer, then install Requestrr via docker by typing the following command:

```
docker run -d \
  --name requestrr \
  -p 4545:4545 \
  -v path to config:/root/config \
  --restart=unless-stopped \
  thomst08/requestrr
```

Make sure to replace the **path to config** by the path on your computer where you wish to store Requestrr's configuration, failure to do this will result in a **loss of all settings** whenever you will update Requestrr.

Then open [http://localhost:4545](http://localhost4545) in your browser to access the web portal.

### For Docker-Compose

A docker-compose file is provided [here](https://github.com/thomst08/requestrr/blob/master/Requestrr.WebApi/docker-compose.yml), make sure to make sure to replace the **path to config** before running the script.

### Updating for Docker

To update Requestrr once it's been installed via docker, type in the following commands: (Might need to add ```sudo``` for Unix based Operating Systems)

    docker kill requestrr
    docker rm requestrr
    docker pull thomst08/requestrr

Then run the docker command shown in the docker installation section to re-install Requestrr.

**Note:** Requestrr can be set-up to update automatically using services designed to monitor docker containers such as [WatchTower](https://containrrr.dev/watchtower/)

<br />

## Linux

Requestrr is a .NET project, before you can run it on your system, make sure at least .NET 6 runtime is installed. (.NET 8 can be found [here](https://dotnet.microsoft.com/download/dotnet/8.0)).

Download the latest version of Requestrr [here](https://github.com/thomst08/requestrr/releases/latest).
Extract the zip file into your target directory then start the bot using `./Requestrr.WebApi`.
Make sure to set update the permissions on the files, you will need to make sure you set the execute permission to Requestrr before it can run it.
You can download, extract and set permissions with the following example commands, you will need to modify them to suit your needs.
```
wget https://github.com/thomst08/requestrr/releases/download/{url to latest file}.zip
unzip ./requestrr-linux-{arch}.zip
chmod -R +X ./requestrr-linux-{arch}/
chmod +x ./requestrr-linux-{arch}/Requestrr.WebApi
cd ./requestrr-linux-{arch}
./Requestrr.WebApi
```

Optionally, you can use the ```tar.gz``` file to extract Requestrr, these files already have the correct permissions applied and only need to be extracted and run, an example of these commands is bellow.

```
tar -xzvf ./requestrr-linux-{arch}.tar.gz
cd ./requestrr-linux-{arch}
./Requestrr.WebApi
```

Then open [http://localhost:4545](http://localhost:4545) in your browser to access the web portal.

### Auto-Start on Linux

Follow the instructions to download Requestrr from above, once you have download the folders onto your computer, you will need to move the program into the ```/opt``` folder, you will also need to setup a user for Requestrr to run in, this could be root, however, it is recommended to setup it's own user. The following commands will guide you through this process, you may need to use ```sudo``` with these commands as you will need root access.

```
mv ./requestrr-linux-{arch} /opt/Requestrr
adduser --system --group --no-create-home requestrr
chown requestrr:requestrr -R /opt/Requestrr
chmod -R +X /opt/Requestrr/
chmod +x /opt/Requestrr/Requestrr.WebApi
```

Create a new file called ```requestrr.service``` inside of ```/etc/systemd/system``` then copy this content inside of the file:
```
[Unit]
Description=Requestrr Daemon
After=syslog.target network.target

[Service]
User=requestrr
Group=requestrr
Type=simple
WorkingDirectory=/opt/Requestrr
ExecStart=/opt/Requestrr/Requestrr.WebApi
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then open the terminal and execute the following commands
```
systemctl enable requestrr.service
systemctl start requestrr.service
```

To check the status of the service you can use the following command

```
systemctl status requestrr.service
```

### Updating for Linux

Make sure that you have stopped Requestrr, then download the latest version of Requestrr [here](https://github.com/thomst08/requestrr/releases) and then extract it over your current installation folder, when it asks if you want to overwrite files, choose to overwrite all files (you will not lose any settings) then start Requestrr again.

**Note:** make sure when applying the new files, any permissions you have set are reapplied as they can be lost during this process.  This can be done using the ```chmod``` commands from the install process.

<br />

## Windows

Requestrr is a .NET project, before you can run it on your system, make sure at least .NET 6 runtime is installed. (.NET 8 can be found [here](https://dotnet.microsoft.com/download/dotnet/8.0)).

Download the latest version of Requestrr [here](https://github.com/thomst08/requestrr/releases/latest).
Extract the zip file into your target directory then run ```Requestrr.WebApi.exe``` to start the bot.

Then open [http://localhost:4545](http://localhost:4545) in your browser to access the web portal.

### Updating for Windows

Make sure that you have stopped Requestrr, then download the latest version of Requestrr [here](https://github.com/thomst08/requestrr/releases/latest) and then extract it over your current installation folder, when it asks if you want to overwrite files, choose to overwrite all files (you will not lose any settings) then start Requestrr again.  Make sure the new files are set to the correct user and the program has the execution permission

<br />

## macOS

Requestrr is a .NET project, before you can run it on your system, make sure at least .NET 6 runtime is installed. (.NET 8 can be found [here](https://dotnet.microsoft.com/download/dotnet/8.0)).

Download the latest version of Requestrr [here](https://github.com/thomst08/requestrr/releases/latest).
Extract the zip (or tar.gz) file into your target directory then start the bot using `./Requestrr.WebApi`.
You may need to set the permissions to the program before you run it, if you extracted the program to you ```Applications`` folder, use the following command.
```
chmod -R +x /Applications/requestrr-osx-x64
```

**Note:** This command may need to be ran with ```sudo```


Then open [http://localhost:4545](http://localhost:4545) in your browser to access the web portal.

### Updating for macOS

Make sure that you have stopped Requestrr, then download the latest version of Requestrr [here](https://github.com/thomst08/requestrr/releases/latest) and then extract it over your current installation folder, when it asks if you want to overwrite files, choose to overwrite all files (you will not lose any settings) then start Requestrr again.

After extracting the files, you may need to rerun the same permission command above.