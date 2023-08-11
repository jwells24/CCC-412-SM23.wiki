# Final Testing Analysis

* This section is to reflect on some of the capabilities and features of both Wazuh and TheHive that came to light in our final simulation.

* Recorded demonstration of the final simulation can be found here: https://www.youtube.com/watch?v=sZMAdgMdml8 

## Wazuh

* Wazuh proved in the simulation that it has the capabilities to provide confident and effective endpoint detection in real world situations. In all three parts of the simulation, Wazuh successfully created alerts and detected whatever was being tested at that moment. Alerts were generated for SSH sessions, User sudo to root, file modifications, and agent disabling/enabling. These four alerts that were generated are nowhere near all of the capabilities that Wazuh possesses, and I wish I could have expanded more upon what Wazuh has to offer. 

## TheHive

* Although TheHive does not have all of the detection and response capabilities that Wazuh has, it definitely has its specialties. Without TheHive, threats that are detected on Wazuh would be a lot harder to deal with and track. TheHive provides a great structure for reporting, tracking, and managing different threats that arise from any EDR, which we saw in our simulation.

* Three cases were created in TheHive in our final simulation, one to handle each part of the simulation that Wazuh dealt with. TheHive perfectly organized the threat as well as assigned people in our organization to deal with the threat as well. In any large security environment, an application like TheHive will be necessary for keeping threats organized and people on task, and its usefulness was highlighted even better in the simulation. 