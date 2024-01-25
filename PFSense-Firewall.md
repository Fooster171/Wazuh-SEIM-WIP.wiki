## Virtual Box Installtion Steps

Download the PfSense firewall community edition. Go to this link and download pfsense as an ISO file:
[Download pfSense Community Edition](https://www.pfsense.org/download/)
	
![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFSense1.png)
	
After extracting the iso file, open up virtualbox and from the "Machine" menu select "New" to create a new virtual machine. You'll be prompted with this screen where you'll need to select the ISO image you just downloaded:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFSense2.png)

Select Type=BSD and Version=FreeBSD(64-bit). Click next and assign 1gb of memory and 1 CPU core. Providing 10gb as a virtual disk should be sufficient as well.
	
On this next step you'll need to open up the settings menu and assign network interfaces.
	
![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFSense3.png)
	
From the settings menu select "Network" and configure 3 different adapters.

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFSense4.png)
	
Adapter 1 will be set to NAT to provide access to the internet for the lab. Adapter 2 and Adapter 3 can both be set as follows:

![](https://github.com/Fooster171/Wazuh-SEIM-WIP/blob/main/Images/PFsense/VboxPFSense5.png)

