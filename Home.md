# Welcome to the linux-bing-wallpaper wiki!

## Dependencies
### Essential
linux-bing-wallpaper requires [curl](https://curl.haxx.se/docs/httpscripting.html). [Curl](https://curl.haxx.se/docs/httpscripting.html) is a nice command line utility that downloads files such as .jpg wallpaper files from bing. In [Debian](https://www.debian.org/)-based distros such as [Ubuntu](https://www.ubuntu.com/) you may install [curl](https://curl.haxx.se/docs/httpscripting.html) via
```
sudo apt-get update
sudo apt-get install curl
```
### Image annotation
linux-bing-wallpaper depends on [imagemagick](http://www.imagemagick.org/script/index.php) in order to annotate images. In [Debian](https://www.debian.org/)-based distros such as [Ubuntu](https://www.ubuntu.com/) you may install [imagemagick](http://www.imagemagick.org/script/index.php) via
```
sudo apt-get update
sudo apt-get install imagemagick --fix-missing
```
### KDE
linux-bing-wallpaper for [KDE](https://www.kde.org/) depends on xdotool and on gettext.
In [Debian](https://www.debian.org/)-based distros such as [Ubuntu](https://www.ubuntu.com/) you may install xdotool and gettext via
```
sudo apt-get update
sudo apt-get install xdotool
sudo apt-get install gettext
```

### XFCE
linux-bing-wallpaper for [xfce](http://xfce.org/) depends on xconf-query.
In [Debian](https://www.debian.org/)-based distros such as [Ubuntu](https://www.ubuntu.com/) you may install xconf-query via
```
sudo apt-get update
sudo apt-get install xfconf
```

## Automated startup
I made a script [crontab_install.sh](https://github.com/dzmanto/linux-bing-wallpaper/blob/master/crontab_install.sh) available to facilitate automation of linux-bing-wallpaper. The script adds an entry to your crontab. With that entry, linux-bing-wallpaper will be launched at machine startup. To make that crontab entry, download and save [crontab_install.sh](https://github.com/dzmanto/linux-bing-wallpaper/blob/master/crontab_install.sh). You may then invoke [crontab_install.sh](https://github.com/dzmanto/linux-bing-wallpaper/blob/master/crontab_install.sh) via
```
chmod +x crontab_install.sh
./crontab_install.sh
rm crontab_install.sh
```
You may check the result and run
```
crontab -l
```
The result should read
```
@reboot /usr/bin/bing_wallpaper.sh
```

## Delete automated startup
Automated startup can be reversed via [crontab_remove.sh](https://github.com/dzmanto/linux-bing-wallpaper/blob/master/crontab_remove.sh). The script deletes an entry from your crontab. Without that entry, linux-bing-wallpaper will no longer be launched at machine startup. To remove that crontab entry, download and save [crontab_remove.sh](https://github.com/dzmanto/linux-bing-wallpaper/blob/master/crontab_remove.sh). You may then invoke [crontab_remove.sh](https://github.com/dzmanto/linux-bing-wallpaper/blob/master/crontab_remove.sh) via
```
chmod +x crontab_remove.sh
./crontab_remove.sh
rm crontab_remove.sh
```
You may check the result and run
```
crontab -l
```
The result should be an empty line.