# Testing plan against Wazuh with TheHive

* My goal for this testing is to test some capabilities of the Wazuh EDR. Below is a list of simulated attack situations I will be running against Wazuh, as well as how they well be tracked and dealt with by TheHive. Each simulated attack and response will be recorded and included in the final demonstration.

## Simulation Part 1 - SSH & Root Elevation

* The goal for the first simulation will be simple. Test the detection capabilities of Wazuh to detect an ssh session from an outside user, as well as an elevation to root from this ssh session. 

1. An unknown user, nicknamed hacker, will ssh into a linux endpoint connected to Wazuh. This hacker will already have the credentials for a user with root privileges on this machine.

2. The hacker will log on to the machine and elevate to root. The goal will be for Wazuh to detect this ssh session, as well as the user elevation to root.

## Simulation Part 2 - File Integrity

* The goal for this part of the simulation will be to test the file integrity monitoring detection features of Wazuh. 

1. The user from our previous activity, known as hacker, has now gained access to our linux box. From here, the hacker decides to modify /var/ossec/etc/ossec.conf, the location of our Wazuh agent. Wazuh will be successful if it detects that there was a modification to this file.

## Simulation Part 3 - OSSEC in Windows

* The final goal for the last part of this simulation was to observe how Wazuh detects changes to the OSSEC state on a windows box.

1. A user named hacker has already gained access to our windows box and attempts to disable OSSEC, which aids the Wazuh client. Wazuh will be successful if it reports that OSSEC was disabled.

