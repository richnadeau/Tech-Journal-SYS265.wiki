Start off by installing and allowing service through the firewall.

#sudo yum install cockpit -y

#sudo firewall-cmd --add-service=cockpit --permanent

#sudo firewall-cmd --reload

#systemctl enable cockpit

#systemctl start cockpit

navigate to wks01 and go to browser and type in test-yourname:9090 (this will make it run on port 9090 where cockpit is running)
This will give you the GUI for cockpit where you can log in using credentials of the user you made on test-your-name
On here you can join domain easily as long as you have domain admin username and password as well as monitor your own box

What if you want to remotely monitor other Linux boxes?

To do this you need to first install cockpit dashboard onto your VM that your bix with cockpit on it.
#sudo yum install cockpit-dashboard -y
#systemctl restart cockpit

Then proceed to go to the CentOs box would like to monitor repeat the first 5 lines of code on this page on that machine.

Go back to the web GUI (you may have to login again after restarting the service)
Go to the Dashboard and add server button (will look like a plus sign) and add your other CentOS box so you can monitor/manage it.
