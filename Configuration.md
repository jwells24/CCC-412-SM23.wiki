# Wazuh Configuration

* Below are some of the small changes I made to the ossec.conf configuration file for Wazuh on my endpoints to complete various different tasks.

## File Integrity Monitoring

1. In order to prepare certain files or directories for file integrity monitoring, we need to make changes to the ossec.conf file located, on linux, at /var/ossec/etc/ossec.conf. 

2. Once inside this file, create some code that looks like this to set up a file or directory for monitoring.
```
<syscheck>
  <directories realtime="yes">/YOUR/DIRECTORY/HERE</directories>
</syscheck>
```

3. By inputting your desired file or directory to be monitored in the middle, you will now receive alerts about changes to this file in the Wazuh dashboard.