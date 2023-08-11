# TheHive Setup & Implementation

* This document will cover the implementation and setup of TheHive into our environment. 

## TheHive Environment

* For this project, I will be accessing TheHive via a docker container running on an Ubuntu Desktop 20.04 system. 

## Accessing TheHive

* The steps I followed for installing docker and running the docker container can be found at this link: https://opensecure.medium.com/your-own-free-security-incident-response-platform-in-minutes-bff8c25b45ac.   

1. Install docker on your machine after downloading the dependencies and adding keys, as detailed in the above link.
```
apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
2. Pull the latest docker image of TheHive onto your machine, and then run the imagine in a new docker container. 
```
docker run --rm -p 9000:9000 strangebee/thehive:latest
```
3. Access TheHive by entering a web browser, and then navigating to http://**YOUR_IP**:9000. Default username and password are: admin@thehive.local/secret.
## Creating an Organization and Administrative User

1. Once logged in as the adminstrative user for the first time to TheHive, its simple to create an organization and users so you can start creating cases. 

2. In order to create an organization, as an administrative user navigate to the **organizations** tab and select the + sign. From here, fill out the information and create your organization.

3. Next, we want to create a user for this organization, so navigate to the **users** tab and select the + sign. From here, fill out the information and create your user. If you want to set a user for this password now, hover over their bar in the users tab and select **preview**, and from here you can set a password for the selected user.

4. Lastly, to use this organization and user and start creating cases, simply log out as the default hive user and log back in using an account you created for your organization. 