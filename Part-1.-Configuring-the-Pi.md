## Step 1: Check OS
To make sure that your Pi is ready to work with the Matrix Creator, check to see if it's running Raspbian. Enter the following in the Pi's command line:
```
cat /etc/os-release
```
You should see an output similar to the following:
```
PRETTY_NAME="Raspbian GNU/Linux 8 (jessie)"
NAME="Raspbian GNU/Linux"
VERSION_ID="8"
VERSION="8 (jessie)"
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```
All you need to check for is "Raspbian" on that first line. If it's something different, go download Raspbian and follow [these instructions](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) to install it.

## Step 2: Install NodeJS
