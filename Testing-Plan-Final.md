# Testing plan against Wazuh with TheHive

* My goal for this testing is to test some capabilities of the Wazuh EDR. Below is a list of simulated attack situations I will be running against Wazuh, as well as how they well be tracked and dealt with by TheHive. Each simulated attack and response will be recorded and included in the final demonstration.

## Simulation 1 - SSH & Root Elevation

* The goal for the first simulation will be simple. Test the detection capabilities of Wazuh to detect an ssh session from an outside user, as well as an elevation to root from this ssh session. 

1. An unknown user, nicknamed hacker, will ssh into a linux endpoint connected to Wazuh. This hacker will already have the credentials for a user with root privileges on this machine.

2. The hacker will log on to the machine and elevate to root. The goal will be for Wazuh to detect this ssh session, as well as the user elevation to root.

## Simulation 2 - File Integrity

* The goal for this part of the simulation will be to test the file integrity monitoring detection features of Wazuh. 

1. The user from our previous activity, known as hacker, has elevated to root on the linux system. Now, he will try to add a new user and add this user to the sudoers file. Wazuh's goal is to detect the creation of this new user as well as report the changes to the sudoers file. 

## Simulation 3 - 

