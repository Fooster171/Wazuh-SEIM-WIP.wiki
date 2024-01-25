## Virtual Box Installtion Steps

Download the PfSense firewall community edition. Go to this link and download pfsense as an ISO file:
[Download pfSense Community Edition](https://www.pfsense.org/download/)
	
![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFSense1.png)
	
After extracting the iso file, open up virtualbox and from the "Machine" menu select "New" to create a new virtual machine. You'll be prompted with this screen where you'll need to select the ISO image you just downloaded:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFsense2.png)

Select Type=BSD and Version=FreeBSD(64-bit). Click next and assign 1gb of memory and 1 CPU core. Providing 10gb as a virtual disk should be sufficient as well.
	
On this next step you'll need to open up the settings menu and assign network interfaces.
	
![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFsense3.png)
	
From the settings menu select "Network" and configure 3 different adapters.

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VBoxPFSense4.png)
	
Adapter 1 will be set to NAT to provide access to the internet for the lab. Adapter 2 and Adapter 3 can both be set as follows:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VBoxPFSense5.png)


## Pfsense Firewall Setup

Select the "Start" option within virtualbox to launch the VM for the first time.

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup1.png)

It may take a minute to load, but you'll be prompted with this screen where you need to hit accept:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup2.png)

Then select "install pfsense"

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup3.png)

The choose "Auto (ZFS)"

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup4.png)

Hit "Enter" again to proceed with installation:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup5.png)

Use "Stripe - No redundancy" since we are on a single disk and have nothing to mirror with:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup6.png)

Use the space bar to enable xbox harddisk and hit enter:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup7.png)

Select "Yes" and then wait a couple minutes while it installs:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup8.png)

When the installation is finished, you'll be prompted with a question on whether or not to reboot. Before  you reboot, you need to unmount the ISO image to prevent an installation loop. Go to Devices -> Optical Drives and select the pfsense ISO file from the menu. You'll be given a window with a button to "Force unmount". After unmounting the ISO, Go ahead and reboot.

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup9.png)

Pfsense should now boot up for the first time showing the screen below. For me, I first encountered a score of "pager read" errors when attempting to reboot. This was solved by simply shutting down the VM and starting it back up again:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup10.png)

As you can see in the screenshot above. DHCP is enabled by default with a LAN IP address of 192.168.1.1. In order to make any additional configuration changes you'll need to login to the firewall through an additional VM on the same subnet. In a different section we setup a Windows 10 user machine. Go and perform the initial setup of that VM for this next section.

From the Windows 10 machine, open a browser and go to [[http://192.168.1.1/](http://192.168.1.1/)](http://192.168.1.1/%5d(http:/192.168.1.1/)). You'll be prompted with a window saying the website isn't safe. Click the advanced options to continue to the this address. You'll be greeted with a pfsense page with a section for the username/password. The defaults are as follows:

Username: admin

Password: pfsense

Next you need to complete the initial setup. Hit next.

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup11.png)

You can change any settings, but for simplicities sake I kept everything default and we can change anything later. After going through the initial setup, you'll be met with a screen saying to wait while pfsense is rebooting. You'll see the page below once this is complete:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/PFsenseSetup12.png)