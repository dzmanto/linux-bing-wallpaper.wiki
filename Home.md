# Welcome to the linux-bing-wallpaper wiki!

## Dependencies
### Essential
linux-bing-wallpaper requires [curl](https://curl.haxx.se/docs/httpscripting.html). [Curl](https://curl.haxx.se/docs/httpscripting.html) is a nice command line utility that downloads files such as .jpg wallpaper files from bing. You may install [curl](https://curl.haxx.se/docs/httpscripting.html) in Debian-based distros such as Ubuntu via
```
sudo apt-get update
sudo apt-get install curl
```
### Image annotation
linux-bing-wallpaper depends on [imagemagick](http://www.imagemagick.org/script/index.php) in order to annotate images. You may install [imagemagick](http://www.imagemagick.org/script/index.php) in Debian-based distros such as Ubuntu via
```
sudo apt-get update
sudo apt-get install imagemagick --fix-missing
```
### KDE
linux-bing-wallpaper depends on xdotool and on gettext to set wallpapers in [KDE](https://www.kde.org/).
Get xdotool and gettext in Debian-based distros such as Ubuntu via
```
sudo apt-get update
sudo apt-get install xdotool
sudo apt-get install gettext
```