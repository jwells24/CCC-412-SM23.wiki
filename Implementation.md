# Wazuh Implementation

* This documentation will cover the installation of the Wazuh indexer, dashboard, and server. It will also cover how to access your dashboard once it has been successfully setup, as well as add endpoints to Wazuh for monitoring.

* Wazuh Default Pass: J9n9p9PI.p*nbUmQ8??PlbHUTTV4d.mh

## Installing the Wazuh Server

1. Choose a box, in this case I am using Centos7, and ensure you are connected to the internt, have changed the hostname, and have changed the root password. Once this is done, we are ready to begin installing the Wazuh components. 

2. The first step of setting up your Wazuh server is to install the indexer on your Wazuh box. Referring to the documentation from this website, https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/installation-assistant.html, install the indexer on your Wazuh box using the installation assistant.

3. Next, we want to install the actual Wazuh server component onto our Wazuh box. Referring to the documentation from this website, https://documentation.wazuh.com/current/installation-guide/wazuh-server/installation-assistant.html, install the Wazuh server on your Wazuh box using the installation assistant. 

4. Lastly, we want to install the Wazuh dashboard component onto our Wazuh box. Referring to the documentation from this website, https://documentation.wazuh.com/current/installation-guide/wazuh-dashboard/installation-assistant.html, install the Wazuh dashboard on your Wazuh box using the installation assistant.

5. Once these steps are completed, you are now ready to access the dashboard from another computer and begin adding endpoints to Wazuh.

## Accessing the Wazuh Dashboard

1. In order to access the Wazuh Dashboard, we first need to get on a machine that has access to a web browser and the internet. 

2. Once we have done this, we access the wazuh dashboard through our wazuh-manager host at the address here: **https://wazuh-host-ip**.

3. Once we have accessed our dashboard via the web GUI, we login using the username **admin** and the given password created during the installation process. 

4. Once a successful login has been completed, you are now inside of the Wazuh Dashboard GUI and ready to add and monitor endpoints. 

## Creating a Wazuh Endpoint

1. To add a Wazuh endpoint to the dashboard for monitoring, first we need to have access to the Wazuh Dashboard web GUI.

2. Once we are on the web dashboard, we just select **Add a new Agent**. On this page, select the operating system of your endpoint and follow the rest of the instructions given to you on this page. Also ensure that your endpoint is connected to the internet before attempting to add it to the dashboard.

3. Once the agent is installed and configured on the endpoint, it will now show up in the dashboard and be monitored by Wazuh.

