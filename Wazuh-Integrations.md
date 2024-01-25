## Windows Defender Logs

Open the Wazuh dashboard and navigate to "Management"->"Groups".
Select the pencil icon to open the group configuration:

IMAGE

Add the following lines:
<localfile>
		<location>Microsoft-Windows-Windows Defender/Operational</location>
		<log_format>eventchannel</log_format>
	</localfile>

So that the group config file appears like this:

IMAGE 


If you go to the Menu and select Modules -> Virustotal you will find that there is no data present. If you wish to test the integration you can use EICAR which is a simple text string that, if saved as an .exe file, can be used to test AV software. [EICAR test file - Wikipedia](https://en.wikipedia.org/wiki/EICAR_test_file)

Ensuring that your AV software is enabled, run the .exe file that you created and see that it's blocked. This should now populate data within the Wazuh Security Alerts for the appropriate agent.



## VirusTotal

In order to use the VirusTotal integration, you'll need to first get an API key. Go to [www.virustotal.com](http://www.virustotal.com/) and sign up for an account. After logging in, an API key will be available within your account settings.

The Virustotal integration allows us to check results in the file integrity monitor against hashes stored in the VirusTotal platform. Navigate to Management ->  Configuration section in Wazuh and edit the config(ossec.conf). 

IMAGE

Add this entry to the ossec.conf file:
<integration>
  <name>virustotal</name>
  <api_key>API_KEY</api_key> <!-- Replace with your VirusTotal API key -->
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>

After you've entered your API key in the appropriate section, save the configuration and restart the manager. 

Back inside the Wazuh manager's menu, go to Settings -> Modules and ensure the VirusTotal integration is turned on:

IMAGE