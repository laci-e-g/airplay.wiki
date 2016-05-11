## raspi B+ airplay

### -Shairport

### 1. install on sd-card

`diskutil list`

`diskutil unmountDisk /dev/disk2`

`sudo dd if=/Users/user/Downloads/raspbian-jessie-lite.img of=/dev/disk2 bs=1m`

### 2. Login

user : pi

Passwort : raspberry

### 3. Install

login as root

`sudo su -`

update and upgrade :)

`apt-get update && apt-get upgrade`

Analog Klinke 

`amixer cset numid=3 1`

Debian/Raspbian users can get the basics with 

`aptitude install git libao-dev libssl-dev libcrypt-openssl-rsa-perl libio-socket-inet6-perl libwww-perl avahi-utils`

Clone from github repository

`git clone https://github.com/abrasive/shairport.git`

`cd shairport `
    
`make install `    

`cp shairport.init.sample /etc/init.d/shairport `    

`cd /etc/init.d `    

`chmod a+x shairport `    

`update-rc.d shairport defaults`    

### 4. Edit rooms

`nano /etc/init.d/shairport`

`DAEMON_ARGS=”-w $PIDFILE -a Room-7 -p <passwort>”`

### 5. Start Shairport

service shairport start