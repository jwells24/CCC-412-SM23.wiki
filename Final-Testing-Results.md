# Final Testing Results

* Refer to the [[Testing Plan]] for the details of the testing that took place in sprint 4. Also, a video demonstration of the testing that took place can be found here: https://www.youtube.com/watch?v=sZMAdgMdml8  

* Discussion about TheHive and its role in the final testing can be found here: [[Final Testing Analysis]]

## Simulation Part 1

* The first part of our simulation was to observe how Wazuh reacted to an SSH session opening for a user and said user using the **sudo -i** command to elevate to root privileges on our linux-1 box. In the wazuh dashboard, alerts were generated for a new SSH session being opened as well as the user elevation to root privileges. Wazuh was able to detect both of these events and provide alerts for them in the **Security Events** portion of agent management. 

## Simulation Part 2

* The second part of our simulation was designed to see how Wazuh performs file integrity monitoring on a linux box. The user from the part 1 of the simulation, who now has root access to the box, modifies /var/ossec/etc/ossec.conf on linux-1. After this action was performed, an alert was generated in the Wazuh dashboard under the **Integrity Management** portion of agent management. Therefore, Wazuh was able to detect this change to the file integrity and report the user and the file/location that was modified.

## Simulation Part 3

* The final part of our simulation was designed simply to see how Wazuh reacts to its own agent being disabled and enabled on one of its endpoints. On our windows-1 box, a user who has already accessed the system navigates to powershell as an administrator. In powershell, the user stops the wazuh service and then starts the wazuh service. Alerts are generated in the wazuh dashboard under the **Security Events** portion of agent management for windows-1. Therefore, wazuh detected and reported the disabling of its agent, also known as OSSEC, and also reported the starting of its agent in the dashboard. 
