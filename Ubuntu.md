# Recommended usage for Ubuntu

## Hypothesis

* **YOURNAME**: is your user name on the linux machine
* **Pictures/wallpapers**: is the folder you want to keep your wallpapers in
* **Application/unsplash-wallpaper**: is where the application is located
* **/home/<YOURNAME>/bin/**: contains the files here under

## Shell files

### The wallpaper downloader

**~/bin/unsplash.sh**
```bash
#!/bin/bash

LOG=/tmp/unsplash-wallpaper.log
# get the gnome session pid
PID=$(pgrep gnome-sessions)
# find with the pid the DBUS_SESSION and get it for this user (this is a variable not available within the cron context)
export DBUS_SESSION_BUS_ADDRESS=$(grep -z DBUS_SESSION_BUS_ADDRESS /proc/$PID/environ|cut -d= -f2-)
# wait a bit
sleep 5
~/.nvm/versions/node/v8.7.0/bin/node /home/<YOURNAME>/Application/unsplash-wallpaper/cli.js -o 196673 >> $LOG
```

### The cleaner

*This code contains a **rm** watch out and use it wisely*

**~/bin/clean-unsplash.sh**

```bash
#!/bin/bash
find /home/<YOURNAME>/Pictures/wallpapers -type f -mmin +1000 -exec rm {}\;
```

## The settings

To set the settings (download path, images sizes,...) simply run this

```bash
/home/<YOURNAME>/Application/unsplash-wallpaper/cli.js --width 1920 --heigth 1080 -d /home/<YOURNAME>/Pictures/wallpapers/ --save-config
```

## The crontab

To edit the crontab, run ```crontab -e```

add the 2 following lines
```cron
# every 5 minutes
*/5 * * * * /home/<YOURNAME>/bin/unsplash.sh
# every 2 hours
31 */2 * * * /home/<YOURNAME>/bin/clean-unsplash.sh
```

