# Build WordPress
Follow this guide to build an OpenLiteSpeed WordPress image/template/snapshot.

## Build Process
### Launch a Server
Choose the Long Term Support version for the base image, e.g. Ubuntu 18.04.

Select a basic plan from the cloud platform.

### Install OLS + WordPress
You can use a single command to install WordPress easily. It is totally free and does not require any kind of license.
``` bash
bash <( curl -sk https://raw.githubusercontent.com/litespeedtech/ls-cloud-image/master/Setup/wpimgsetup.sh )
```

This installation may take around 7~10 minutes to finish. 

### Set up Welcome Banner 
This is just a basic SSH console welcome message template. Update the content if you need to. This banner will do the following: 

* Check the public IP address

* Display how to get panel login access
 
* Display how to get SQL access

For Ubuntu/Debian: 
``` bash
curl -s https://raw.githubusercontent.com/litespeedtech/ls-cloud-image/master/Banner/wordpress \
-o /etc/update-motd.d/99-one-click
```
``` bash
chmod +x /etc/update-motd.d/99-one-click
```

For CentOS: 
``` bash
curl -s https://raw.githubusercontent.com/litespeedtech/ls-cloud-image/master/Banner/wordpress \
-o /etc/profile.d/99-one-click.sh
```
``` bash
chmod +x /etc/update-motd.d/99-one-click.sh
```
``` bash
systemctl restart sshd
```

> Please verify the `MYIP` method captures the right IP for you

### Install Upgrade Script
This script provides the system autoupdate function. 
``` bash
curl -s https://raw.githubusercontent.com/litespeedtech/ls-cloud-image/master/Setup/domainsetup.sh \
-o /opt/domainsetup.sh
```
``` bash
chmod +x /opt/domainsetup.sh
```

### Install Launch script
This script will do the following: 

* Regenerate SSL Certificate
 
* Regenerate phpMyAdmin key
 
* Regenerate SQL password

* Clean up passwords

* Clean up SSH keys

* Clean up logs

``` bash
curl -s https://raw.githubusercontent.com/litespeedtech/ls-cloud-image/master/Cloud-init/launch.sh \
-o /opt/launch.sh 
```
``` bash 
chmod +x /opt/launch.sh 
```
If you are ready to clean up all logs, SSH access and set up the initial cloud script, then run
``` bash
/opt/launch.sh
```

> This step may clean up all SSH access methods, which means once you exit the server, you will not be able to SSH back


### Clean History Log
``` bash
history -c
```

### Remove Data (Optional)

To make the banner cleaner, you can remove some existing messages from it:

For Ubuntu/Debian: 
``` bash
rm -f /etc/update-motd.d/00-header
rm -f /etc/update-motd.d/10-help-text
rm -f /etc/update-motd.d/50-landscape-sysinfo
rm -f /etc/update-motd.d/51-cloudguest
```

### Test (Optional)
There are many functions on the WordPress image. You can try some basic tests to make sure the important functions are working fine. For example:

* Build an image via the cloud platform's build function

* Launch a new server with same image you just built 

* Check if both the `.db_password` and `.litespeed_password` files generated on root or the `/home/ubuntu` folder correctly

* Visit the IP on the Browser, and you should see a LiteSpeed Landing Page

* SSH into server, you should now be able to install the wordpress from browser

* Confirm page has a cache hit on it


## Maintenance
1. Launch the server from the snapshot/template/image
2. Upgrade system packages,
    * For Ubuntu: 
``` bash 
apt-get update
apt-get -y upgrade
apt-get -y dist-upgrade
apt-get autoremove -y
```
    * For CentOS: 
``` bash 
yum update -y
```
3. Upgrade WordPress and Plugins
``` bash 
bash <( curl -sk https://raw.githubusercontent.com/litespeedtech/ls-cloud-image/master/Maintain/wordpress-upgrade.sh )
```
4. [Install Launch script](#install-launch-script)
5. [Clean history log](#clean-history-log)
6. [Test (Optional)](#test-optional)

