## Forward

We will begin with the installation of the Wazuh server. Wazuh is an open source platform that will be built upon an ELK stack to act as an XDR and SIEM platform for this home lab. Once the server is established, Wazuh agents can be deployed which will feed data back to our server. The steps detailed for initial setup have been sourced from Wazuh's official documentation. 

Here is a link to the Wazuh documentation used for the creation of this lab:

[Wazuh Server - Installation Documentation](https://documentation.wazuh.com/current/installation-guide/wazuh-server/index.html)

The Wazuh Server in this example will be installed on a Raspberry Pi which will be configured as an Ubuntu Server. 

## Initial Raspberry Pi Setup
 I installed Wazuh on a Raspberry Pi 4. In order to setup the raspberry pi you need to use the Pi Imager available here:
 [Raspberry Pi OS – Raspberry Pi](https://www.raspberrypi.com/software/)

In the options, I setup the Pi with SSH, wifi and and for an OS I installed Ubuntu server 22.04. In order to SSH into the machine you will need to either check with your DHCP server to see which IP address was assigned or connect to the Pi with a keyboard/monitor to run the command below:
> ifconfig -a

From this output you should see an IPv4 address you can use to SSH into the device.

 SSH into the Raspberry Pi: 
> ssh username@(Rasp.Pi IPAddress)

Install updates: 
> apt upgrade && apt update

> Sudo reboot

 Install the following base requirements:

> sudo apt-get install openjdk-11-jdk
> sudo apt-get install wget(already installed)
> sudo apt-get install apt-transport-https
> sudo apt-get install curl(Already installed)
> sudo apt-get install gnupg2

 Ensure Java is installed:

> java -version

 Wazuh All-in-one installation guide available below. In order to begin using these steps you need to login as root. On a fresh server, the root account is locked until you setup a password with "sudo passwd root".
